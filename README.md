# Aerochrome EIR-VIS for SIGMA fp / fpSup

A visible-light Kodak Aerochrome / Ektachrome Infrared-inspired 65³ 3D LUT for the SIGMA fpSup LUT plugin. It renders red and magenta foliage, cyan and blue skies, dark teal water, sallow light skin, and neutral whites. It uses no near-infrared channel, so it is an approximation of the film look rather than a simulation.

## Requirements

- SIGMA fp with fpSup
- LUT plugin `LUT_v0.1.1test.BIN` or a compatible version
- COL-Share for the COLOR list

## Download

Download `Aerochrome_EIR_VIS_65.cube` from the [Releases](../../releases) page. It is the only custom asset in the release; the source archives GitHub adds are just this repository.

## Install

1. Copy `Aerochrome_EIR_VIS_65.cube` to `\fpSup\LUT\` on the card.
2. MENU → SYSTEM → fpSup page → LUT manager.
3. Open AEL Further Options.
4. Set Color space `P3 D60`, Gamma `Linear`, Color matrix `OFF`.
5. Press OK, then set On. Wait for the camera to convert — it writes its own `.JFT` cache to `LUTDATA`.
6. Select the `Aerochro...` COLOR tile.

## Format

- 65³ (65 x 65 x 65) LUT, 274,625 data rows
- Input: P3-D60 linear, 0..1
- Output: Rec.709 D65, Gamma 2.4

## Version notes

`LUT_v0.1.1test` has no Input range, Strength, or Monitoring rows. On `v0.1.8` and later, set Input range to `0-1`; the cube's `# FPSUP_INPUT_RANGE unit` header line should select it automatically.

## Limitations

- Visible light only; there is no near-infrared channel.
- Dry grass, light skin, and water are deliberate approximations of the EIR look.
- Extreme near-black LUT corners can band.

## File details

- `Aerochrome_EIR_VIS_65.cube`
- Size: 7,415,240 bytes
- SHA-256: `0f62e9e4195abfe66049c154e1fef3600c2b68cd7c0c0bbac91f65402b603b11`

## License

MIT
