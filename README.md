# mongo

Pure-Lin MongoDB 8.0+ driver built on `std.net` and `std.rand`, featuring a full BSON codec (`mongo.bson`), SCRAM-SHA-256 authentication (`mongo.scram`), bounded connection pooling, CRUD helpers, cross-collection `BulkWrite`, and snapshot transactions with `UnknownTransactionCommitResult` handling.

基于 `std.net` 与 `std.rand` 的纯 [Lin](https://github.com/linlang-dev/lin) MongoDB 8.0+ 驱动，提供完整的 BSON 编解码器（`mongo.bson`）、SCRAM-SHA-256 认证（`mongo.scram`）、有界连接池、常用 CRUD、跨集合 `BulkWrite` 以及支持 `UnknownTransactionCommitResult` 重试的快照事务。

---

## Features / 特性

- **Native Pure-Lin TLS 1.3 (`TlsOptions`)**: Connects to TLS-enabled MongoDB / Atlas clusters with strict SNI & X.509 verification (`lin-community/tls`), optional custom root CA PEM bundles, and fail-closed handshakes (never downgrades to plaintext).
- **Replica Set Topology Discovery & Failover (`Topology`, `ExecuteWithFailover`)**: Parses `hello` / legacy `isMaster` responses (`hosts`, `primary`, `setName`, `isWritablePrimary`, `maxWireVersion`), supports all five `ReadPreference` modes (`Primary`, `PrimaryPreferred`, `Secondary`, `SecondaryPreferred`, `Nearest`), and automatically discovers newly elected primaries on failover errors with retryable read/write routing.
- **BSON Codec (`mongo.bson`)**: Ordered `Document`, full BSON type coverage, strict bounds/depth limits, and corpus-verified encoding & decoding.
- **SCRAM-SHA-256 (`mongo.scram`)**: RFC 5802 client authentication with server signature verification and OS CSPRNG nonces via `std.rand`.
- **Connection Pool & OP_MSG Wire Protocol (`mongo`)**: Concurrency-safe bounded pool, `OP_MSG` framing, cursor iteration with automatic `killCursors` cleanup, and transaction observers.
- **Transactions & BulkWrite**: Snapshot-isolated multi-document transactions (`WithTransaction`), transient error retries, commit retry on `UnknownTransactionCommitResult`, and MongoDB 8.0+ ordered cross-collection `Tx.BulkWrite`.
- **Pure Lin / 纯 Lin 实现**: Depends only on pure-Lin `lin-community/tls` (`>=0.5.0`) and standard library.

---

## Installation / 安装

```toml
[dependencies]
"lin-community/mongo" = "^0.1.0"
```

---

## Quick Start / 快速开始

```lin
import mongo
import mongo.bson

pub fun Example() -> Unit ! mongo.Error {
	let opts = mongo.Options{
		host: "127.0.0.1"
		port: 27017
		database: "app"
	}
	let client = try mongo.Open(opts)
	defer { client.Close() }

	try client.Ping()
	try client.Insert("users", bson.D().Str("_id", "u1").Long("gold", 100))

	try mongo.WithTransaction[Unit](client, (tx) => {
		_ = try tx.Update("users", bson.D().Str("_id", "u1"), bson.D().Doc("$inc", bson.D().Long("gold", 50)), false)
		.Ok(.())
	})
	.Ok(.())
}
```

---

## Development / 开发与测试

```bash
lin fmt --check
lin check --deny-warnings
lin test
```

## License / 许可证

[Apache-2.0](LICENSE)
