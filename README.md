English | [简体中文](README.zh-CN.md)

# mongo

Pure-Lin MongoDB 8.0+ wire protocol driver built on `std.net`, `std.rand`, and `lin-community/tls`, featuring native TLS 1.3, replica set topology discovery with primary failover, a full BSON codec (`mongo.bson`), SCRAM-SHA-256 authentication (`mongo.scram`), bounded connection pooling, CRUD helpers, cross-collection `BulkWrite`, and snapshot transactions with `UnknownTransactionCommitResult` handling.

## Requirements

- Lin `>= 0.22.0`
- Pure-Lin dependencies: `"lin-community/tls" = ">=0.5.0"`, `"lin-community/smart-socket" = "^0.2.3"`

## Features

- **Native Pure-Lin TLS 1.3 (`TlsOptions`)**: Connects to TLS-enabled MongoDB / Atlas clusters with strict SNI & X.509 verification (`lin-community/tls >=0.5.0`), optional custom root CA PEM bundles, and fail-closed handshakes (never downgrades to plaintext).
- **Replica Set Topology Discovery & Failover (`Topology`, `ExecuteWithFailover`)**:
  - Parses `hello` / legacy `isMaster` responses (`hosts`, `primary`, `setName`, `isWritablePrimary`, `maxWireVersion`) via `ParseHelloTopology` and `Topology.FromSeeds` / `ApplyHello` / `MarkServerFailure`.
  - Supports all five `ReadPreference` modes (`Primary`, `PrimaryPreferred`, `Secondary`, `SecondaryPreferred`, `Nearest`) and `ServerType` classification (`Unknown`, `Standalone`, `RsPrimary`, `RsSecondary`, `RsArbiter`, `RsOther`).
  - Exposes `Client.DiscoverTopology()`, `IsNotPrimaryOrRecoveringError`, `IsRetryableReadError`, `IsRetryableWriteError`, and `ExecuteWithFailover` for automatic primary rediscovery and retryable read/write routing.
- **BSON Codec (`mongo.bson`)**: Ordered `Document`, full BSON type coverage, strict bounds/depth limits, and corpus-verified encoding & decoding.
- **SCRAM-SHA-256 (`mongo.scram`)**: RFC 5802 client authentication with server signature verification and OS CSPRNG nonces via `std.rand`.
- **Connection Pool, OP_MSG Wire Protocol & `smart-socket` Adapter (`src/smart_transport.lin`)**: Concurrency-safe bounded pool (`PoolStats`), `Client.IsTlsEnabled()`, `OP_MSG` framing, cursor iteration with automatic `killCursors` cleanup, transaction observers (`ObserveTransactions`, `ObserveOperations`), plus `MongoOpMsgProtocol` (zero-copy 4-byte LE `MsgHeader` + `OP_MSG` framing on `smart_socket.ReadBuffer`), `DecodeMongoOpMsgZeroCopy`, `MongoFrameBufferPool`, `SharedBytes` writers (`EncodeOpMsgCommandShared`, `EncodeOpMsgBatchShared`), and TLS 1.3 `CustomTransport` hooks (`WrapMongoTlsTransport`, `BuildMongoTlsServerAdapter`, `DialMongoTlsCustomTransport`).
- **CRUD, Transactions & BulkWrite**: `Find`, `FindOne`, `Insert`, `Update`, `UpdateMany`, `Delete`, snapshot-isolated multi-document transactions (`WithTransaction`), transient error retries, commit retry on `UnknownTransactionCommitResult`, and MongoDB 8.0+ ordered cross-collection `Tx.BulkWrite`.
- **100% Pure Lin (`[pure]`)**: Zero FFI, zero C drivers.

## Installation

```toml
[dependencies]
"lin-community/mongo" = "0.1.2"
```

```bash
lin fetch
```

## Quick Start

```lin
import mongo
import mongo.bson

pub fun Example() -> Unit ! mongo.Error {
	let opts = mongo.Options{
		host: "127.0.0.1"
		port: 27017
		database: "app"
		// Optional replica set & TLS 1.3:
		// seeds: ["node1.example.com:27017", "node2.example.com:27017"]
		// replicaSet: "rs0"
		// readPreference: .SecondaryPreferred
		// tls: mongo.TlsOptions.Enabled()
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

### Topology Discovery

```lin
import mongo

pub fun InspectCluster(client: mongo.Client) -> Unit ! mongo.Error {
	let topo = try client.DiscoverTopology()
	if let .Some(primary) = topo.Primary() {
		Println("primary=" + primary.Addr() + " set=" + topo.SetName())
	}
	.Ok(.())
}
```

## Development & Verification

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
```

## License

[Apache-2.0](LICENSE)
