## Overview

Permazen includes a well-defined **key/value database** API along with several implementations based on existing technologies. This page describes the API generally and discusses the provided implementations.

Click on the hyperlinks to view API Javadocs.

## Overview of Key/Value API

The key/value API defines these concepts:

### KVStore

A [`KVStore`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/KVStore.html) is just a map with `byte[]` keys and values. The map is _sorted_, meaning it's efficient to find the next or previous key, and keys iterate in either direction in unsigned lexicographical order. In other words, underneath the covers is some kind of balanced tree data structure (not just a simple hash table).

In some cases a `KVStore` may be read-only. Such a `KVStore` can be wrapped in a [`MutableView`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/mvcc/MutableView.html) to make it mutable. The `MutableView` will simply record all of the mutations applied. Then later, you can grab the saved-up mutations and apply them somewhere else, serialize them to send over the network, or whatever.

### AtomicKVStore

An [`AtomicKVStore`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/mvcc/AtomicKVStore.html) is a read-only `KVStore` that, in addition, supports atomic "snapshots" and atomic application of batched mutations. This API closely follows that provided by [log-structured](https://en.wikipedia.org/wiki/Log-structured_merge-tree) stores like LevelDB and RocksDB.

### KVDatabase and KVTransaction

A [`KVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/KVDatabase.html) is a key/value database. This API is very simple; the only useful thing you can do with it is create a [`KVTransaction`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/KVTransaction.html).

A `KVTransaction` is just a `KVStore` that provides the transaction's view into the key/value database, plus a few additional methods like `commit()` and `rollback()`.

Some types of `KVTransaction`s (especially those based on an underlying `AtomicKVStore` style technology like Google Spanner) support *mutable snapshots* via `mutableSnapshot()`. This is an efficiently created, semi-permanent "freeze frame" copy of all the data entire transaction. Even when the original transaction is closed, the mutable snapshot can still be accessed. Moreover, accessing it doesn't create conflicts with other transactions.

Some types of `KVTransaction`s also support creating *key watches* via `watchKey()`. This basically sets up a "trigger" that outlives the original transaction and fires later when some other transaction commits a change to the specified key. Especially in clustered databases, it's a convenient way to wakeup threads on remote nodes.

### KVTransaction Semantics

In general, the precise semantics (e.g., whether ACID-compliant) of a `KVTransaction` are derived from the underlying technology. In order to support a wide variety of technologies, there are a couple of subtleties built-in to the `KVTransaction` API you should be aware of.

First, virtually every database technology that supports concurrent transactions has notions of lock timeouts and/or optimistic lock failures. This broad category includes any condition where the database cannot allow a transaction to proceed because doing so would violate some guarantee such as consistency or isolation.

Because these errors happen randomly depending on what other activity happens to be occurring, they are considered transient conditions, and the appropriate response is to simply start the transaction over from the beginning and retry.

In Permazen, retryable errors appear as [`RetryTransactionException`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/RetryTransactionException.html)'s. You can handle these manually yourself in a retry loop, or for Spring users, the [DellRoad Stuff](https://github.com/archiecobbs/dellroad-stuff/) library provides the [@RetryTransaction](http://archiecobbs.github.io/dellroad-stuff/site/apidocs/index.html?org/dellroad/stuff/spring/RetryTransaction.html) annotation that automatically retries transactions:

```java
    @RetryTransaction
    @Transactional
    public void doSomething() {
        // Do work here ...
    }
```

Also see [Spring Retry](http://docs.spring.io/spring-batch/trunk/reference/html/retry.html) which does the same thing.

For some key/value databases, a `RetryTransactionException` thrown by `commit()` does not imply that the transaction did not actually get committed. Consider for example a clustered database where the network fails at just the right moment, such that the local node cannot know for sure whether the other nodes "got the message". Because of the uncertainty, the local node is forced to throw the exception.

This fact has an important implication: transactions should be written to be _idempotent_ in case a committed transaction is retried.

Secondly, for some key/value databases, the data seen in a transaction is not guaranteed to be valid unless the transaction is committed - _even for read-only transactions_. This is typical for databases that are clustered over multiple machines such as Raft and Google Spanner (see below).

### MVCC Databases

Permazen includes [support](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/mvcc/SnapshotKVDatabase.html) for converting any `AtomicKVStore` into a full-fledged transactional `KVdatabase`, using a straightforward MVCC versioning scheme that provides linearizable semantics. As you might guess, this involves creating transactions by taking atomic snapshots and wrapping them in `MutableView`'s, applying the batched mutations on transaction `commit()`, and performing conflict resolution to ensure consistency (see [`Reads`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/mvcc/Reads.html) and [`Writes`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/mvcc/Writes.html)).

## Performance Considerations

When using SQL technologies, it is typical for an entire set of rows to be read at once (rather than one row/column cell one at a time), and it is also common for queries to contain joins that link multiple objects together into one rowset. In effect, the SQL language serves not only to specify what data to fetch, but also how to _batch up_ that data for bulk transport. This means fewer database round trips are required, and therefore transaction performance is less sensitive to query latency. You are in effect sending a short computer program to the database, and the database is executing that program and sending you back the output.

The Permazen key/value API does not (yet) support an analogous way to "batch" query results. Each field access is converted directly into a lookup in the key/value database. As a result, when there is high latency associated with querying the key/value store (such as when using JDBC over a network connection), Permazen is likely to be much slower for bulk reads.

This can be partially mitigated by using the [`CachingKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/caching/CachingKVDatabase.html), which will perform read-ahead on key/value pairs using background threads. Note however that if using SQL, some JDBC connections (e.g., MySQL Connector/J), while thread-safe, are not designed for multi-threaded operation. For these the `CachingKVDatabase` may perform better when configured with a single thread. But even if fully multi-threaded, the caching layer cannot predict queries to disconnected regions of the key space.

Extending the key/value API to support batch queries, and taking advantage of this support in the existing key/value stores (especially SQL ones), is an area of current development. What's needed is the key/value database equivalent of a "short program" that could be sent to the database, with the output returned. An obvious choice of language for the "short program" would Java. In fact, at least one commercial database vendor ([VoltDB](https://www.voltdb.com/product/data-architecture/no-wait-design/)) is already using Java as its "stored procedure" language.

## `KVDatabase` Implementations

Permazen includes the following key/value implementations and support modules. Feel free to contribute, or write your own!

| **Module** | **Class** | **Technology** | **Description** |
|:------------------|:------------------|:--------|:--------------|
| `kv-array`   | [`ArrayKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/array/ArrayKVDatabase.html) | MVCC using [`AtomicArrayKVStore`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/array/AtomicArrayKVStore.html) | `ArrayKVStore` is a read-only `KVStore` implementation based on a straightforward linear array of keys and values. [`AtomicArrayKVStore`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/array/AtomicArrayKVStore.html) adds a write-ahead log and a background compaction thread. This is a good choice for a simple application that is not write-intensive and does not need to store a lot of data. Total key and value data must not exceed 2GB (each separately). Supports key watches, mutable snapshots, and hot-copy backups.    |
| `kv-bdb`    | [`BDBKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/bdb/BDBKVDatabase.html) | [Berkeley DB Java Edition](http://www.oracle.com/technetwork/database/berkeleydb/overview/index-093405.html) | Straightforward implementation using BDB. Relatively frequent locking conflicts tend to generate a lot of `RetryTransactionException`s. |
| `kv-caching`    | [`CachingKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/caching/CachingKVDatabase.html) | Background threads | A caching and pre-fetching layer for key/value databases that have high latency. Useful with SQL-based databases when the database is located remotely over the network. |
| `kv-cockroach`    | [`CockroachKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/cockroach/CockroachKVDatabase.html) | [CockroachDB](https://www.cockroachlabs.com/) | Straightforward SQL-style implementation on top of CockroachDB |
| `kv-fdb`   | [`FoundationKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/fdb/FoundationKVDatabase.html) | [FoundationDB](https://www.foundationdb.org/) | FoundationDB is back! It was swallowed up by Apple for a few years, but now they've open sourced it again. It's nearly a perfect match for Permazen. |
| `kv-leveldb`    | [`LevelDBKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/leveldb/LevelDBKVDatabase.html) | [Port](https://github.com/archiecobbs/leveldb) of [LevelDB](https://github.com/google/leveldb) to Java | Works but not heavily tested or highly maintained. Could use some love. |
| `kv-lmdb`    | [`LMDBKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/lmdb/LMDBKVDatabase.html) | [LMDB](http://www.lmdb.tech/doc/), specifically the [lmdbjava](https://github.com/lmdbjava/lmdbjava) Java port. | Seems to work but I haven't played with it much. |
| `kv-mssql`    | [`MSSQLKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/mssql/MSSQLKVDatabase.html) | [Microsoft SQL Server](https://en.wikipedia.org/wiki/Microsoft_SQL_Server) | SQL-style implementation on top of Microsoft SQL Server |
| `kv-mvstore`    | [`MVStoreKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/mvstore/MVStoreKVDatabase.html) | [MVStore](https://www.h2database.com/html/mvstore.html) is a persistent, log structured key-value store. It is used as default storage subsystem of H2. | Seems to work but I haven't played with it much. Also includes [`MVStoreAtomicKVStore`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/mvstore/MVStoreAtomicKVStore.html) |
| `kv-mysql`    | [`MySQLKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/mysql/MySQLKVDatabase.html) | [MySQL](https://www.mysql.com/) | SQL-style implementation on top of MySQL |
| `kv-raft`    | [`RaftKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/raft/RaftKVDatabase.html) | [Raft Consensus Algorithm](https://raft.github.io/) expanded into a key/value database | Fully linearizable ACID-compliant distributed database that tolerates failure of up to half of the nodes in the cluster. This database is in production as part of a mission-critical commercial application and has been heavily tested. Requires an `AtomicKVStore` for storing local node state. Supports key watches, mutable snapshots, and dynamically adding/removing nodes. |
| `kv-raft`    | [`FallbackKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/raft/fallback/FallbackKVDatabase.html) | `RaftKVDatabase` | Adds a "standalone mode" option to `RaftKVDatabase`, where if a node is disconnected from the majority is can continue to function using its own private copy of the database. Merge hooks are provided to allow the application to reconcile itself when the majority is available again. |
| `kv-rocksdb`    | [`RocksDBKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/rocksdb/RocksDBKVDatabase.html) | [RocksDB](http://rocksdb.org/)'s [Java API](https://github.com/facebook/rocksdb/tree/master/java/src/main/java/org/rocksdb) | Works but not heavily tested or highly maintained. Could use some love. |
| `kv-simple`    | [`SimpleKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/simple/SimpleKVDatabase.html) | In-memory `TreeMap` | Memory-only implementation. Supports concurrent transactions via a straightforward shared/exclusive range locking scheme. |
| `kv-simple`    | [`XMLKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/simple/XMLKVDatabase.html) | In-memory `TreeMap` backed by a flat XML file | A `SimpleKVDatabase` that persists the entire data to a flat file after each commit. |
| `kv-spanner`    | [`SpannerKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/spanner/SpannerKVDatabase.html) | [Google Spanner](https://cloud.google.com/spanner/) | Spanner provides an `AtomicKVStore` type of API, but with the additional feature that Google does the conflict resolution for you when applying mutations. `SpannerKVDatabase` is a straightforward MVCC-style implementation on top of this. Recommended to also use a `CachingKVDatabase` layer (or someday this? [issue #144183725](https://issuetracker.google.com/issues/144183725)). Supports mutable snapshots. |
| `kv-sql`    | [`SQLKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/sql/SQLKVDatabase.html) | SQL/JDBC | Support class for SQL databases. Defines a single table with `key` and `value` binary columns. `MySQLKVDatabase, `MSSQLKVDatabase`, `SQLiteKVDatabase, and `CockroachKVDatabase` are subclasses of `SQLKVDatabase`. Likely to be slower if queries are going over a network. |
| `kv-sqlite`    | [`SQLiteKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/sqlite/SQLiteKVDatabase.html) | [JDBC Wrapper](https://github.com/xerial/sqlite-jdbc) for [SQLite](http://sqlite.org/)  | Straightforward SQL-style implementation on top of the popular SQLite database. Good choice if you want a simple but mainstream solution. |
| `kv-xodus`    | [`XodusKVDatabase`](http://permazen.github.io/permazen/site/apidocs/index.html?io/permazen/kv/xodus/XodusKVDatabase.html) | [Xodus](https://github.com/JetBrains/xodus) | High performance key/value database from the folks at JetBrains. |

