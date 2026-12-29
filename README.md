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
- **BSON Codec (`mongo.bson`)**: Ordered `Document`, full BSON type coverage, strict bounds/depth limits, zero-allocation `bson.EncodeInto` / `bson.EncodeAppend` / `bson.ScanFieldsInto` (`FieldSpan`), `bson.DecodeBytesWith`, and corpus-verified encoding & decoding.
- **Zero-Allocation `OP_MSG` Framing**: Single-pass `EncodeOpMsgPacketInto` writes the 21-byte header + BSON document + sequences directly into a reusable buffer (`0 B/op`, `0 allocs/op`).
- **SCRAM-SHA-256 (`mongo.scram`)**: RFC 5802 client authentication with server signature verification and OS CSPRNG nonces via `std.rand`.
- **Connection Pool, OP_MSG Wire Protocol & `smart-socket` Adapter (`src/smart_transport.lin`)**: Concurrency-safe bounded pool (`PoolStats`), `Client.IsTlsEnabled()`, `OP_MSG` framing, cursor iteration with automatic `killCursors` cleanup, transaction observers (`ObserveTransactions`, `ObserveOperations`), plus `MongoOpMsgProtocol` (zero-copy 4-byte LE `MsgHeader` + `OP_MSG` framing on `smart_socket.ReadBuffer`), `DecodeMongoOpMsgZeroCopy`, `MongoFrameBufferPool`, `SharedBytes` writers (`EncodeOpMsgCommandShared`, `EncodeOpMsgBatchShared`), and TLS 1.3 `CustomTransport` hooks (`WrapMongoTlsTransport`, `BuildMongoTlsServerAdapter`, `DialMongoTlsCustomTransport`).
- **CRUD, Transactions & BulkWrite**: `Find`, `FindOne`, `Insert`, `Update`, `UpdateMany`, `Delete`, snapshot-isolated multi-document transactions (`WithTransaction`), transient error retries, commit retry on `UnknownTransactionCommitResult`, and MongoDB 8.0+ ordered cross-collection `Tx.BulkWrite`.
- **100% Pure Lin (`[pure]`)**: Zero FFI, zero C drivers.

## Installation

```toml
[dependencies]
"lin-community/mongo" = "0.1.4"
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

## Benchmarks

Measured with `lin bench . --samples 5 --time 200ms` on Apple M6 (`aarch64-macos`, `Lin 0.22.0-rc.1`), comparing `0.1.3` baseline against `0.1.4` (zero-pin LE BSON primitives & `< 32 B` ASCII/CString fast paths, inline canonical array index decode, raised 24-field inline duplicate-key scan, single-pass `OP_MSG` encoding, and zero-alloc `EncodeInto` / `EncodeOpMsgPacketInto` / `ScanFieldsInto`):

| Benchmark | `0.1.3` Median | `0.1.4` Median | Throughput (`0.1.4`) | Allocs (`0.1.4`) | Speedup |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchBsonEncodeSmallDoc` | `1.1 us` | `877.3 ns` | `40.2 MB/s` | `258 B / 3` | `1.25×` |
| `BenchBsonDecodeSmallDoc` | `767.3 ns` | `670.6 ns` | `52.6 MB/s` | `272 B / 2` | `1.14×` |
| `BenchBsonEncodeNestedDoc` | `6.7 us` | `3.9 us` | `87.5 MB/s` | `1.4 KB / 4` | `1.72×` |
| `BenchBsonDecodeNestedDoc` | `5.9 us` | `4.1 us` | `83.1 MB/s` | `2.5 KB / 10` | `1.44×` |
| `BenchBsonScanNestedDocSpans` (zero-alloc) | `5.9 us`* | `370.6 ns` | `921.2 MB/s` | `0 B / 0` | `15.92×` |
| `BenchBsonEncodeArray64` | `20.1 us` | `15.6 us` | `101.7 MB/s` | `5.0 KB / 5` | `1.29×` |
| `BenchBsonEncodeIntoArray64` (zero-alloc) | `20.1 us`* | `14.4 us` | `110.3 MB/s` | `0 B / 0` | `1.40×` |
| `BenchBsonDecodeArray64` | `20.6 us` | `17.3 us` | `91.6 MB/s` | `12.2 KB / 46` | `1.19×` |
| `BenchOpMsgPacketEncode` | `7.8 us` | `4.2 us` | `89.6 MB/s` | `1.6 KB / 4` | `1.86×` |
| `BenchOpMsgPacketEncodeInto` (zero-alloc) | `7.8 us`* | `3.5 us` | `108.4 MB/s` | `0 B / 0` | `2.23×` |
| `BenchOpMsgCheckHeader` | `14.1 ns` | `11.9 ns` | `1.64 GB/s` | `0 B / 0` | `1.18×` |
| `BenchMongoOpMsgProtocolZeroCopyDecode` | `272.9 ns` | `250.2 ns` | `647.9 MB/s` | `16 B / 1` | `1.09×` |

*\*Compared against the `0.1.3` allocating baseline over the identical document.*

## Development & Verification

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
```

## License

[Apache-2.0](LICENSE)
