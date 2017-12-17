# Automatic Radiosonde Receiver Utilities

This fork of [rs1279's RS](https://github.com/rs1729/RS) codebase provides a set of utilities to allow automatic reception and uploading of radiosonde positions to multiple services, including:
* The [Habitat High-Altitude Balloon Tracker](https://tracker.habhub.org)
* APRS-IS (for display on sites such as [aprs.fi](https://aprs.fi)
* [OziPlotter](https://github.com/projecthorus/oziplotter), for mobile radiosonde chasing.

The key changes from the RS master codebase are:
* Addition of the auto_rx directory, containing the automatic reception software
* Modifications to the rs92ecc and rs41ecc decoders, to provide telemetry output in JSON format.

Improvements from the upstream RS codebase will be merged into this codebase where appropriate.

## Hardware Requirements
* Ideally, a standalone single-board computer (i.e. Raspberry Pi 2/3) to run the software.
* A RTLSDR receiver.
* An antenna suitable for receiving on 400-406 MHz (a basic [1/4 wave monopole](https://m0ukd.com/calculators/quarter-wave-ground-plane-antenna-calculator/) is usually good enough)
* For optimal receive performance, a preamplifier and a band-pass filter, like [this one](https://store.uputronics.com/index.php?route=product/product&path=59&product_id=54).

## Setup & Configuration

