# Pokemon Mini for KriSTer (AMD Kria KV260)

KV260 port of **Pokemon Mini** (`pokemonmini`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Console
- **Status:** **PORTED + VERILATOR SV-LINT PASS (pending morning Vivado .bit.bin & KV260 HDMI test)**
- **Port Notes:** Fixed 40MHz/32MHz/4.21MHz MMCM+div4 PLL, fixed p0_s1c88.sv SC/ALUOP declarations & ADC_BUS inout.
- **Live HDMI Test:** Pending morning KV260 hardware validation with real game ROMs *(no ROMs or BIOS files are included in this repository)*

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/PokemonMini_MiSTer](https://github.com/MiSTer-devel/PokemonMini_MiSTer)
- **Upstream Commit:** `4c0baf3008f3`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_pokemonmini_kv260.tcl`), drop-in core manifest (`pokemonmini.kvcore`), and `manifest.json`

## Building

```bash
git clone https://github.com/KriSTer-devel/Template_KriSTer.git
git clone https://github.com/KriSTer-devel/PokemonMini_KriSTer.git
git clone https://github.com/MiSTer-devel/PokemonMini_MiSTer.git PokemonMini_KriSTer/upstream && git -C PokemonMini_KriSTer/upstream checkout 4c0baf3008f3
export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
export UPSTREAM_CORE_DIR="$(pwd)/PokemonMini_KriSTer/upstream"
vivado -mode batch -stack 2000 -source PokemonMini_KriSTer/kv260/build_pokemonmini_kv260.tcl -tclargs --jobs 4
```

## License & Media Policy

This repository contains **source code only**. Zero copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here.
