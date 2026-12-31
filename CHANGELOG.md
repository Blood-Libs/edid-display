# Changelog

All notable changes to `edid_display` (`Blood-Libs/edid-display`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy, Wire Constants, Checksums, PNP & CP437 Utilities (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `EdidError`, VESA E-EDID 1.3/1.4 & CTA-861 constants, wrapping
    mod-256 checksum helpers (`checksum_sum_u8`, `verify_block_checksum`, `compute_block_checksum`),
    15-bit PNP 3-letter manufacturer ID codec (`decode_pnp_id` / `encode_pnp_id`), and zero-alloc
    Code Page 437 -> UTF-8 `MonitorTextView` (`trimmed_ascii`, `write_cp437_utf8_into`, `to_str`).
- **VESA E-EDID 1.3 / 1.4 128-Byte Base Block (`base.blood`):**
  - `@derive(Copy)` zero-allocation `EdidBlockView` (`parse`, `parse_unchecked_checksum`),
    `EdidHeader` (PNP vendor, product code, serial, ISO week / EDID 1.4 model year, version/revision),
    `DisplayParams` (digital color bit depth & interface DVI/HDMI-a/HDMI-b/MDDI/DisplayPort,
    analog signal levels & sync flags, gamma, EDID 1.4 landscape/portrait aspect ratio, DPMS &
    color encoding flags), 10-bit CIE 1931 `Chromaticity`, 24-bit `EstablishedTimings`,
    EDID-version-aware `StandardTiming` (`1:1` in EDID < 1.3 vs `16:10` in EDID >= 1.3),
    `DetailedTimingDescriptor` (12/10/6-bit bitfields, back porches, stereo modes, sync schemes,
    and `refresh_rate_mhz()`), full `MonitorDescriptor` taxonomy (`ProductName 0xFC`,
    `SerialNumber 0xFF`, `UnspecifiedText 0xFE`, `RangeLimits 0xFD` with EDID 1.4 +255 offsets,
    `WhitePoint 0xFB`, `StandardTimings 0xFA`, `ColorManagement 0xF9`, `CvtTimings 0xF8`,
    `EstablishedTimingsIII 0xF7`, `Dummy 0x10`, `ManufacturerDefined 0x00..0x0F`, `Unknown`),
    and zero-alloc `StandardTimingIter` / `DescriptorIter`.
- **CTA-861 Extension Blocks & Multi-Block Documents (`cta.blood`):**
  - `@derive(Copy)` zero-allocation `CtaExtensionView` (`tag == 0x02`, revision, `dtd_offset`,
    underscan/basic audio/YCbCr 4:4:4 & 4:2:2/native DTD count, mod-256 checksum),
    `CtaDataBlockIter` (Audio SADs, Video SVDs with native & extended VIC rules, Vendor-Specific
    HDMI 1.4 `00-0C-03` & HDMI Forum `C4-5D-D8`, Speaker Allocation, VESA DTC, Extended HDR
    Static Metadata / Colorimetry / Video Capability / YCbCr 4:2:0), trailing `CtaDtdIter`,
    multi-block `EdidDocumentView`, and single-pass `scan_edid_summary`.
- **Canonical Binary Writers (`writer.blood`):**
  - Zero-allocation `SliceEdidWriter` (`write_base_block`, `write_cta_block`, `encode_dtd_into`,
    `encode_chromaticity_into`) targeting caller-owned `mut [u8]`, plus multi-block `EdidWriter`
    backed by `std.bytes.Bytes` with automatic `extension_count` and mod-256 checksum patching.
- **Verification Suite (`base_tests.blood`, `cta_writer_tests.blood`, `budget_property_tests.blood`):**
  - 52 BIR VM tests covering all 4 real hardware dumps from `emersion/rust-edid/testdata/`,
    EDID 1.3 vs 1.4, PNP codec, chromaticity, 4K/1440p/1080p/UWQHD DTDs, all Monitor Descriptors,
    CTA-861 HDMI/HDR/Audio/Video, multi-block documents, bit-exact writer round-trips,
    `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, and zero-trap fuzzing.
