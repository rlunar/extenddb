# RFC-000X: Valkey Storage Backend

- Status: Draft
- Author: @rlunar
- Created: 2026-11-23
- FCP ends: (set when entering Final Comment Period)
- Tracking issue: #1394

## Summary

This RFC proposes a Valkey storage backend for ExtendDB whose purpose is a DynamoDB-compatible API with
sub-millisecond point-operation latency. The backend keeps all data, including the IAM catalog, in Valkey.

The preferred implementation is **module-native**: one Valkey module, written in Rust, that links
`extenddb_core` and holds all state, the catalog included, so every operation, conditional writes and
transactions too, is one module command. It has been built and measured at equal durability against PostgreSQL
and SQLite ("Preferred design: module-native", with the evidence in "Appendix A: module-native evidence"). Its
main cost is reach: it runs on self-managed Valkey only.

The alternative, kept in full in "Alternative design: Valkey Functions", uses Valkey Functions (server-side Lua)
so that every DynamoDB write, including its secondary-index, stream, TTL and idempotency side effects, is one
atomic call, with conditions read and evaluated in Rust first. It is the path for managed Valkey. It uses only
built-in Valkey data types (hashes, sorted sets, streams) and Functions, and serves every operation in the
"Supported Operations" list except `SearchVectors` and vector indexes.

The RFC also specifies how to benchmark the backend against the PostgreSQL, SQLite, MongoDB and Cassandra
backends, and sets a go/no-go gate: if the measured latency does not beat the existing backends by a clear
margin, the backend is not worth carrying.

## Motivation

Every existing ExtendDB backend is a disk-oriented database reached through a driver and, for PostgreSQL and
MongoDB, a transaction. A single-item write is one or more round trips plus a commit, which puts the typical
point-write latency in the low milliseconds. SQLite in memory mode is faster but is a single-process, ephemeral
store (`sqlite-memory`), and SQLite files serialize writers.

There is a class of DynamoDB workloads where latency, not scale-out or durability, is the primary requirement:
session and feature stores, leaderboards, rate limiters, real-time bidding and personalization lookups,
and development or test environments that want production-like latency. These users often already run Valkey
(or Redis-compatible stores) and would like to keep the DynamoDB API and SDK surface.

Valkey is a fit for this role:

- Single-threaded command execution on in-memory data gives microsecond-scale command latency. A loopback
  `GET` takes tens of microseconds.
- Valkey Functions run a Lua script atomically on the server. That removes the transaction machinery
  other backends need (Cassandra's two-phase commit in ADR-0017, MongoDB's session and write-conflict retry).
- Sorted sets with lexicographic range commands (`ZRANGEBYLEX`) map directly onto DynamoDB's partition key and
  sort key model, including `begins_with`, `BETWEEN` and reverse order.
- Valkey is BSD-3-Clause licensed. The server is a runtime dependency the operator runs, not code ExtendDB links,
  so it does not enter the Apache-2.0 distribution. The Rust client crate does, and must pass
  `devtools/check-licenses`.
- Amazon ElastiCache for Valkey and Amazon MemoryDB run Valkey as managed services, which gives self-hosted and
  cloud operators a path without running the database themselves. MemoryDB adds multi-AZ durability through a
  transaction log, at a documented write-latency cost (see Durability).

### What "sub-millisecond" means here

End-to-end latency from an SDK is the sum of client, network, TLS, HTTP, SigV4, authorization, JSON
encoding and storage time. Only the last part is the backend's. This RFC therefore defines the claim in
layers (see Benchmarking):

1. **Storage layer (L0):** the `DataEngine` call itself, measured in process.
2. **Server layer (L1):** request received to response written, measured by the server's own latency metrics.
3. **Wire layer (L2):** a native load generator over loopback TLS with keep-alive connections.

The target is p99 under 1 ms at L1 and p50 under 1 ms at L2, for single-item `GetItem`, `PutItem` and simple
`UpdateItem` on items up to 1 KB, on a warm connection, with the backend at or below about 50% of saturation. These
are proposed targets. Phase 0 exists to measure whether they are reachable before the rest is built.

The auth/authz cache (`docs/design/12-auth-authz-cache.md`) already removes catalog round trips from the
steady-state data path, so the hot path is one storage call. That is what makes the target plausible.

## Preferred design: module-native

This RFC recommends module-native. The Functions design ("Alternative design: Valkey Functions") stays as the
alternative for managed Valkey. Both were built and benchmarked in an independent evaluation. The design
details, benchmark tables and evidence are in "Appendix A: module-native evidence".

The code and raw results are in
[madolson/valkey-extenddb-module at `8bacd4c`](https://github.com/madolson/valkey-extenddb-module/tree/8bacd4cecd4691ae216cb821ebd9d17f1f2b7cd5).
Paths cited here and in Appendix A are in that repository, under `results/options/module-native/` unless they
start with `docs/` or `results/`. The option's own report is `docs/options/module-native.md`.

### What it is

One Valkey module (`xvddb`, Rust on valkeymodule-rs) holds every piece of ExtendDB state: items, LSIs and GSIs,
stream shards and records, the TTL index, backups and snapshots, and the IAM catalog. The module links
`extenddb-core`, so a write evaluates its condition and update expression and applies the result, with its
index, stream, TTL and counter effects, in one module command. Every `DataEngine` call is one command.

### Pros and Cons

**Pros**

- **One round trip for every operation.** Every `DataEngine` call is one module command
  (`docs/options/module-native.md:94`). The Functions design needs 2 for conditional writes, `UpdateItem` and
  `TransactWriteItems` ("Operations and round trips"), plus a striped lock and retry for contention.
- **Faster than the Functions approach on 8 of 11 rows.** In a benchmark run on 2026-11-20, the module's
  throughput knee (the highest rate that met the latency and error limits) was higher on 8 of 11 rows, equal on
  2 and lower on 1 (Appendix A, "Against the Functions design"). The largest gaps are on hot-set transactions
  (8400 against 487.5 under `always`, 9600 against 4800 under `everysec`), then pk-range (3000 against 1600).
- **Faster than PostgreSQL at equal durability.** Its knee is above PostgreSQL's on every D0 workload and on 8
  of 9 at D1 (Appendix A, "D0" and "D1").
- **Better conformance.** The parity suite passed 1672, failed 241 and skipped 7, the same as SQLite. PostgreSQL
  passed 1621 at the same ExtendDB commit (Appendix A, "Conformance, memory, crashes and stalls"). In an earlier
  test run the Functions approach passed 1590, where PostgreSQL passed 1611 (`docs/SUMMARY.md:9,13`).
- **Complete in one backend.** The catalog, backups with snapshots and exact vector search are built
  (`docs/options/module-native.md:124-126`). The module serves `SearchVectors` with an exact scan. The Functions
  design returns `Unsupported` for snapshots in Phase 1 and has no vector search.
- **Less memory per item.** 1201 B per 1 KB item (`bench/d0-native/module-native/summary.md:9`), against 1,436
  for the Functions approach in an earlier benchmark run (`docs/recommendation.md:90`). Both are at 100,000
  items, in different runs.
- **No long commands.** Jobs run as bounded steps. The longest command seen on 1M items was 7 ms (Appendix A,
  "Conformance, memory, crashes and stalls").

**Cons**

- **Self-managed only.** ElastiCache and MemoryDB cannot load custom modules
  (`docs/options/module-native.md:433`), which removes the managed path in Motivation. The Functions approach runs
  on node-based ElastiCache; serverless lacks `fcall`, `function load` and `wait` (`docs/recommendation.md:92`).
- **GetItem is not faster than the Functions approach.** Its knee in the 2026-11-20 run was 48000 against 60000.
  Both stop on server CPU, a fresh-instance recheck reached 56000, and the cause of the gap was not measured.
- **D1 is weaker.** gsi/query's knee is below PostgreSQL's (325 against 400), and its PutItem p50 at L2 is
  higher (6095 against 2131 µs).
- **G2 is not met** (Appendix A, "Against the gates").
- **A module fault is a server fault.** Panics are caught. Aborts are not.
- **Upgrades couple the module and the binary.** A wire-version range allows a rolling upgrade on paper; it was
  not tested.
- **Synchronous replication by `WAIT` needs its own connection budget.** PutItem p50 at 1,000/s goes from 4.92
  to 18.05 ms.
- **D0 point-operation knees are driver bound**, so the benchmarks do not show the backend's ceiling.
- **Single primary only** in these benchmarks.

## Alternative design: Valkey Functions

This design keeps managed Valkey in reach. In the 2026-11-20 benchmark run it beat the module on GetItem (60000
against 48000) and tied on mixed-rw and gsi/query (Appendix A, "Against the Functions design"). It costs a second
round trip on conditional writes and transactions, and was far behind on pk-range and on hot-key transactions
under `always`. It has no vector search, so it refuses vector indexes and `SearchVectors`.

### Scope

This RFC proposes:

- A new crate `extenddb-storage-valkey` at `crates/storage-valkey/`.
- A `valkey` Cargo feature on the `extenddb` binary crate, mutually exclusive with the other backend features
  per the existing build-time check.
- Implementations of all traits required for a `StorageEngine` and `CatalogStore`, following RFC-0002 and
  meeting the invariants in RFC-0003.
- A benchmark harness and methodology (see Benchmarking).

This RFC does not propose:

- Valkey Cluster (sharded) support in the first release. See "Future: cluster mode" for why this is a real
  constraint and not a deferral of convenience.
- Using Valkey as a cache in front of another backend. See Alternatives.
- Support for non-Valkey servers (Redis OSS, Dragonfly, KeyDB). The backend relies on Valkey Functions
  semantics. Compatibility with other servers may happen but is neither tested nor promised.
- Changes to the wire protocol, `crates/engine/`, `crates/server/`, `crates/auth/` or `crates/core/`.
- Changing the default backend.
- Vector indexes through the Valkey Search module.

### Repository structure and plugin registration

The backend lives at `crates/storage-valkey/`, selected by a `valkey` feature on the `extenddb` bin crate
(`valkey = ["extenddb-storage-valkey"]`). It follows the descriptor pattern in
`crates/storage/src/backend.rs`: the crate exposes `backend()` returning an `extenddb_storage::Backend`, and the
thin `main` calls `set_backend(extenddb_storage_valkey::backend())`. The descriptor carries the bootstrapper,
config deserializer, operations engine, settings store, management store, diagnostics store, server components
factory and catalog migrations, as for the other backends.

### Client library

The backend needs async, pipelined Valkey access with `FCALL` support, TLS and authentication (ACL user and
password).

Prefer `valkey-glide` once its Rust client reaches general availability (GA). It is the Valkey project's own
client, with built-in reconnect
([`rust/src/config/common.rs:421`](https://github.com/valkey-io/valkey-glide/blob/006ea58fe62dcd993d5bc49e77362585c923a71d/rust/src/config/common.rs#L421))
and AZ-aware routing
([`rust/src/config/common.rs:119`](https://github.com/valkey-io/valkey-glide/blob/006ea58fe62dcd993d5bc49e77362585c923a71d/rust/src/config/common.rs#L119)).
Until GA, use the `redis` crate with our own failover policy.

| Property | `valkey-glide` | `redis` crate |
|---|---|---|
| Role | Preferred after GA | Interim |
| Latest stable version | [0.10.0](https://crates.io/crates/valkey-glide) | [1.8.6](https://crates.io/crates/redis) |
| Rust release stage | Preview | Mature |
| Maintainer | [Valkey project](https://github.com/valkey-io/valkey-glide) | [redis-rs project](https://github.com/redis-rs/redis-rs) |
| Crate license | Apache-2.0 | BSD-3-Clause |

The Rust preview has shipped ([#6519](https://github.com/valkey-io/valkey-glide/issues/6519), closed). GA is
tracked in [#6915](https://github.com/valkey-io/valkey-glide/issues/6915), open with no milestone on 2026-12-31.
It lists gaps found porting redis-rs code, such as sealed dispatch traits and no `transaction()` helper.
`valkey-glide`'s engine, `glide-core-engine`, is a fork of redis-rs under BSD-3-Clause
([`rust/Cargo.toml:36`](https://github.com/valkey-io/valkey-glide/blob/006ea58fe62dcd993d5bc49e77362585c923a71d/rust/Cargo.toml#L36),
[`glide-core/redis-rs/redis/Cargo.toml`](https://github.com/valkey-io/valkey-glide/blob/006ea58fe62dcd993d5bc49e77362585c923a71d/glide-core/redis-rs/redis/Cargo.toml)).
The Rust crate does not turn on glide-core's optional protobuf feature
([`rust/Cargo.toml`](https://github.com/valkey-io/valkey-glide/blob/006ea58fe62dcd993d5bc49e77362585c923a71d/rust/Cargo.toml),
[`glide-core/Cargo.toml`](https://github.com/valkey-io/valkey-glide/blob/006ea58fe62dcd993d5bc49e77362585c923a71d/glide-core/Cargo.toml)).
Both crates send any command, `FCALL` included, through `cmd()`
([`rust/src/cmd.rs:22`](https://github.com/valkey-io/valkey-glide/blob/006ea58fe62dcd993d5bc49e77362585c923a71d/rust/src/cmd.rs#L22),
[`crates/storage-valkey/src/client.rs:12-13`](https://github.com/madolson/valkey-extenddb-module/blob/8bacd4cecd4691ae216cb821ebd9d17f1f2b7cd5/crates/storage-valkey/src/client.rs#L12-L13)).
Switch when #6915 closes, E2 shows no regression against the `redis` crate, and the license check passes.

The evaluation behind Appendix A uses the `redis` crate 1.8
([`crates/storage-valkey/src/client.rs:6`](https://github.com/madolson/valkey-extenddb-module/blob/8bacd4cecd4691ae216cb821ebd9d17f1f2b7cd5/crates/storage-valkey/src/client.rs#L6)).
It rejected `valkey-glide` because its Rust core was not on crates.io
([`crates/storage-valkey/src/client.rs:17`](https://github.com/madolson/valkey-extenddb-module/blob/8bacd4cecd4691ae216cb821ebd9d17f1f2b7cd5/crates/storage-valkey/src/client.rs#L17)).
`valkey-glide` has been on crates.io since 2026-10-06.

Until the switch, the backend uses the `redis` crate with a small fixed pool (default 8) of multiplexed
connections, round-robin. Pool size and multiplexed-versus-dedicated connections are benchmark parameters (Phase
0), because head-of-line effects on a single multiplexed connection can cost more tail latency than the extra
connections cost in CPU. The licenses of the chosen crate and its transitive dependencies must pass
`devtools/check-licenses`.

### Conceptual model

Valkey executes one command (or one Function call) at a time per instance. A Function call is therefore an
atomic, isolated unit with respect to every other client. The backend relies on this for what other backends
build from transactions:

- Every write is one `FCALL` that performs the base-item write, the old-index-entry deletes, the new-index-entry
  inserts, the stream record, the TTL registration and the idempotency token together.
- Optimistic concurrency covers the part that cannot run in Lua: condition and update-expression evaluation
  stays in Rust (`extenddb_core::expression`, as RFC-0003 6.1 requires). The Rust side reads the item and its
  version, evaluates, then calls a Function that applies the write only if the version is unchanged.

Because the Functions are generic (they receive precomputed keys, blobs and side-effect lists from Rust and never
interpret DynamoDB expressions), the DynamoDB semantics have exactly one implementation, in `extenddb_core`.

### Data layout

All keys carry a configurable prefix `{p}` (default `xdb`). The backend never issues `FLUSHALL`, `FLUSHDB` or
unprefixed `SCAN`; `extenddb destroy` deletes only keys under its prefix. Several ExtendDB deployments can share
one Valkey instance with distinct prefixes, though this is discouraged because of the single-threaded
execution model (one tenant's slow Function delays every other).

| Key pattern | Type | Contents |
|---|---|---|
| `{p}:i:{tid}:{pk}[:{sk}]` | HASH | One item. Fields: `d` (item blob), `v` (version, integer), `ix` (index entries the item currently has, for deletion), `ttl` (current TTL score, if any) |
| `{p}:sk:{tid}:{pk}` | ZSET | Sort keys of one partition, all score 0, ordered lexicographically. Absent on tables with no sort key |
| `{p}:pr:{tid}:{b}` | ZSET | Partition registry, bucket `b` of 4096. Members are partition keys. On tables with no sort key this is the item registry |
| `{p}:gi:{tid}:{iid}:{ipk}` | ZSET | One secondary-index partition. Member: index sort key, then base pk, then base sk |
| `{p}:gr:{tid}:{iid}:{b}` | ZSET | Index partition registry (for index `Scan`) |
| `{p}:ttl:{tid}` | ZSET | Score: expiry epoch seconds. Member: item key |
| `{p}:ss:{shard_id}` | STREAM | Stream records of one shard |
| `{p}:idem:{acct}:{token}` | STRING | Idempotency token and request fingerprint, with a 540 s expiry |
| `{p}:cat:...` | HASH, SET, ZSET | Catalog: accounts, tables, indexes, IAM entities, access keys, policies, settings, backups, schema version |

`tid` and `iid` are the table's and index's unique ids, not their names, so a deleted and re-created table of
the same name inherits nothing (RFC-0003 8.2).

#### Key encoding

- **Identity (RFC-0003 1.1, 1.2).** Every key component is length-prefixed (`<len>:<bytes>`), never joined by
  an unescaped delimiter. Valkey keys are binary-safe, so `pk` values of any byte sequence, including the empty
  string where permitted, cannot collide.
- **Sort keys (RFC-0003 1.3, 1.4, 7.4).** The `ZSET` member for a sort key is a memcomparable encoding whose
  byte order equals DynamoDB order:
  - String: UTF-8 bytes, with `0x00` escaped and a terminator, so byte order is the required UTF-8 byte order.
  - Binary: raw bytes, same escaping, giving unsigned lexicographic order regardless of length.
  - Number: sign, exponent and decimal digits encoded so byte order equals numeric order, with a complemented
    form for negative values. It holds the full 38 significant digits and the exponent range -130 to +125, so
    this backend has no precision limit to reject (unlike MongoDB's 34 digits).
  `ZRANGEBYLEX` and `ZREVRANGEBYLEX` then implement `=`, `<`, `<=`, `>`, `>=`, `BETWEEN` and `begins_with`
  (prefix range) directly, in either direction, with `LIMIT`.
- **Secondary-index members (RFC-0003 2.1).** The member is `enc(index sk) || enc(base pk) || enc(base sk)`, so
  index entries are unique per base item even when index keys repeat, and ordering matches the compound
  `(index sk, base pk, base sk)` cursor that `LastEvaluatedKey` carries (RFC-0003 2.6).

#### Item blob

The `d` field holds the item in DynamoDB's type-tagged JSON, the same representation other backends store.
Rust encodes and decodes it. Lua never decodes the blob: everything the Function needs (index entries, TTL score,
version) arrives as separate arguments and is stored in sibling fields. A denser binary format is a Phase 2
benchmark candidate (Open question 3).

### Operations and round trips

The latency claim rests on round trips, so this table is part of the design.

| DynamoDB operation | Round trips | Mechanism |
|---|---|---|
| `GetItem` | 1 | `HGET d` (eventually consistent may use a replica) |
| `PutItem`, unconditional | 1 | `FCALL put`; returns the old blob when `ReturnValues` asks |
| `PutItem`/`DeleteItem`, `attribute_not_exists(pk)` or `attribute_exists(pk)` | 1 | Same Function with an existence flag. A certified, narrow pushdown (see Condition evaluation) |
| `PutItem`/`DeleteItem`, other conditions | 2 | `HMGET d v`, evaluate in Rust, `FCALL` with expected version |
| `UpdateItem` | 2 | `HMGET d v`, apply `UpdateAction`s in Rust, `FCALL` with expected version |
| `Query` (base table or index) | 1 | `FCALL query`: `ZRANGEBYLEX` then `HGET` of up to `limit` items, bounded by 1 MB |
| `Scan` | 1 | `FCALL scan` over the partition registry |
| `BatchGetItem` (100) | 1 | One `FCALL` or one pipeline |
| `BatchWriteItem` (25) | 1 | One pipeline of write Functions |
| `TransactGetItems` | 1 | `FCALL snapshot_read`, atomic, so all reads see one state (RFC-0003 3.5) |
| `TransactWriteItems` | 2 | Atomic snapshot read, evaluate in Rust, one `FCALL` that checks every version then applies every write |

#### Writes

`put` receives: item key, new blob, new version, the new set of index entries, the stream capture parameters,
the TTL score, the expected-version precondition, and the optional idempotency token. In one atomic step it:

1. Reads the old `v`, `ix` and `ttl`, and checks the precondition. On a mismatch it returns a
   `VERSION_MISMATCH` marker and changes nothing.
2. Removes the old index entries listed in the stored `ix`, and writes the new ones. Index maintenance does
   not depend on `ReturnValues` or streams, because the old entries come from the stored `ix` (RFC-0003 2.2).
3. Writes the item hash, adds the sort key to `sk`, adds the partition to the registry, and updates the TTL
   zset.
4. When capture is requested, appends the stream record (event type derived from old-item existence:
   `INSERT` if absent, else `MODIFY`; `REMOVE` for deletes).

Because the Function runs atomically, a crash between "data" and "stream record" is not possible, and
the stream record becomes visible if and only if the data write did (RFC-0003 5.1, 3.2).

#### Condition evaluation

Conditions and update expressions are evaluated by the existing `extenddb_core::expression` code against the
item read in step 1 of the optimistic loop. This satisfies RFC-0003 6.1 by delegation and keeps one
implementation of DynamoDB semantics.

A narrow pushdown exists for two conditions only, `attribute_not_exists(<key attr>)` and
`attribute_exists(<key attr>)`, because key-attribute existence is exactly "does the item hash exist" and cannot
diverge from the evaluator. These are the common idempotent-create and update-only-if-present patterns, and
they take one round trip instead of two. The Mongo backend's experience (a compiler broader than its
certifying analyzer) argues against growing this set. Any addition must come with a property test against
`evaluate_condition`, as `crates/storage-mongodb/tests/pushdown_parity.rs` does.

`ReturnValuesOnConditionCheckFailure=ALL_OLD` is free: the item read for evaluation is the item returned.

#### Concurrency (RFC-0003 section 4)

- **4.1 Unconditional writes never fail on contention.** The unconditional `put` carries no expected version, so
  concurrent writers serialize in the server and both succeed, last-writer-wins.
- **4.2 Conditional writes.** If the version check fails because another writer got in, the loop re-reads and
  re-evaluates. A condition that is no longer true yields `ConditionalCheckFailedException`.
- **4.4 `UpdateItem` serialization.** The version precondition prevents lost updates. Raw optimistic retry would
  degrade under a hot key, where *n* clients each pay two round trips and one wins per cycle. ExtendDB
  supports one server per catalog (README, "One instance per database"), so the backend adds a striped
  in-process async lock keyed by item key (4096 stripes). Contending requests on one server queue on the lock
  and almost never see a version mismatch. The version check remains the safety net for background workers and
  for a second instance, which is unsupported but must not corrupt data. The retry ceiling and backoff follow the
  MongoDB design, and exhaustion returns `TransientConflict` mapped to `ServiceUnavailable` for single-item
  writes and `TransactionConflict` for transactions (RFC-0003 4.3).
- **4.5 Read-your-writes.** `ConsistentRead=true` always reads the primary. Reads from replicas are used only for
  eventually consistent requests, and only when `read_from_replicas = true` (default `false`).

#### Transactions

`TransactWriteItems` reads every target item and version in one atomic `snapshot_read`, evaluates every condition
and update in Rust, then makes one `FCALL txn_write` that (a) checks the idempotency token, (b) checks every
expected version, and only if all match, (c) applies every write with all index, stream and TTL effects. If a
version differs, the call changes nothing, and Rust re-runs from the read, up to a bounded number of times. A
condition failure is detected in Rust from the snapshot and returns `TransactionCanceled` with per-operation
`CancellationReasons` in input order (RFC-0003 3.4). Exhausting the retry budget returns
`TransactionCanceled` with `TransactionConflict`.

`txn_write` with 100 operations holds the server for the duration of the call. The cost is bounded by
DynamoDB's limits (100 operations, 4 MB), and Phase 0 measures its effect on the latency of other clients
(Open question 4).

Idempotency tokens (`ClientRequestToken`) are checked and set inside the same Function with `SET NX` semantics
and a 540 s expiry, so concurrent duplicates execute exactly once (RFC-0003 3.3).

### Secondary indexes

LSIs and GSIs are sorted sets updated in the base write's Function:

- Sparse: the Rust side computes index entries only for items that have the index key attributes. An
  attribute of the wrong type is rejected before the write (RFC-0003 2.3).
- Entries are updated synchronously, so GSI reads are strongly consistent. This is stronger than DynamoDB, which
  is allowed, and is the same choice the MongoDB and SQLite backends made. `ConsistentRead=true` on a GSI is
  still rejected by the engine (RFC-0003 2.7).
- Index `Query` is one `FCALL`: `ZRANGEBYLEX` on the index partition, then `HGET d` of each base item, with
  the projection applied in Rust. This avoids storing projected copies, and a base-item read inside the Function
  costs microseconds.
- Index `Scan` walks the index partition registry.
- Adding a GSI through `UpdateTable` writes the index as `CREATING` and starts a background backfill that pages
  the base table registry with a persisted cursor, as `gsi_backfill_worker` does in MongoDB. Live writes
  during the backfill already maintain `CREATING` indexes. The index flips to `ACTIVE` only when the backfill
  completes (RFC-0003 2.4).
- `TransactWriteItems` goes through the same Function, so transactional writes update indexes (RFC-0003 2.5).

### Query and Scan

- `Query`: `ZRANGEBYLEX` bounds come from the key condition. `ExclusiveStartKey` is applied as an *additional* `(`
  exclusive bound on the same side (RFC-0003 2.6), so a paginated `BETWEEN` keeps its upper bound on page 2.
  `Limit` caps items read before filtering (7.1). `LastEvaluatedKey` is returned only when more items remain (7.2).
- `Scan`: iterates the partition registry buckets in order, then each partition's sort keys. The cursor is the
  last item key. A page ends at `Limit`, 1 MB or the end of data.
- **Parallel scan.** `segment = (crc32(pk) % 4096) % TotalSegments`. Each segment walks only its own buckets, so no
  segment reads other segments' partitions. This avoids the full-collection scan per segment that MongoDB's
  design accepted. `scan_key_in_segment` answers by hashing the key, with no storage call.
- Order across partitions is registry order, which is stable and deterministic, though unspecified in DynamoDB.

### DynamoDB Streams

Each stream-enabled table has 4 shards, with ids `shardId-{table_id}-{i:012}` (RFC-0003 5.3). One Valkey
`STREAM` per shard stores the records.

- **Sequence numbers.** The Function appends with `XADD` and an auto-generated `<ms>-<seq>` id. The stream id is
  monotonic and ordered by commit, because the append happens inside the atomic write. The DynamoDB sequence
  number is the id rendered as a zero-padded 21-digit decimal (`ms` and a 6-digit counter), matching
  `sequence_number_width()` of 21. A record cannot become visible before an earlier one on the same shard
  (RFC-0003 5.2).
- **Atomicity.** Same Function as the data write (RFC-0003 5.1).
- **`GetRecords`.** `XRANGE` from the exclusive start id with `COUNT`. `LATEST` uses the last id.
- **Retention.** `XTRIM MINID` with a 30-hour horizon, run by a worker, as the Cassandra backend keeps a buffer
  over DynamoDB's 24 hours (RFC-0003 5.5). Time-based ids make this a cheap trim.
- **Enable idempotency.** `UpdateTable` enabling an already-enabled stream reuses the shards and label (5.6).
- **Event types.** `INSERT`, `MODIFY` and `REMOVE` with `OldImage` and `NewImage` per `StreamViewType` (5.4).

The Function stores `old` and `new` blobs as stream entry fields without decoding them, so Lua stays
format-agnostic.

### Time to Live

The `put` Function maintains `{p}:ttl:{tid}` (score = expiry epoch seconds) from the TTL score passed in by
Rust, and removes the previous entry using the item's stored `ttl` field. The TTL worker, spawned through
`ServerRuntimeHooks::spawn_workers` (RFC-0003 10.1), reads `ZRANGEBYSCORE -inf now LIMIT 0 N` and deletes each
due item through the normal delete path with an expiry re-check, so the delete emits the `REMOVE` stream record
with the `dynamodb.amazonaws.com` service identity and cleans index entries. Sorted-set TTL is cheaper than
Cassandra's generation-fenced queue (ADR-0010) and has no scan at expiry time.

Enabling TTL on an existing table backfills the zset by paging the registry with a persisted cursor, and
`create_ttl_index` marks the table ready when finished. Valkey 9's per-field hash expiration (`HEXPIRE`) is
deliberately **not** used: it removes data without any application hook, so it cannot emit `REMOVE` records.

### Catalog and IAM

The `ManagementStore`, `AdminStore`, `PasswordHashStore`, `SettingsStore`, `MetricsStore`, `RateLimitStore` and
`AuthorizationStore` traits are implemented over `{p}:cat:*` hashes and sets. Valkey Functions give atomic
multi-key updates, so unlike Cassandra's catalog (ADR-0011, ADR-0012) referential integrity is enforced
exactly, in one `FCALL`, with no race window.

The catalog must live in the same backend, because a binary serves exactly one backend and the `Backend`
descriptor has one bootstrapper. It follows that **Valkey must be configured to persist** (see Durability): the
catalog holds credentials, and losing it locks every client out. Access-key secrets are encrypted with the
credential key as in other backends (RFC `0000-credential-encryption-key`). Catalog migrations use a
`{p}:cat:schema_version` key plus a versioned Function library (`FUNCTION LOAD REPLACE`); an upgrade loads the
new library before the binary starts serving.

### Durability and persistence

Valkey acknowledges writes from memory. What survives a crash depends on configuration the operator owns, so the
backend states its durability class and checks what it can.

| Profile (`durability`) | Valkey configuration | Loss window on crash | Latency impact |
|---|---|---|---|
| `latency` (default) | AOF `appendfsync everysec`, or RDB | Up to about 1 s of acknowledged writes | None |
| `durable` | AOF `appendfsync always`, plus `WAIT 1` on a replica for each write | None for a single failure, once the replica acked | Adds fsync and replication wait, typically milliseconds |
| Managed (MemoryDB) | Multi-AZ transaction log | None for acknowledged writes | Documented single-digit-ms writes: outside the sub-ms target |

Startup checks (fail fast, like MongoDB's read-preference check):

- `maxmemory-policy` must be `noeviction`. Any evicting policy can silently delete catalog or item keys and is
  refused. A full instance then returns `OOM`, which the backend maps to `InternalServerError` (503-class retry),
  never partial writes.
- Persistence must be enabled (`appendonly yes` or an RDB schedule), unless `durability = "ephemeral"` is set
  explicitly. The ephemeral profile is for development and CI, and is the analogue of `sqlite-memory`.
- The server version and Functions support must meet the minimum (see Operational requirements).

This is a real difference from DynamoDB and the disk-based backends, and goes into
`docs/differences-from-dynamodb.md` together with the profile table.

### Backup, restore and snapshots

`BackupCatalog`, `LegacyBackupReader`, `RestoreEngine` and `SnapshotEngine` are required by the `StorageEngine`
supertrait. Valkey has no multi-version snapshot read across keys, so:

- **Phase 1:** `SnapshotEngine` returns `StorageError::Unsupported`, as Cassandra does. Backups use the in-catalog
  logical path (ADR-0019 pattern), a documented non-point-in-time scan. Operators additionally use Valkey's own
  RDB/AOF for disaster recovery.
- **Phase 3 (optional):** a true snapshot through a copy-on-write undo log. The snapshot records the current
  write counter `E` for the table and sets `snap:{tid}`. While it is set, the write Function saves the pre-image
  of any item with `v <= E` into an undo hash before overwriting it. The snapshot reader pages the registry and
  prefers the undo image. The cost is one extra existence check per write, only on tables being snapshotted.
  This makes `SnapshotEngine` conformant and lets the engine-owned backup path stream to a backup store
  instead of holding backups in memory.

### Configuration

```toml
backend = "valkey"

[storage.valkey]
url = "rediss://127.0.0.1:6379"   # TLS strongly recommended off-loopback
# Credentials come from EXTENDDB__STORAGE__VALKEY__USERNAME / __PASSWORD, not the file.
key_prefix = "xdb"
pool_size = 8
durability = "latency"            # "latency" | "durable" | "ephemeral"
read_from_replicas = false        # eventually consistent reads only
```

Connection strings and passwords are redacted in logs through the operations engine, as for the
other backends.

### Operational requirements

- **Valkey version.** Minimum 8.0; 9.x recommended. Functions require 7.0 or later. The tested matrix is fixed in
  Phase 0 (Valkey 8.x and 9.x).
- **Memory.** The whole dataset, the indexes and replication buffers must fit in RAM. Per-item overhead is the
  hash, one `sk` zset entry, one registry entry, and one entry per secondary index, plus the optional TTL entry.
  Phase 0 measures bytes per item against the other backends' on-disk size.
- **Network.** Run ExtendDB and Valkey on the same host or the same AZ. Latency targets assume
  loopback or sub-100 µs links. Valkey is a plaintext-by-default server: enable TLS, `requirepass` or ACL
  users, and bind to a private interface. The backend refuses `redis://` URLs to non-loopback hosts unless
  `allow_insecure_remote = true`.
- **Single instance per catalog,** as for all backends.
- **Script duration.** Page size, batch size and transaction size are bounded so no Function exceeds a
  few milliseconds. `busy-reply-threshold` (default 5 s) is not a tuning target. Backfill and TTL workers use small batches.
- **Monitoring.** `INFO` stats (`used_memory`, `instantaneous_ops_per_sec`, `latency` doctor), `SLOWLOG` and
  `LATENCY` are the operator's tools. ExtendDB's own metrics record `StorageQueryLatency` and
  `PoolAcquireLatency` (existing metric names) per operation.

### Conformance against RFC-0003

| Criterion | How the Valkey backend meets it |
|---|---|
| 1 Identity (collision-free keys, 38-digit numbers, binary order) | Length-prefixed key parts; memcomparable sort-key encoding holds 38 digits and unsigned byte order |
| 2 Secondary indexes (duplicates, stale entries, sparse, backfill, transactional, pagination) | Index members include base keys; old entries from stored `ix`; Rust-side sparsity; background backfill; same Function for transactions; additive cursor bounds |
| 3 Transactions (atomic, streams, tokens, reasons, snapshot) | One `FCALL`; token inside; ordered reasons computed in Rust; `snapshot_read` is atomic |
| 4 Concurrency (no spurious failures, update serialization) | Unconditional put has no precondition; striped lock plus version check; mapped errors |
| 5 Streams (atomic, ordered, isolated, retention, idempotent enable) | Append in the write Function; commit-ordered ids; shard ids embed `table_id`; `XTRIM MINID`; reuse shards |
| 6 Conditions (evaluator parity; no dead code; docs match code) | Delegates to `extenddb_core`; narrow certified pushdown only; features not built are marked as proposed |
| 7 Query and Scan (limit, `LastEvaluatedKey`, parallel completeness, sort order) | `ZRANGEBYLEX` order; bucketed segments; no early termination |
| 8 Multi-tenancy (account isolation, table-name reuse) | Account in every key; `tid`-based keys |
| 9 Error fidelity | Valkey errors (`OOM`, `LOADING`, `READONLY`, `BUSY`, connection loss) are mapped to DynamoDB-compatible codes; none leak |
| 10 Operations (workers, cache coherence, `UpdateTable` idempotency) | Workers spawned via `spawn_workers`; GSI-presence cache with short TTL; idempotent `UpdateTable` |

Optional traits are all implemented, except `SnapshotEngine` in Phase 1 (see Backup). Per RFC-0002, a trait is
implemented fully or returns `Unsupported`, never half-implemented.

### Behavioral differences from DynamoDB (to record in `docs/differences-from-dynamodb.md`)

- Durability depends on Valkey configuration (profile table above). `latency` can lose about one second of
  acknowledged writes on a crash.
- The dataset must fit in memory, and a full instance refuses writes.
- Phase 1 backups are not point-in-time. `RestoreTableToPointInTime` is not supported until a change log exists.
- GSIs are strongly consistent, as on MongoDB and SQLite.
- There is no vector search. Vector indexes and `SearchVectors` are refused.
- Long `Scan` or `Query` pages and 100-operation transactions briefly occupy the server thread. A latency-sensitive
  workload should not share an instance with long batch jobs.

### Future: cluster mode

Valkey Cluster shards by key hash slot. Functions can only touch keys in one slot, and `TransactWriteItems` can
span any items in an account. To make a partition-local write atomic, the item key, `sk` zset and TTL
entry need a hash tag derived from the partition key (`{tid:pk}`). Index entries and stream records live under
different partition keys, so a write that touches an index partition on another slot cannot be atomic with the
base write. Cluster mode would therefore need asynchronous GSIs (a queue entry in the base write's slot, as in
the Cassandra and PostgreSQL designs) and could not offer cross-partition `TransactWriteItems` without a protocol
like ADR-0017. That is a different backend in practice. The decision here is to keep v1 on a single primary
(with replicas for failover and optional eventually consistent reads), and to scale vertically or by running
one ExtendDB catalog per Valkey shard. A separate RFC covers cluster mode if demand appears.

## Benchmarking

The backend is justified only if it is measurably faster, so the benchmark is part of the design and is
built first.

### Questions the benchmark must answer

1. Does Valkey reach the sub-ms targets at L1 and L2, and with what headroom?
2. How much faster is it than each existing backend for each operation, at equal durability class?
3. Where does it fall over: memory per item, hot-key contention, large transactions, scan pages, restart time?
4. Does latency stay flat as data grows (1M, 10M, 100M items)?

### Layers

| Layer | What is measured | How |
|---|---|---|
| Floor | The server and network without ExtendDB | `valkey-benchmark -t get,set -P 1`; `PING` round trip |
| L0 storage | `DataEngine` and `TableEngine` calls in process, no HTTP | A harness binary links the backend crate and drives the traits directly, one table per run. Isolates driver and database from the server stack |
| L1 server | Request received to response written | The server's own latency metrics (`SuccessfulRequestLatency`, `StorageQueryLatency`, `PoolAcquireLatency`), read from `/metrics` before and after a run. Attributes time to storage vs the rest |
| L2 wire | What an SDK sees on the wire | A native load generator (Rust, `hyper` plus SigV4 signing, TLS, keep-alive) with HdrHistogram. A Python or Java SDK adds its own overhead (about a millisecond for boto3) that would hide the signal, so SDK runs are reported separately as L3 and not used for the gate |

The L0 and L2 numbers together give the budget, and the difference between L2 and L0 is the cost of the server stack,
which is the same for every backend. That is how the comparison stays fair.

Indicative budget for the 1 ms p99 target, to be replaced by measured values in Phase 0: network and TLS record
handling about 100 µs, HTTP and JSON about 100 µs, SigV4 plus cached authorization about 50 µs, storage call
about 300 µs, leaving about 450 µs for scheduling jitter and tail.

### Load generator

- **Closed loop** (fixed connections, each sends the next request after the previous returns) for throughput and
  the saturation curve, at 1, 8, 32 and 128 connections.
- **Open loop** (fixed arrival rate, latency measured from the *scheduled* send time) for latency under a given
  load. This avoids coordinated omission, which closed-loop tools hide. Rates are set at 25%, 50% and 75% of the
  measured closed-loop saturation of the backend under test, and of the slowest backend, so there is a common
  rate every backend sustains.
- Warm-up of at least 60 s discarded; at least 5 measurement runs of at least 120 s; report median of runs with the
  min and max, plus p50, p90, p99, p99.9 and max per operation, error rate and throughput.
- Client and server pinned to separate cores, CPU governor fixed, host otherwise idle (the existing PR8
  record documents what happens when that is not controlled).

### Workloads

| Id | Mix | Notes |
|---|---|---|
| W1 | 100% `GetItem` | Item sizes 100 B, 1 KB, 10 KB, 100 KB; uniform and Zipfian (0.99) keys |
| W2 | 100% `PutItem`, unconditional | Same sizes |
| W3 | 95% `GetItem`, 5% `PutItem` | YCSB-B shape |
| W4 | 50% `GetItem`, 50% `UpdateItem` (SET) | YCSB-A shape |
| W5 | `UpdateItem ADD counter` on one hot key | 1, 10 and 50+ concurrent clients; checks the final count (RFC-0003 4.4) |
| W6 | Conditional `PutItem` with `attribute_not_exists` | And a general condition, to show the 1-vs-2 round-trip difference |
| W7 | `Query`, sort-key range | Pages of 10 and 100 items; ascending and descending; `begins_with` |
| W8 | `Query` on a GSI, plus writes that change the GSI key | Checks index maintenance cost and correctness |
| W9 | `TransactWriteItems` | 2, 4 and 25 items; conflicting and non-conflicting |
| W10 | `BatchGetItem` (100) and `BatchWriteItem` (25) | |
| W11 | `Scan` pages and parallel scan | 1, 4 and 16 segments |
| W12 | Streams: write with capture, then `GetRecords` | Consumer lag and write overhead |
| W13 | TTL: sustained expiry rate | Worker throughput and stream `REMOVE` records |
| W15 | Mixed production-like | 80/15/5 get/update/query, Zipfian, with a GSI and streams on |

Dataset sizes 1M, 10M and 100M items where memory allows (the 100M run applies to the disk-based backends and Valkey
on a host sized for it), with the table pre-loaded through the wire, then a restart so caches are cold, then a
warm-up.

### Comparison matrix and fairness

Backends under test: Valkey, PostgreSQL 16, SQLite (file, WAL), SQLite in memory
(`sqlite-memory`, the true lower bound for an in-process store), MongoDB 7 (replica set), Cassandra 4.1
(single node). Optionally Amazon DynamoDB and DynamoDB Local as an external reference, clearly labelled as
different systems.

Throughput and latency are only comparable at equal durability, so each backend runs in two classes:

| Class | Meaning | Valkey | PostgreSQL | SQLite | MongoDB | Cassandra |
|---|---|---|---|---|---|---|
| D0 | Ack after memory or OS cache | `appendfsync everysec` | `synchronous_commit=off` | WAL, `synchronous=NORMAL` | `w:1, j:false` | `commitlog_sync=periodic` |
| D1 | Ack after durable commit | `appendfsync always` plus `WAIT 1` | `synchronous_commit=on` | WAL, `synchronous=FULL` | `w:majority, j:true` | `commitlog_sync=batch` |

Results are reported for D0 and D1 side by side, never mixed. Every backend runs behind the same ExtendDB binary
build profile (release, same feature set apart from the backend), the same TLS and SigV4 settings, the same
auth cache, the same table schema (one GSI, streams off unless the workload says otherwise), the same item
generator and the same connection pool bounds. Database memory limits are set to comparable values, and each
backend's own configuration is tuned in good faith to its documentation, with every non-default setting
recorded in the report.

### Additional measurements

- **Memory per item** (resident set per million items at 1 KB, with one GSI) for Valkey versus the disk-based
  backends' store size, as a cost ratio.
- **Crash recovery.** `kill -9` during W2 at D0 and D1: count acknowledged-but-lost writes per backend. This
  is the measured version of the durability table.
- **Restart time** to serve (AOF replay or RDB load) at 1M, 10M, 100M items.
- **Replication lag** and failover time with one replica.
- **Server-thread interference.** p99 of W1 while a 100-operation `TransactWriteItems` loop and a 1 MB scan
  loop run on the same instance.
- **Experiment E2.** Pool shape: one multiplexed connection versus N, versus dedicated connections per in-flight
  request. Once `valkey-glide` reaches GA, compare `valkey-glide` with the `redis` crate before switching
  ("Client library").
- **Experiment E3.** Item blob format: DynamoDB JSON versus a compact binary form, effect on L0 latency and bytes.

### Reporting and gates

Results are committed as design records in the style of `docs/design/15-backup-restore-bench-pr*.md`: host
specification (cores, memory, kernel, database versions), every non-default setting, raw histograms kept beside
the PR, and a statement of what was not held constant. The harness lives under `devtools/` (proposed names
`devtools/run-bench` and a `bench` crate that is not part of the default workspace build) and is runnable against any
backend, so the comparison can be repeated by anyone and by CI on a schedule, with regressions tracked against the
last record.

Gates (proposed, ratified after Phase 0 from measured data):

| Gate | Condition |
|---|---|
| G1 Latency target | L1 p99 under 1 ms for W1, W2 and W4 at 1 KB and at most 50% of saturation, on the reference host |
| G2 Justification | Valkey beats the best of PostgreSQL, SQLite-file and MongoDB on p50 and p99 for W1, W2 and W4 by a margin set in Phase 0 (a 3x p99 improvement is the starting proposal), at equal durability class. If it does not, the backend is not carried |
| G3 Correctness under load | The RFC-0003 stress scenarios pass during the runs (hot-key counter exact, no 500s, no cross-tenant stream leakage) |
| G4 No regression of others | Adding the crate does not change other backends' build or test results (RFC-0002 architectural discipline) |

## Testing

- **Unit tests** in the crate: key and sort-key encodings (round trip, order against a reference comparator,
  38-digit and exponent boundaries, binary length-ordering), index-entry construction, sequence-number
  formatting, shard-id derivation, error mapping. Property tests for the encoding order and for the pushdown
  parity with `evaluate_condition`.
- **Function tests**, directly against Valkey: each Function under version mismatch, absent items, repeated
  index keys and token replays.
- **Conformance.** The existing dual-target Rust suite (`tests/rust/`) and the Python pytest suite run unchanged
  against a Valkey-backed server, through a new `devtools/run-valkey-tests` modelled on `devtools/run-mongodb-tests`
  and `devtools/run-tests --backend valkey`. The RFC-0003 stress scenarios are included.
- **CI.** A `.github/workflows/integration-valkey.yml` workflow with a matrix: Valkey 8.x and 9.x. The
  `valkey-integration` job is required before the backend can leave Experimental.
- **Crash and recovery tests.** Kill and restart Valkey with AOF and with RDB, and confirm the catalog and
  tables survive, and that startup refuses unsafe settings (`maxmemory-policy allkeys-lru`, no persistence).
- Helper scripts follow the existing `devtools/check-*-catalog-lock` and `check-*-older-binary` conventions.

## Implementation plan

| Phase | Content | Exit criteria |
|---|---|---|
| 0. Spike and gate | Minimal `get_item`, `put_item` (with one GSI, stream append and TTL entry) in a throwaway crate; the L0 harness; floor and comparison against SQLite-memory, SQLite-file and PostgreSQL at W1, W2, W4 | G1 and G2 evidence on the reference host. A decision to proceed, to proceed with revised targets, or to stop |
| 1. Core backend | Crate skeleton and registration; catalog and IAM stores; `TableEngine`, `DataEngine`, `MetadataEngine`; Functions and loader; tests and CI; experimental tier | Full conformance except snapshots; `devtools/run-valkey-tests` and the CI job green |
| 2. Streams, TTL, batch | Streams and shards, TTL worker, backfill workers, transactions, idempotency; E2 and E3 | All RFC-0003 stress scenarios pass |
| 3. Benchmark record and hardening | Optional snapshot undo log; full benchmark suite, crash tests, restart tests; documentation (setup guide, `differences-from-dynamodb.md`, troubleshooting); tier proposal | Maintainers agree that CI has been reliably green and the limits fit the proposed tier |

### Tier

The backend enters as **Experimental** under the README tier definitions. Moving to Beta requires a reliably green
required CI job, the benchmark record, and the known limits of this RFC being acceptable for production within
their stated bounds. Stable would additionally need point-in-time snapshots and a tested upgrade path across
catalog versions.

### Implementation summary

| Area | Change |
|---|---|
| `crates/storage-valkey/` | New crate: backend descriptor, catalog and IAM stores, table and data engines, Functions library, workers |
| `crates/bin/Cargo.toml`, `crates/bin/src/main.rs` | `valkey` feature, `set_backend` call, mutual-exclusion check |
| `Cargo.toml` (workspace) | New crate and client dependency |
| `devtools/` | `run-valkey-tests`, `check-valkey-*` helpers, `run-bench` |
| `.github/workflows/` | `integration-valkey.yml`, scheduled benchmark workflow |
| `docs/` | `local-valkey-setup.md`, `differences-from-dynamodb.md`, `design/NN-storage-valkey.md`, benchmark records, ADRs for decisions below |
| `extenddb.sample.toml` | `[storage.valkey]` section |

No changes to `crates/engine/`, `crates/server/`, `crates/storage/` (trait definitions), `crates/auth/`
or `crates/core/`. If Phase 0 finds that a trait needs to change (for example a hook for striped locking), that
change goes through its own RFC.

### Candidate ADRs

Functions-based atomicity and the generic-Function rule (no DynamoDB semantics in Lua); memcomparable sort-key
encoding; registry buckets and parallel-scan segment function; stream storage on Valkey Streams; durability
profiles and startup refusals.

## Drawbacks

These apply to both designs, except the Lua code base, the optimistic read round trip and the weak Phase 1
backups, which are the Functions design's. Module-native's own cons are in its "Pros and Cons".

- **Durability is the operator's job.** The default profile can lose about a second of acknowledged writes, and the
  catalog shares that exposure. A new user can build an unsafe setup, so the startup checks are essential and still do
  not make Valkey a database of record.
- **Memory-bound and costly per GB.** The whole dataset, including every index entry, is in RAM. At large sizes
  the cost per item is higher than every other backend.
- **Single-threaded execution.** One slow Function stalls all clients. Bounded pages and transactions limit
  this, but a noisy workload degrades latency for everyone, which hurts the very goal the backend exists for.
- **No horizontal scale in v1.** One primary per catalog. Cluster mode is a separate and difficult problem.
- **Lua Functions are a second code base** (small, generic, but separately tested and versioned), plus a loading
  and upgrade protocol.
- **Optimistic reads add a round trip** for conditional writes and `UpdateItem`. Without a server-side
  expression evaluator, which this RFC rejects as a duplicate of `extenddb_core`, two round trips is the floor.
- **Phase 1 backups are weak** (non-PIT) until the undo-log snapshot lands.
- **Another backend to maintain**, with its own CI matrix (Valkey versions), in a project that already carries four.

## Alternatives

- **Valkey as a cache in front of an existing backend (write-through or write-behind).** Reads would be fast, but
  writes pay both systems, consistency and invalidation become the hard problem, write-behind loses
  acknowledged writes on failure, and it needs two databases to operate. A cache layer in the engine is a
  separate proposal that could use any backend, and this RFC does not preclude it.
- **`WATCH`/`MULTI`/`EXEC` instead of Functions.** No Lua, but conditional logic still needs a read round trip
  and a retry, and multi-key conditional atomicity is limited. It costs more round trips on the hot path.
- **Valkey JSON module for items.** Gives path updates, but `UpdateItem` semantics (including list and set
  behavior) are implemented by `extenddb_core`, and a second implementation in the module would need to
  match it. Hashes with a blob are simpler and independent of any module.
- **Store items as plain `STRING`.** Slightly less memory per item than a hash for small items, but there is no
  place for `v`, `ix` and `ttl` without a binary header that Lua then has to parse. Phase 0 compares the two.
- **Redis OSS.** Its license has changed across releases (source-available terms, then AGPL for later versions),
  which needs a legal review against the project's Apache-2.0 distribution before it could be named a supported
  server. Valkey is BSD-3-Clause and needs no such review. Redis is not a target of this RFC.
- **Other protocol-compatible servers (Dragonfly, KeyDB).** Different execution models and Functions support.
  Not tested; not promised.
- **A native in-process memory backend** (not `sqlite-memory`) with no network hop. Faster than Valkey, but
  single-process, not shared, and nothing new to learn from. It is the L0 lower bound that
  `sqlite-memory` already represents in the benchmark.
- **Streams on sorted sets** with a time-index zset for retention. Works, but Valkey Streams already provide
  ordered ids and `MINID` trimming.
- **Valkey Functions instead of a module.** The full alternative design; see "Alternative design: Valkey
  Functions". It keeps the managed-service path, at the cost of a second round trip on conditional writes and
  transactions and the measured gaps in "Pros and Cons".

## Unresolved questions

1. **Reference hardware and version matrix.** Which host defines "sub-millisecond"? Which Valkey
   versions are in the CI matrix?
2. **Client library.** `valkey-glide` once its Rust client reaches GA, the `redis` crate until then. What counts
   as ready? This RFC proposes [#6915](https://github.com/valkey-io/valkey-glide/issues/6915) closed, an E2 run
   with no regression, and a license review.
3. **Item blob format.** DynamoDB JSON or a compact binary encoding (E3), and the migration implications if
   it changes after release.
4. **Server-thread interference.** What size caps on transactions, scan pages and batches keep other clients'
   p99 under target, and should they be configurable?
5. **Snapshot design.** Is the copy-on-write undo log worth its write-path check, or is Unsupported plus RDB
   backup acceptable for Beta?
6. **Durability default.** Is `latency` the right default, given the catalog shares it? An alternative is
   `durable` for the catalog keys only (a `WAIT` on catalog writes) and `latency` for data.
7. **Managed Valkey.** ElastiCache and MemoryDB restrict some commands and module sets. Does the Functions
   library load and run unchanged, and which profile does each support?
8. **Gate values.** Is a 3x p99 improvement over the best existing backend the right G2 margin, and what
   happens if the result is only sub-millisecond at D0?
9. **The Functions alternative.** This RFC prefers module-native. Should the Functions design also be carried
   for managed Valkey, and if so, after module-native or alongside it?

The specific feedback requested from reviewers: the Functions-with-optimistic-reads design (one versus two round trips),
the durability profiles and startup refusals, and whether the benchmark gates are the right bar for carrying the backend.

## Prior art

- **Valkey Functions and Lua scripting.** The documented way to run atomic multi-key logic on the server,
  and the reason this design needs no transaction protocol.
- **Valkey Search** (valkey-io/valkey-search). Vector, tag, numeric and, from 1.2, full-text indexing over
  hashes and JSON, with `FT.SEARCH` and aggregations. Similar to RediSearch in query surface.
- **Amazon MemoryDB.** Valkey-compatible with a durable multi-AZ log: the managed form of the `durable`
  profile, with higher write latency.
- **Amazon DynamoDB Accelerator (DAX) and ElastiCache in front of DynamoDB.** Evidence that DynamoDB users
  want in-memory latency. DAX is a cache, which is the alternative this RFC rejects for ExtendDB.
- **Cassandra backend design (ADR-0010, 0012, 0017, 0020).** The same DynamoDB semantics built without
  transactions: a useful reference for what is hard (TTL with stream records, transactions, GSIs), and for
  what Functions make easier here.
- **MongoDB backend RFC.** Source of the netstring identity, the additive pagination bound, the pushdown
  analyzer discipline, the startup refusal of unsafe settings and the per-shard sequence design that this
  RFC adapts.
- **YCSB** (workload shapes) and **wrk2** (open-loop, coordinated-omission-corrected latency measurement) for
  the benchmark method.

---

## License

Copyright 2026 ExtendDB contributors. Licensed under the Apache License, Version 2.0.
See [LICENSE](../../LICENSE) for the full text.

This software is provided "as is" without warranty of any kind. ExtendDB is an open
source project maintained by AWS. It is not Amazon DynamoDB or an AWS service.
"DynamoDB" is a trademark of Amazon.com, Inc. or its affiliates.

## Appendix A: module-native evidence

### Design details

The catalog needs no DynamoDB semantics, only "check these, then write these, atomically". One generic command,
`DDB.CX`, runs a list of read-only preconditions, each compared with an expected reply, and only if all pass, a
list of writes. Every `CatalogStore` trait is built on it. Cascading deletes remove children in bounded batches,
then delete the owner with a command that requires its child indexes to be empty.

Long jobs run as bounded steps of one command each: GSI backfill 256 items, `DeleteTable` 512, snapshot reads
256 partitions or 4 MiB, restore loads 250 items or 1 MiB, Query and Scan pages 10,000 items or 8 MiB.

The backend crate is `crates/storage-valkey` (`extenddb-storage-valkey`), as in this RFC. Outside its own wire
crate it depends on `extenddb-storage`, `extenddb-core`, `extenddb-auth` and `extenddb-cache`, and on no other
backend (RFC-0002 "Architectural discipline"; `criterion1/cargo-tree.txt`).

| Key pattern | Contents |
|---|---|
| `xv:p:{<table_id>:<hash>}:<pk>` | One partition, a module type: an ordered map from encoded sort key to stored item, plus one map per LSI |
| `xv:p:{<table_id>.<index_id>:<hash>}:<ipk>` | One GSI partition, same type |
| `xv:d:{<table_id>}` | Scan directory, a sorted set in hash order, so parallel scan segments are hash ranges |
| `xv:e:{<table_id>}` | TTL expiry index, a sorted set kept by the write command |
| `xv:s:{<shard_id>}` | Stream shard log |
| `xv:c:{c}:...` | Catalog. Every catalog key shares the hash tag `{c}`, so a catalog write touches one slot |

A stored item is a format byte and a binary encoding, zstd compressed above 256 B when that saves an eighth. The
module stores and returns the compressed bytes and the client decompresses them, so a read costs Valkey no extra
CPU.

### Compared with the Functions design

| | Functions design | Module-native |
|---|---|---|
| Code in the server | Generic Lua Functions with no DynamoDB semantics | A Rust module running `extenddb_core`, the evaluator every backend uses |
| Round trips, conditional writes and `UpdateItem` | 2 (1 for the key-existence pushdown) | 1 |
| Where the condition is evaluated | In Rust, between a read and a versioned `FCALL` | In the module |
| Contention | Striped lock and retry | No version check or retry |
| Round trips, `TransactWriteItems` | 2 | 1 |
| Idempotency token check | Inside the write `FCALL` | In the same command |
| Item storage | Hash | Partition module type |
| Item encoding | DynamoDB JSON blob | Binary, compressed above 256 B |
| Catalog | Hashes and sets under `{p}:cat:` | `DDB.CX` conditional multi-key writes, with a durability barrier per write (`catalog_sync`) |
| Snapshots | `Unsupported` until an optional undo log in Phase 3 | Built as per-item copy-on-write snapshot sessions |
| Vector search | None | Exact scan in the module (ADR-0004), serving `SearchVectors` |
| Managed services | Depends on each provider's command list (Unresolved question 7) | None, since ElastiCache and MemoryDB cannot load custom modules |
| Upgrade | `FUNCTION LOAD REPLACE` before serving | Module and binary from one commit |
| Mixed versions | Not stated | Module N is to accept wire versions N-1 and N (analyzed, not tested) |
| Slow server-side code | Stalls the server | Stalls the server |
| Panic in module code | Not applicable | Caught and answered as an error |
| Abort in module code | Not applicable | Kills the server |

### Benchmark setup

The equal-durability benchmarks ran serially on one host on 2026-11-26 (UTC). The server under test (ExtendDB
plus its database) ran on CPUs 16-23 and the benchmark driver (`xvbench`) on CPUs 24-31, over loopback.
PostgreSQL 16.10 and SQLite ran behind ExtendDB `5252eda`. module-native ran at `e128e79` for the D0 benchmarks,
L2 latency and conformance, and at `dabe60e` for the D1 benchmarks. Valkey was `6c11c7f` (unstable) with AOF
on. kv workloads use 100,000 items of 1 KB.

The knee is the highest rate step that passed: p99 at most 100 ms, p50 at most 20 ms, error ratio at most 0.5%,
and at least 95% of the offered rate delivered (scan/full: p99 2 s, p50 1 s). `>=` means no step failed, so the
knee is a lower bound. p50 and p99 are at the "Rate" column, a fixed rate shared by every backend. The driver
adds up to about 1 ms of delay at p50 (`docs/recommendation.md:541`), so its p50s are not L2 latencies. The
"L2 latency" table is. For scan/full, one op is one full scan.

- **D0:** Valkey `appendfsync everysec`, PostgreSQL `synchronous_commit=off`, SQLite WAL with
  `synchronous=NORMAL` (hard-coded in ExtendDB), as in Benchmarking ("Comparison matrix and fairness").
- **D1:** Valkey `appendfsync always`, PostgreSQL `synchronous_commit=on`, as in the same section. Both
  acknowledge after a local fsync, with no replica. This RFC's D1 adds `WAIT 1` for Valkey. That variant ran separately ("D1 with a replica").
  SQLite has no D1 run because its synchronous mode is fixed.

The settings each run used are recorded in its `meta.json`.

### D0

Source: `bench/d0-table.md`, built from `bench/d0/{postgres,sqlite}/` and `bench/d0-native/module-native/`.

| Workload | Rate ops/s | PostgreSQL knee ops/s | PostgreSQL p50 ms | PostgreSQL p99 ms | SQLite knee ops/s | SQLite p50 ms | SQLite p99 ms | module-native knee ops/s | module-native p50 ms | module-native p99 ms |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cond/put-contention | 1500 | 3750 | 1.78 | 2.95 | 4125 | 1.51 | 8.16 | 48000 | 1.25 | 2.5 |
| gsi/query | 100 | 400 | 16.58 | 18.16 | >= 800 | 15.88 | 20.19 | >= 6400 | 2.53 | 3.74 |
| kv/getitem-1kb | 4000 | 16000 | 1.39 | 2.33 | >= 32000 | 1.24 | 2.62 | 56000 | 1.28 | 2.76 |
| kv/mixed-rw | 4000 | 6000 | 1.61 | 42.91 | 11000 | 1.57 | 3.32 | 48000 | 1.29 | 2.48 |
| kv/putitem-1kb | 1750 | 7000 | 1.7 | 5.12 | 3937.5 | 1.77 | 38.82 | 42000 | 1.26 | 2.54 |
| kv/updateitem-1kb | 1062.5 | 2921.88 | 1.82 | 3.07 | 3187.5 | 1.5 | 37.5 | 34000 | 1.27 | 2.52 |
| query/pk-range | 400 | 1100 | 3.45 | 5.22 | 1600 | 3.28 | 4.99 | 4800 | 3.15 | 4.41 |
| scan/full | 2.38 | 9.5 | 304.64 | 319.49 | 8.31 | 352.51 | 380.93 | 23.75 | 216.83 | 227.33 |
| txn/twi-hotset | 300 | 900 | 4.24 | 6.83 | 675 | 2.24 | 17.55 | >= 19200 | 1.46 | 2.71 |

module-native's knee is above PostgreSQL's on every workload. Against SQLite it cannot be ranked on getitem and
gsi/query, where SQLite never failed. What bounded the knees (`bench/d0-bounds.txt`, the lowest failing step):
module-native's putitem, getitem, mixed-rw and put-contention failed with the driver at 6.4 to 7.3 of its 8 cores
and 69.8 to 89.6 ms of send lag, so those four are lower bounds on the backend. Its updateitem failed with the
server at 7.2 cores, pk-range at 6.7 and scan/full at 7.0. PostgreSQL failed with its driver under 5 cores on
every workload.

### D1

Source: `bench/d1-table.md`, built from `bench/d1/postgres/` and `bench/d1-native/module-native/`.

| Workload | Rate ops/s | PostgreSQL knee ops/s | PostgreSQL p50 ms | PostgreSQL p99 ms | module-native knee ops/s | module-native p50 ms | module-native p99 ms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| cond/put-contention | 1500 | 6000 | 1.95 | 4.39 | 36000 | 2.63 | 7.96 |
| gsi/query | 100 | 400 | 17.68 | 20.27 | 325 | 5.02 | 7.24 |
| kv/getitem-1kb | 4000 | 16000 | 1.41 | 3.84 | 56000 | 1.28 | 2.78 |
| kv/mixed-rw | 4000 | 3000 | 1.52 | 115.58 | 40000 | 5.7 | 9.14 |
| kv/putitem-1kb | 1750 | 7000 | 2.73 | 6.58 | 13125 | 6.05 | 9.07 |
| kv/updateitem-1kb | 1062.5 | 4250 | 2.71 | 4.76 | 10625 | 5.95 | 9.61 |
| query/pk-range | 400 | 1600 | 3.43 | 5.27 | 4800 | 3.15 | 4.43 |
| scan/full | 2.38 | 9.5 | 310.53 | 320 | 23.75 | 220.03 | 232.58 |
| txn/twi-hotset | 300 | 900 | 5.52 | 885.25 | 4800 | 4.59 | 7.27 |

module-native's knee is higher on 8 of 9 workloads. The loss is gsi/query, 325 against 400: it fails at 350/s on
p50 (35.7 ms) with the server at 0.3 cores (`bench/d1-bounds.txt:3`), so the limit is fsync latency in the
update-then-query chain, not CPU. At the fixed rate its write p50 is above PostgreSQL's on putitem, updateitem, mixed-rw and
put-contention (putitem 6.05 against 2.73 ms), and below it on txn/twi-hotset (4.59 against 5.52 ms).

### D1 with a replica

This run used `appendfsync always`, `WAIT 1` on item writes and `catalog_sync = "replica"`. It drove PutItem
through the ExtendDB load generator, not the benchmark driver (`bench/d1-replica-spot/summary.txt`). With the
default 4 connections every request failed. `WAIT` holds its connection until a replica acknowledges, and the
backend multiplexes requests over those connections. The replica run used 64 connections. The no-replica run is
the same load generator without a replica. Where the replica run fell short of the offered rate, the table gives
the rate it delivered instead of its latency.

| Offered PutItem/s | No replica p50 ms | No replica p99 ms | Replica p50 ms | Replica p99 ms | Replica delivered PutItem/s |
|---|---|---|---|---|---|
| 1000 | 4.92 | 7.06 | 18.05 | 21.63 | |
| 3500 | 6.46 | 9.33 | 18.89 | 25.50 | |
| 7000 | 6.65 | 10.88 | | | 6074 |
| 10500 | 6.68 | 11.26 | | | 6067 |

### L2 latency

PutItem of 1 KB at 3,500/s for 30 s, open loop, through the ExtendDB load generator over loopback HTTPS with 32
HTTP/2 connections. Source: `bench/spot/<class>/<backend>/loadgen/summary.md`, "Latency" table.

| Class | Backend | p50 µs | p99 µs |
|---|---|---|---|
| D0 | module-native | 373 | 1627 |
| D0 | PostgreSQL | 624 | 801 |
| D0 | SQLite | 498 | 31487 |
| D1 | module-native | 6095 | 9983 |
| D1 | PostgreSQL | 2131 | 12391 |

### Conformance, memory, crashes and stalls

Conformance ran at the same ExtendDB commit for every backend. Source: `conformance-final/summary.md` and
`baseline-5252eda/*/summary.md`.

| Suite | Backend | Pass | Fail | Skip | Error |
| --- | --- | --- | --- | --- | --- |
| paritysuite | PostgreSQL | 1621 | 234 | 65 |  |
| paritysuite | SQLite | 1672 | 241 | 7 |  |
| paritysuite | module-native | 1672 | 241 | 7 |  |
| pytest | PostgreSQL | 6204 | 0 | 126 | 0 |
| pytest | SQLite | 6257 | 0 | 36 | 0 |
| pytest | module-native | 6233 | 1 | 40 | 0 |
| comprehensive | PostgreSQL | 668 | 0 | 0 |  |
| comprehensive | SQLite | 668 | 0 | 0 |  |
| comprehensive | module-native | 668 | 0 | 0 |  |
| rust-integration | PostgreSQL | 570 | 0 | 0 |  |
| rust-integration | SQLite | 570 | 0 | 0 |  |
| rust-integration | module-native | 570 | 0 | 0 |  |

The pytest failure opens the catalog through the SQLite path setting, a harness limit
(`docs/options/module-native.md:136`).

- **Memory per 1 KB item** at 100,000 items, each run's `summary.md:9`: PostgreSQL 1215 B (database size on
  disk), SQLite 1425 B (file plus WAL), module-native 1201 B (Valkey `used_memory`). The bench payload is random
  alphanumeric, so compression saves only entropy coding; JSON-like items compress more.
- **kill -9 of Valkey during writes** (process crash, page cache survives; `durability/kill9.txt`): 0
  acknowledged increments lost of 6667 under `everysec` and of 6493 under `always`. A host crash was not tested.
- **Long jobs on 1,000,000 items** (`stall-1m/stall.txt`), with GetItem at 1,000/s on another table: GSI
  backfill took 208.2 s with a longest command of 7 ms; backup took 6.3 s with no latency event; `DeleteTable`
  took 103.0 s with a longest command of 4 ms. GetItem p99 per 10 s step peaked at 6.83, 1.13 and 15.53 ms in
  those phases. The host was not idle during this run (`docs/options/module-native.md:294`).

### Durability findings

- **`WAITAOF` under `everysec` is not a barrier** on Valkey `6c11c7f`. 300 catalog writes, each followed by
  `WAITAOF 1 0`, were all acknowledged with 34 fdatasync calls (`durability/catalog-barrier.txt:2`); with a
  one-line patch every acknowledgement waited for an fsync, at a p50 of 1002500.8 µs (line 4). Later work
  found that patch incomplete. madolson/valkey#240 completes it, and #241 fixes a separate `WAITAOF` bug
  (`docs/options/module-native.md:221-222`). This matters to any profile that uses `WAITAOF` as a barrier under
  `everysec`.
- **Async replication can resurrect a revoked credential.** After a failover to a lagging replica, a revoked
  access key came back as `Active` (`durability/failover-everysec.txt:7`). With `catalog_sync = "replica"` the
  revoke is acknowledged only after `WAIT 1` and a local `WAITAOF 1 0`, and otherwise fails with 503 (line 8). On
  the patched Valkey that barrier costs a catalog write a p50 of 5595.2 µs under `always`, against 3605.8 µs
  without it (`durability/failover-always.txt:9,13`), and 1003813.1 µs under `everysec`, where it waits for the
  once-a-second fsync (`durability/failover-everysec.txt:13`). This is one answer to Unresolved question 6: a
  barrier on catalog writes only.

### Against the Functions design

The equal-durability benchmarks did not include a Functions backend. A benchmark run of the same evaluation on
2026-11-20, with a 16-core driver on a quiet host, ran the Functions approach (items as hashes and one Lua
library over `FCALL`, built before this RFC, not its exact key layout) beside the module's data plane (the same
data plane module-native keeps, with a SQLite catalog). The upper bound is the first rate that failed, shown
where both knees are equal. Source: `results/matrix/2026-11-20-followup/SUMMARY.md`.

| Workload | Durability | Functions knee ops/s | Functions upper bound ops/s | Module knee ops/s | Module upper bound ops/s |
|---|---|---|---|---|---|
| kv/putitem-1kb | everysec | 35000 | | 49000 | |
| kv/getitem-1kb | everysec | 60000 | | 48000 | |
| kv/updateitem-1kb | everysec | 29750 | | 34000 | |
| kv/mixed-rw | everysec | 44000 | | 44000 | |
| cond/put-contention | everysec | 42000 | | 48000 | |
| query/pk-range | everysec | 1600 | | 3000 | |
| gsi/query | everysec | 6400 | 12800 | 6400 | 12800 |
| txn/twi-hotset | everysec | 4800 | | 9600 | |
| kv/putitem-1kb | always | 10500 | | 14000 | |
| kv/updateitem-1kb | always | 8500 | | 12750 | |
| txn/twi-hotset | always | 487.5 | | 8400 | |

The module leads on writes (putitem 49000 against 35000), pk-range (3000 against 1600) and hot-set
transactions (9600 against 4800 under `everysec`, 8400 against 487.5 under `always`). mixed-rw and gsi/query
tie. scan/full is left out because in that run it depended on what had run before on the instance
(`docs/recommendation.md:139`). These knees are not comparable with the D0 and D1 tables above, which used an
8-core driver.

Functions leads only on getitem (60000 against 48000). Both stop on server CPU, nearly all of it ExtendDB's: at
the lowest failing step Functions used 7.35 ExtendDB and 0.18 Valkey cores, the module 7.14 and 0.18. Both cost
0.18 CPU seconds per 1,000 ops at the 50% step, not the failing one. The module's first run failed at 52000 with
transport and overload errors.

A fresh-instance recheck of the module passed 56000, one step below 60000. Knees vary by about one step between
runs (7 to 15%), and the module's own getitem moved two steps, from 48000 to 56000. The cause of the gap was not
measured.

### Against the gates

- **G1** (Benchmarking, "Reporting and gates") needs L1 latency from the server's own metrics, which these runs did not record.
- **L2 p50 under 1 ms** holds at D0 for module-native PutItem (373 µs at 3,500/s), and for PostgreSQL and SQLite
  at that rate too. At D1 no backend meets it. PutItem is the only operation measured this way.
- **G2** (3x the best p99 at equal durability) is not met. At the D0 fixed rate module-native's getitem p99 is
  above PostgreSQL's (2.76 against 2.33 ms), and at L2 its PutItem p99 is above PostgreSQL's (1627 against
  801 µs). MongoDB was not measured.

What the data does show is throughput: knees above PostgreSQL's on every D0 workload and on 8 of 9 at D1.
