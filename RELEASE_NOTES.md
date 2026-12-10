# Aerochrome EIR-VIS v1.0.0

Visible-light Kodak Aerochrome / Ektachrome Infrared-inspired 65³ LUT for SIGMA fp with fpSup.

**The only custom asset in this release is `Aerochrome_EIR_VIS_65.cube`.** The source archives GitHub adds are just this repository (README, LICENSE, release notes); they contain no LUT or generator.

## Install

1. Copy `Aerochrome_EIR_VIS_65.cube` to `\fpSup\LUT\`.
2. MENU → SYSTEM → fpSup page → LUT manager → AEL Further Options.
3. Color space `P3 D60`, Gamma `Linear`, Color matrix `OFF`.
4. OK → On, wait for conversion (camera writes its `.JFT` cache to `LUTDATA`).
5. Select the `Aerochro...` COLOR tile.

Requires LUT plugin `LUT_v0.1.1test.BIN` or compatible, and COL-Share for the COLOR list.

Plugin `v0.1.1test` has no Input range/Strength/Monitoring rows. On `v0.1.8+` set Input range `0-1` (the cube's `# FPSUP_INPUT_RANGE unit` line should select it).

## Format

- 65³, 274,625 rows
- Input P3-D60 linear 0..1
- Output Rec.709 D65 Gamma 2.4

## Limitations

- Visible light only, no near-IR channel.
- Dry grass, light skin, and water are deliberate approximations.
- Extreme near-black corners can band.

## Asset

- `Aerochrome_EIR_VIS_65.cube`
- 7,415,240 bytes
- SHA-256 `0f62e9e4195abfe66049c154e1fef3600c2b68cd7c0c0bbac91f65402b603b11`

## License

MIT
