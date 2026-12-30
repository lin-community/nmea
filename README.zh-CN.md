# nmea

[English](README.md) | 简体中文

零 GC、100% 纯 Lin 裸机（`@NoGC` / `--bare`）NMEA 0183 流式解析/格式化器与基于 `lin-community/can` 的 NMEA 2000（ISO 11783 / J1939）PGN 及 Fast-Packet 多帧编解码库。全面零警告通过 `--bare`、`--bare --target aarch64-none`、`--bare --target riscv64-none`、`wasm32-wasi`、`js-none`、`native`、`x86_64-linux` 与 `x86_64-windows` 检查。需要 Lin `>=0.22.0-rc.1`。

## 核心特性

- **NMEA 0183（`src/nmea0183.lin`，`@file:NoGC`）**：
  - 严格 `$` / `!` 帧头校验、Talker 识别（`GP` / `GN` / `GL` / `GA` / `BD` / `AI` 及通用两位 ASCII）、强制 `*HH` XOR 校验和验证、可打印 ASCII 校验及可配置长度上限（标准 `82` 字节 / 扩展 `128` 字节）。
  - 零堆分配逐字节流式解析器 `Nmea0183Parser`（`FeedByte`），支持噪声前缀忽略与 `$`/`!` 自动重同步。
  - 纯整数定点运算（无浮点漂移）：经纬度 `DDMM.MMMM` / `DDDMM.MMMM` 转有符号微度（`1e-6` 度）、航速（毫节 / 毫 km/h）、航向（毫度）、高程与大地水准面差距（毫米）、DOP（千分位）及 UTC 时间/日期解析。
  - 支持 **GGA、RMC、VTG、GSA、GSV、GLL** 完整类型化解析与零分配格式化输出，以及 AIS **`!AIVDM` / `!AIVDO`** 封装帧头与 6-bit 铠装载荷合法性校验。
- **NMEA 2000（`src/nmea2000.lin`，`@file:NoGC`，直接复用 `can`）**：
  - ISO 11783 / J1939 29 位扩展 CAN ID 解析与构造（Priority、Reserved、DP、PF、PS、SA、DA 及 PDU1/PDU2 规则），直接桥接 `can.CanFrame`。
  - 零分配 **Fast-Packet** 多帧分片器（`FastPacketSegmenter`）与 4 槽位并发重组器（`FastPacketReassembler`），支持最大 **223 字节 / 32 帧**，内置序列号校验、丢帧/乱序检测、长度越界与超时淘汰保护。
  - 标准航海 PGN 编解码：
    - **PGN 129025**：Position, Rapid Update（快速位置更新）
    - **PGN 129026**：COG & SOG, Rapid Update（对地航向与航速）
    - **PGN 129029**：GNSS Position Data（43 字节 Fast-Packet 完整 GNSS 定位）
    - **PGN 127250**：Vessel Heading（船艏向）
    - **PGN 130306**：Wind Data（风速风向）

## 使用示例

```toml
[dependencies]
nmea = { pkg = "lin-community/nmea", version = "^0.1.1" }
```

```lin
import nmea

fun ParseFix() -> I64 {
	let line = b"$GPGGA,123519,4807.038,N,01131.000,E,1,08,0.9,545.4,M,46.9,M,,*47\r\n"
	match nmea.ParseGga(line) {
		.Ok(gga) => gga.latMicroDeg // 48117300（北纬 48.117300 度）
		.Err(_) => 0
	}
}
```

## 基准测试

实测环境：官方 `Lin 0.22.0-rc.1`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 200ms .`）：

| 基准项 | `0.1.0` | `0.1.1` | 加速比 | 吞吐量（`0.1.1`） | 每次分配 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchNmea0183ParseGga` | `858.3 ns` | `498.2 ns` | `1.72x` | `128.3 MB/s` | `0 B / 0 allocs` |
| `BenchNmea0183ParseRmc` | `815.8 ns` | `490.2 ns` | `1.66x` | `136.2 MB/s` | `0 B / 0 allocs` |
| `BenchNmea2000FastPacketReassemble43B` | `707.6 ns` | `648.9 ns` | `1.09x` | `63.2 MB/s` | `0 B / 0 allocs` |
| `BenchNmea2000FastPacketReassemble223B` | `3.0 us` | `2.5 us` | `1.20x` | `85.3 MB/s` | `0 B / 0 allocs` |

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
