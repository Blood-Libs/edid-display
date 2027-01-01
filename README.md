# `edid_display` — Pure Blood Zero-Alloc VESA E-EDID 1.3/1.4 & CTA-861 Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/edid-display/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/edid-display/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/edid-display@v0.1.0 --name edid_display`
> **Docs & Benchmarks:** [blood-libs.github.io/edid-display/](https://blood-libs.github.io/edid-display/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.083 ms | 0.204 ms | **Blood 2.44× faster** |
| WASM32 `Oz` gz | 3.6 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 146.5 KiB / 1896 KiB | 310.1 KiB / 2276 KiB | -53% ELF |
| LLVM Tests | 52/52 passed (1.06s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary parser and canonical writer for **VESA E-EDID 1.3 / 1.4
(128-byte Base Blocks)** and **CTA-861 Extension Blocks** in pure **Blood `v0.0.26`**,
exceeding `emersion/rust-edid` (`0.3.0`, MIT) with full chromaticity, established/standard
timings, all Monitor Descriptors, CTA-861 HDMI/HDR/Audio/Video parsing, mod-256 checksum
validation, and zero-alloc slice writers — with **0 heap allocations** on every read and
slice-write path.

## Supported Specification Features

- **VESA E-EDID 1.3 / 1.4 Base Block (`base.blood`, `@derive(Copy)` zero-alloc):**
  - `EdidBlockView.parse`: verifies length >= 128, fixed 8-byte header `00 FF FF FF FF FF FF 00`,
    and mod-256 checksum (`sum(block[0..128]) & 0xFF == 0`), plus diagnostic `parse_unchecked_checksum`.
  - `EdidHeader`: 15-bit Big-Endian PNP 3-letter compressed ASCII (`DEL`, `SAM`, `LGD`, `APP`,
    `AUS`, `LEN`, `ACR`, `SHP`, ...), `product_code`, `serial_number`, ISO week / EDID 1.4
    `is_model_year`, `manufacture_year` (`1990 + byte`), `edid_version`, `edid_revision`.
  - `DisplayParams`: Digital (6..16-bit color depth, DVI/HDMI-a/HDMI-b/MDDI/DisplayPort, DFP 1.x)
    vs Analog (4 voltage levels, blank-to-black setup, separate/composite/SOG/serrated sync flags),
    dimensions, gamma `(raw + 100) / 100.0`, EDID 1.4 landscape/portrait aspect ratio, DPMS &
    color encoding flags.
  - `Chromaticity`: 10-bit CIE 1931 `red/green/blue/white` `(x, y)` raw integers `0..=1023` + `f64`.
  - `EstablishedTimings`: all 17 standard VESA modes (`640x480@60`..`1280x1024@75`, `1152x870@75`)
    + manufacturer-reserved flags + `standard_count()`.
  - `StandardTiming` & `StandardTimingIter`: 8 slots × 2 bytes with EDID `< 1.3` (`1:1`) vs
    `>= 1.3` (`16:10`, `4:3`, `5:4`, `16:9`) aspect ratio rules and unused `(0x01, 0x01)` filtering.
  - `DetailedTimingDescriptor`: full 12/10/6-bit bitfield decoding (pixel clock, active/blank,
    front porch, sync width, back porch, mm size, borders, interlaced, all 7 stereo modes, all
    4 sync schemes) + `refresh_rate_mhz()`.
  - Full `MonitorDescriptor` taxonomy: `ProductName (0xFC)`, `SerialNumber (0xFF)`,
    `UnspecifiedText (0xFE)` with zero-alloc Code Page 437 -> UTF-8 `MonitorTextView`,
    `RangeLimits (0xFD)` (including EDID 1.4 +255 rate offsets), `WhitePoint (0xFB)`,
    `StandardTimings (0xFA)`, `ColorManagement (0xF9)`, `CvtTimings (0xF8)`,
    `EstablishedTimingsIII (0xF7)`, `Dummy (0x10)`, `ManufacturerDefined (0x00..=0x0F)`, `Unknown`.
- **CTA-861 Extension Blocks & Multi-Block Documents (`cta.blood`, `@derive(Copy)` zero-alloc):**
  - `CtaExtensionView` (`tag == 0x02`, revision, `dtd_offset`, underscan/basic audio/YCbCr 4:4:4
    & 4:2:2/native DTD count, mod-256 checksum).
  - `CtaDataBlockIter`: Audio SADs (tag 1), Video SVDs with native & extended VIC rules (tag 2),
    Vendor-Specific HDMI 1.4 (`00-0C-03`) & HDMI Forum (`C4-5D-D8`, SCDC/VRR/TMDS) (tag 3),
    Speaker Allocation (tag 4), VESA DTC (tag 5), Extended blocks (tag 7: Video Capability,
    Colorimetry BT.2020/DCI-P3, HDR Static Metadata SDR/HDR10 PQ/HLG, YCbCr 4:2:0) + trailing
    `CtaDtdIter`.
  - `EdidDocumentView`: base block + all declared 128-byte extension blocks (256B..512B+) and
    single-pass zero-alloc `scan_edid_summary`.
- **Canonical Binary Writers (`writer.blood`):**
  - `SliceEdidWriter` (100% zero-alloc into `mut [u8]`) and `EdidWriter` (`std.bytes.Bytes`
    multi-block builder) with PNP 15-bit encoding, chromaticity/DTD bitfield packing, and
    automatic mod-256 checksum computation.

## Parity Coverage vs Upstream (`emersion/rust-edid` `0.3.0`)

| Capability | `edid 0.3.0` (Rust) | `edid_display 0.1.0` (Blood) |
|---|---|---|
| Base Block Header & PNP 3-char Vendor ID | Yes (`nom 3.2`) | **Zero-alloc read & write** |
| Mod-256 Checksum Validation | Skipped (`take!(1)`) | **Validated per block + auto-computed on write** |
| DisplayParams (Digital depth/interface, Analog sync, Gamma, DPMS) | Raw 5 bytes only | **Full typed EDID 1.3 & 1.4 decoding** |
| 10-bit CIE 1931 Chromaticity | Skipped (`()`) | **Full 10-bit raw + `f64` read & write** |
| Established Timings (24-bit) & Standard Timings (8 slots) | Skipped (`()`) | **Full decoding with EDID 1.2 vs 1.3/1.4 rules** |
| Detailed Timing Descriptor (18B) + `refresh_rate_mhz()` | Yes (V-porch/sync hi-bit `<< 8` bug) | **Exact VESA 6-bit (`<< 4`) + stereo/sync/refresh** |
| Monitor Descriptors (`0xFC`, `0xFF`, `0xFE` CP437, `0xFD`, `0xFB`..`0xF7`, `0x10`) | Text strings only (`RangeLimits`/`WhitePoint` unit variants) | **Full typed payloads + zero-alloc CP437 UTF-8** |
| CTA-861 Extension Blocks (Audio/Video/HDMI/HDR/Colorimetry/DTDs) | Not implemented | **Full zero-alloc `CtaExtensionView` & `EdidDocumentView`** |
| Canonical Binary Writer (Base + CTA-861) | Not implemented | **`SliceEdidWriter` (0 alloc) + `EdidWriter`** |
| Purity & Freestanding `wasm32-unknown-unknown` | Blocked by `nom 3.2 -> memchr 1.0 -> libc::memchr` | **`caps: []`, `0 unsafe`, `0` deps, `0` host imports** |

## Installation

Add `edid_display` to your `package.blood`:

```blood
Package {
    name: "my_display_app"
    src: "."
    deps: [
        Dep { name: "edid_display", git: "https://github.com/Blood-Libs/edid-display", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc EDID Document & CTA-861 Inspection (`0` Heap Allocations)

```blood
let doc: edid_display.EdidDocumentView = edid_display.EdidDocumentView.parse(edid_bytes)?
let hdr: edid_display.EdidHeader = doc.base.header()
let sum: edid_display.EdidSummary = edid_display.scan_edid_summary(edid_bytes)?

if doc.base.preferred_timing() is .Some(dtd) {
    let hz_mhz: u32 = dtd.refresh_rate_mhz() // e.g. 60000 = 60.000 Hz
}

if doc.cta_extension(0u64) is .Some(cta) {
    let it: edid_display.CtaDataBlockIter = cta.data_blocks()
    loop {
        let .Some(blk) = it.next() else { break }
        match blk {
            .VendorSpecific(vs) => if vs.is_hdmi_forum() {
                let tmds: u16 = vs.hdmi_forum_max_tmds_mhz() ?? 0u16
            }
            .Extended(.HdrStaticMetadata(hm)) => {
                let hdr10: bool = hm.supports_hdr10_pq()
            }
            _ => {}
        }
    }
}
```

### Canonical Base Block + CTA-861 Writer

```blood
let w: edid_display.EdidWriter = edid_display.EdidWriter.new()
w.write_base(edid_display.BaseBlockSpec {
    manufacturer: [0x44u8, 0x45u8, 0x4Cu8], // "DEL"
    product_code: 0xD04Bu16,
    manufacture_year: 2026u16,
})?
w.add_cta_extension(edid_display.CtaBlockSpec {
    hdmi_14: .Some((0x1000u16, 300u16)),
    hdmi_forum: .Some((1u8, 600u16, true, true)),
})?
let bytes: Vec<u8> = w.into_vec()
```

## Verification & Gates

```bash
blood check
blood lint
blood test --engine vm
```

- `blood check`: `ok: check`
- `blood lint`: `ok: 0 lint findings`
- `blood test --engine vm`: `52/52` passing (`failed=0, refused=0`), including all 4 real
  hardware vectors from `emersion/rust-edid/testdata/`, `@budget(max_heap_allocs: 0)` proofs
  across `EdidBlockView`, `CtaExtensionView`, `EdidDocumentView`, `scan_edid_summary`, and
  `SliceEdidWriter`, plus `std.Tape` property tests and zero-trap fuzzing.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `edid` 0.3.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`4567350179369865786`), ABBA interleaving, and `5×` liveness gates. Full harness and all 260 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 259-edid-display Benchmark Workload (VESA E-EDID 1.3 / 1.4 Base Blocks)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.083 ms/call | 0.204 ms/call | **Blood 2.44× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1896 KiB | 2276 KiB | -17% |
| **Native ELF binary** (stripped release) | 146.5 KiB | 310.1 KiB | -53% |
| **Release build time** (cold) | 2.1s | 3.9s | 1.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.094 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 7.3 KiB / **3.3 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 6.6 KiB / **3.6 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=52 executed=52 passed=52 failed=0 skipped=0 refused=0` (1.06s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.44× faster natively** (`0.083 ms` vs `0.204 ms`) and Blood runs **100% freestanding in WASM32** (`0.094 ms`, `3.6 KiB` `Oz` gz, `0` host imports), whereas `edid` 0.3.0 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -53% native ELF, and -17% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Inspired by [`emersion/rust-edid`](https://github.com/emersion/rust-edid) (`edid 0.3.0`, MIT)
and the VESA E-EDID 1.3/1.4 & CTA-861 specifications. Independent pure Blood implementation
licensed under the MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
