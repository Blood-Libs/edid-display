# NOTICE

`edid_display` (`Blood-Libs/edid-display`) is an independent, clean-room pure Blood
implementation of the **VESA Enhanced Extended Display Identification Data (E-EDID)
Standard (Release A, Revisions 1.3 & 1.4)** and **CTA-861 Extension Blocks**, featuring
zero-allocation `@derive(Copy)` parsers and iterators for 128-byte Base Blocks, CTA-861
Extension Blocks, multi-block documents, single-pass display capability summaries, and
canonical zero-alloc / `std.bytes.Bytes` binary writers.

## Upstream Reference Studied

- **Project:** `emersion/rust-edid` (crate `edid` `0.3.0`)
  - **Repository:** <https://github.com/emersion/rust-edid>
  - **Published Release Tag (`v0.3.0`):** `4bb1fafb5a814d0f326b6eb6913e78f8f7835945`
  - **Published Crate Archive SHA-256 (`edid-0.3.0.crate`, no `.cargo_vcs_info.json`):**
    `24ce75530893d834dcfe3bb67ce0e7dec489484e7cb4423ca31618af4bab24fe`
  - **Repository `master` HEAD Studied:** `d044e9a14d07b51bb0d7d9f52070a07df697f208`
  - **Original Author & Copyright:** Copyright (c) 2017 emersion (Simon Ser)
  - **Original License:** `MIT`
  - **Hardware Test Vectors Referenced:** Real EDID dumps from `testdata/` (`card0-VGA-1`,
    `card0-eDP-1`, `card0-LVDS-1`, and 256-byte CTA-861 `card0-DP-3`).

## Specifications Implemented

- **VESA E-EDID Standard (Versions 1.3 & 1.4):**
  - 128-byte Base Block framing (`00 FF FF FF FF FF FF 00` header, mod-256 checksum).
  - 15-bit Big-Endian PNP 3-letter compressed ASCII manufacturer IDs.
  - Digital (color bit depth, DVI/HDMI-a/HDMI-b/MDDI/DisplayPort, DFP 1.x) and Analog
    (signal voltage levels, blank-to-black setup, sync flags) display parameters, gamma,
    EDID 1.4 aspect ratios, DPMS & color encoding features.
  - 10-bit CIE 1931 chromaticity coordinates (red, green, blue, white point).
  - 24-bit Established Timings I & II + manufacturer-reserved timings.
  - 8-slot Standard Timings with EDID `< 1.3` (`1:1`) vs `>= 1.3` (`16:10`) aspect ratio rules.
  - 18-byte Detailed Timing Descriptors (pixel clock, 12-bit active/blank/size, 10-bit H
    porch/sync, 6-bit V porch/sync, borders, interlaced, stereo modes, sync schemes,
    millihertz refresh-rate calculation).
  - Full Monitor Descriptor taxonomy: `ProductName (0xFC)`, `SerialNumber (0xFF)`,
    `UnspecifiedText (0xFE)` (Code Page 437 -> UTF-8), `RangeLimits (0xFD)` (including
    EDID 1.4 +255 rate offsets), `WhitePoint (0xFB)`, `StandardTimings (0xFA)`,
    `ColorManagement (0xF9)`, `CvtTimings (0xF8)`, `EstablishedTimingsIII (0xF7)`,
    `Dummy (0x10)`, and `ManufacturerDefined (0x00..=0x0F)`.
- **CTA-861 (CEA-861-D / F / G) Extension Blocks (`tag == 0x02`):**
  - Revision, `dtd_offset`, underscan/basic audio/YCbCr 4:4:4 & 4:2:2/native DTD flags,
    mod-256 checksum validation.
  - Data Block Collection: Audio (Short Audio Descriptors), Video (Short Video Descriptors
    with native & extended VIC rules), Vendor-Specific (HDMI 1.4 `00-0C-03`, HDMI Forum
    `C4-5D-D8`), Speaker Allocation, VESA DTC, and Extended blocks (Video Capability,
    Colorimetry BT.2020/DCI-P3, HDR Static Metadata SDR/HDR10 PQ/HLG, YCbCr 4:2:0).
  - Trailing 18-byte Detailed Timing Descriptors.

This repository contains no code copied verbatim from any upstream crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under
the MIT License (see `LICENSE`).
