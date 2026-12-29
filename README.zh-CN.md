[English](README.md) | 简体中文

# mongo

基于 `std.net`、`std.rand` 与 `lin-community/tls` 构建的纯 [Lin](https://github.com/linlang-dev/lin) MongoDB 8.0+ 线协议驱动，内置原生 TLS 1.3、副本集拓扑发现与主节点故障转移、完整的 BSON 编解码器（`mongo.bson`）、SCRAM-SHA-256 认证（`mongo.scram`）、有界连接池、CRUD 助手、跨集合 `BulkWrite` 以及支持 `UnknownTransactionCommitResult` 重试的快照事务。

## 环境要求

- Lin `>= 0.22.0`
- 纯 Lin 依赖：`"lin-community/tls" = ">=0.5.0"`、`"lin-community/smart-socket" = "^0.2.3"`

## 核心特性

- **原生纯 Lin TLS 1.3（`TlsOptions`）**：支持连接开启 TLS 的 MongoDB / Atlas 集群，默认开启严格 SNI 与 X.509 证书校验（基于 `lin-community/tls >=0.5.0`），支持自定义根 CA PEM 证书包，握手失败时严格关闭（绝不降级明文）。
- **副本集拓扑发现与故障转移（`Topology`、`ExecuteWithFailover`）**：
  - 通过 `ParseHelloTopology`、`Topology.FromSeeds` / `ApplyHello` / `MarkServerFailure` 解析 `hello` / 旧版 `isMaster` 响应（`hosts`、`primary`、`setName`、`isWritablePrimary`、`maxWireVersion`）。
  - 支持全部五种 `ReadPreference` 模式（`Primary`、`PrimaryPreferred`、`Secondary`、`SecondaryPreferred`、`Nearest`）及 `ServerType` 分类（`Unknown`、`Standalone`、`RsPrimary`、`RsSecondary`、`RsArbiter`、`RsOther`）。
  - 提供 `Client.DiscoverTopology()`、`IsNotPrimaryOrRecoveringError`、`IsRetryableReadError`、`IsRetryableWriteError` 与 `ExecuteWithFailover`，实现主节点自动重新发现与可重试读写路由。
- **BSON 编解码器（`mongo.bson`）**：有序 `Document`，覆盖完整 BSON 类型，强制执行边界与嵌套深度限制，新增零分配 `bson.EncodeInto` / `bson.EncodeAppend` / `bson.ScanFieldsInto`（`FieldSpan`）与直接切片解码 `bson.DecodeBytesWith`。
- **零分配 `OP_MSG` 封帧**：单遍 `EncodeOpMsgPacketInto` 将 21 字节头、BSON 体与序列直接写入可复用缓冲区（`0 B/op`、`0 allocs/op`）。
- **SCRAM-SHA-256（`mongo.scram`）**：实现 RFC 5802 客户端认证、服务端签名校验，并通过 `std.rand` 获取操作系统 CSPRNG 随机数。
- **有界连接池、OP_MSG 线协议与 `smart-socket` 适配器（`src/smart_transport.lin`）**：并发安全连接池（`PoolStats`）、`Client.IsTlsEnabled()`、`OP_MSG` 帧封装、游标遍历与自动 `killCursors` 清理、事务/操作观察器（`ObserveTransactions`、`ObserveOperations`），以及 `MongoOpMsgProtocol`（基于 `smart_socket.ReadBuffer` 的 4 字节小端 `MsgHeader` + `OP_MSG` 零拷贝分帧）、`DecodeMongoOpMsgZeroCopy`、`MongoFrameBufferPool`、`SharedBytes` 写入助手（`EncodeOpMsgCommandShared`、`EncodeOpMsgBatchShared`）与 TLS 1.3 `CustomTransport` 钩子（`WrapMongoTlsTransport`、`BuildMongoTlsServerAdapter`、`DialMongoTlsCustomTransport`）。
- **CRUD、快照事务与跨集合 `BulkWrite`**：提供 `Find`、`FindOne`、`Insert`、`Update`、`UpdateMany`、`Delete`、快照隔离多文档事务（`WithTransaction`）、瞬态错误与 `UnknownTransactionCommitResult` 提交重试，以及 MongoDB 8.0+ 有序跨集合 `Tx.BulkWrite`。
- **100% 纯 Lin（`[pure]`）**：零 FFI、零 C 驱动依赖。

## 安装

```toml
[dependencies]
"lin-community/mongo" = "0.1.4"
```

```bash
lin fetch
```

## 快速开始

```lin
import mongo
import mongo.bson

pub fun Example() -> Unit ! mongo.Error {
	let opts = mongo.Options{
		host: "127.0.0.1"
		port: 27017
		database: "app"
		// 可选：副本集与 TLS 1.3 配置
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

### 拓扑发现示例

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

## 性能基准（Benchmarks）

在 Apple M6（`aarch64-macos`，`Lin 0.22.0-rc.1`）下使用 `lin bench . --samples 5 --time 200ms` 实测，对比 `0.1.3` 基线与 `0.1.4`（无 GC pin 小端 BSON 原语与 `< 32 B` ASCII/CString 快路径、内联规范数组索引校验、24 字段内联去重、单遍 `OP_MSG` 编码以及零分配 `EncodeInto` / `EncodeOpMsgPacketInto` / `ScanFieldsInto`）：

| 基准项 | `0.1.3` 中位数 | `0.1.4` 中位数 | `0.1.4` 吞吐 | `0.1.4` 分配 | 加速比 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchBsonEncodeSmallDoc` | `1.1 us` | `877.3 ns` | `40.2 MB/s` | `258 B / 3` | `1.25×` |
| `BenchBsonDecodeSmallDoc` | `767.3 ns` | `670.6 ns` | `52.6 MB/s` | `272 B / 2` | `1.14×` |
| `BenchBsonEncodeNestedDoc` | `6.7 us` | `3.9 us` | `87.5 MB/s` | `1.4 KB / 4` | `1.72×` |
| `BenchBsonDecodeNestedDoc` | `5.9 us` | `4.1 us` | `83.1 MB/s` | `2.5 KB / 10` | `1.44×` |
| `BenchBsonScanNestedDocSpans`（零分配） | `5.9 us`* | `370.6 ns` | `921.2 MB/s` | `0 B / 0` | `15.92×` |
| `BenchBsonEncodeArray64` | `20.1 us` | `15.6 us` | `101.7 MB/s` | `5.0 KB / 5` | `1.29×` |
| `BenchBsonEncodeIntoArray64`（零分配） | `20.1 us`* | `14.4 us` | `110.3 MB/s` | `0 B / 0` | `1.40×` |
| `BenchBsonDecodeArray64` | `20.6 us` | `17.3 us` | `91.6 MB/s` | `12.2 KB / 46` | `1.19×` |
| `BenchOpMsgPacketEncode` | `7.8 us` | `4.2 us` | `89.6 MB/s` | `1.6 KB / 4` | `1.86×` |
| `BenchOpMsgPacketEncodeInto`（零分配） | `7.8 us`* | `3.5 us` | `108.4 MB/s` | `0 B / 0` | `2.23×` |
| `BenchOpMsgCheckHeader` | `14.1 ns` | `11.9 ns` | `1.64 GB/s` | `0 B / 0` | `1.18×` |
| `BenchMongoOpMsgProtocolZeroCopyDecode` | `272.9 ns` | `250.2 ns` | `647.9 MB/s` | `16 B / 1` | `1.09×` |

*\*与 `0.1.3` 同文档的分配式基线对比。*

## 开发与校验

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
```

## 许可证

[Apache-2.0](LICENSE)
