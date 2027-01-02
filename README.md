# nmea

English | [简体中文](README.zh-CN.md)

Zero-GC, 100% pure-Lin bare-metal (`@NoGC` / `--bare`) NMEA 0183 streaming parser/formatter and NMEA 2000 (ISO 11783 / J1939) PGN & Fast-Packet codec built directly on `lin-community/can`. Compiles cleanly with zero warnings across `--bare`, `--bare --target aarch64-none`, `--bare --target riscv64-none`, `wasm32-wasi`, `js-none`, `native`, `x86_64-linux`, and `x86_64-windows`. Requires Lin `>=0.22.0`.

## Features

- **NMEA 0183 (`src/nmea0183_*.lin`, `@file:NoGC`)**:
  - Modularized across `nmea0183_types`, `nmea0183_framing`, `nmea0183_fields`, `nmea0183_nav`, `nmea0183_sat_ais`, and `nmea0183_format`.
  - Strict `$` / `!` framing, talker classification (`GP`, `GN`, `GL`, `GA`, `BD`/`GB`, `AI`, generic 2-letter ASCII), mandatory `*HH` XOR checksum verification, printable ASCII validation, and configurable sentence length cap (`82` standard / `128` extended).
  - Byte-by-byte streaming `Nmea0183Parser` (`FeedByte`) with zero heap allocation and automatic `$`/`!` resynchronization.
  - Deterministic integer-safe fixed-point coordinate (`DDMM.MMMM` / `DDDMM.MMMM` -> signed microdegrees `1e-6` deg), speed (milli-knots / milli-km/h), course (milli-degrees), altitude/geoid (mm), DOP (milli-units), and UTC time/date parsing.
  - Typed parsers and formatters for **GGA, RMC, VTG, GSA, GSV, GLL** plus AIS **`!AIVDM` / `!AIVDO`** encapsulation header & 6-bit armored payload validation.
- **NMEA 2000 (`src/nmea2000_transport.lin` & `src/nmea2000_pgn.lin`, `@file:NoGC`, `import can`)**:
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
nmea = { pkg = "lin-community/nmea", version = "^0.1.3" }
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

Measured with `lin bench --opt speed --samples 3 --time 100ms .` on official `Lin 0.22.0` (`aarch64-macos`, `nmea 0.1.3`):

| Benchmark | `0.1.3` Median | Throughput (`0.1.3`) | Alloc / op |
| --- | ---: | ---: | ---: |
| `BenchNmea0183ParseGga` | `522.1 ns` | `122.4 MB/s` | `0 B / 0 allocs` |
| `BenchNmea0183ParseRmc` | `541.6 ns` | `123.3 MB/s` | `0 B / 0 allocs` |
| `BenchNmea2000FastPacketReassemble43B` | `673.3 ns` | `60.9 MB/s` | `0 B / 0 allocs` |
| `BenchNmea2000FastPacketReassemble223B` | `2.5 us` | `83.6 MB/s` | `0 B / 0 allocs` |

## License

Apache-2.0. See [LICENSE](LICENSE).
