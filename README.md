# nmea

English | [简体中文](README.zh-CN.md)

Zero-GC, 100% pure-Lin bare-metal (`@NoGC` / `--bare`) NMEA 0183 streaming parser/formatter and NMEA 2000 (ISO 11783 / J1939) PGN & Fast-Packet codec built directly on `lin-community/can`. Compiles cleanly with zero warnings across `--bare`, `--bare --target aarch64-none`, `--bare --target riscv64-none`, `wasm32-wasi`, `js-none`, `native`, `x86_64-linux`, and `x86_64-windows`. Requires Lin `>=0.22.0-rc.1`.

## Features

- **NMEA 0183 (`src/nmea0183.lin`, `@file:NoGC`)**:
  - Strict `$` / `!` framing, talker classification (`GP`, `GN`, `GL`, `GA`, `BD`/`GB`, `AI`, generic 2-letter ASCII), mandatory `*HH` XOR checksum verification, printable ASCII validation, and configurable sentence length cap (`82` standard / `128` extended).
  - Byte-by-byte streaming `Nmea0183Parser` (`FeedByte`) with zero heap allocation and automatic `$`/`!` resynchronization.
  - Deterministic integer-safe fixed-point coordinate (`DDMM.MMMM` / `DDDMM.MMMM` -> signed microdegrees `1e-6` deg), speed (milli-knots / milli-km/h), course (milli-degrees), altitude/geoid (mm), DOP (milli-units), and UTC time/date parsing.
  - Typed parsers and formatters for **GGA, RMC, VTG, GSA, GSV, GLL** plus AIS **`!AIVDM` / `!AIVDO`** encapsulation header & 6-bit armored payload validation.
- **NMEA 2000 (`src/nmea2000.lin`, `@file:NoGC`, `import can`)**:
  - ISO 11783 / J1939 29-bit extended CAN ID PGN extraction and builder (`Priority`, `Reserved`, `DP`, `PF`, `PS`, `SA`, `DA`, PDU1 vs PDU2 rules) bridged directly with `can.CanFrame`.
  - Zero-allocation **Fast-Packet** multi-frame segmentation (`FastPacketSegmenter`) and 4-slot concurrent reassembly (`FastPacketReassembler`) up to **223 bytes across 32 frames**, with sequence-counter, missing-frame, overflow, and timeout guards.
  - Standard marine PGN codecs:
    - **PGN 129025**: Position, Rapid Update
    - **PGN 129026**: COG & SOG, Rapid Update
    - **PGN 129029**: GNSS Position Data (43-byte Fast-Packet)
    - **PGN 127250**: Vessel Heading
    - **PGN 130306**: Wind Data

## Usage

```toml
[dependencies]
nmea = { pkg = "lin-community/nmea", version = "^0.1.1" }
```

```lin
import nmea

fun ParseFix() -> I64 {
	let line = b"$GPGGA,123519,4807.038,N,01131.000,E,1,08,0.9,545.4,M,46.9,M,,*47\r\n"
	match nmea.ParseGga(line) {
		.Ok(gga) => gga.latMicroDeg // 48117300 (48.117300 deg N)
		.Err(_) => 0
	}
}
```

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 200ms .` on official `Lin 0.22.0-rc.1` (`aarch64-macos`):

| Benchmark | `0.1.0` | `0.1.1` | Speedup | Throughput (`0.1.1`) | Alloc / op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchNmea0183ParseGga` | `858.3 ns` | `498.2 ns` | `1.72x` | `128.3 MB/s` | `0 B / 0 allocs` |
| `BenchNmea0183ParseRmc` | `815.8 ns` | `490.2 ns` | `1.66x` | `136.2 MB/s` | `0 B / 0 allocs` |
| `BenchNmea2000FastPacketReassemble43B` | `707.6 ns` | `648.9 ns` | `1.09x` | `63.2 MB/s` | `0 B / 0 allocs` |
| `BenchNmea2000FastPacketReassemble223B` | `3.0 us` | `2.5 us` | `1.20x` | `85.3 MB/s` | `0 B / 0 allocs` |

## License

Apache-2.0. See [LICENSE](LICENSE).
