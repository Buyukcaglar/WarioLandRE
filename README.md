# Wario Land RE

Wario Land RE (Reimagined) gives *Wario Land: Super Mario Land 3* a full Game Boy Color graphics overhaul. The surf rolls into Rice Beach, water spills from Mt. Teapot, and a purple skull crowns the brick towers of Syrup Castle. The original course layouts, controls and music carry through all 40 courses and seven regions.

The opening chase, file selection, Wario’s transformations, bosses, treasure room, bonus games and all six endings have color artwork. Look for the diagonal **RE** badge on the wooden title sign.

[Download the v1.1 IPS patch and readme](https://github.com/Buyukcaglar/WarioLandRE/releases/download/v1.1/Wario-Land-RE-v1.1.zip)

## Screenshots

Captured from v1.0 at the original 160 × 144 resolution.

| Title screen | File select | Rice Beach |
| :---: | :---: | :---: |
| ![Wario and the RE title sign](screenshots/title.png) | ![The three save-file pipes](screenshots/file-select.png) | ![Wario on the shore at Rice Beach](screenshots/rice-beach.png) |

| Mt. Teapot | Syrup Castle |
| :---: | :---: |
| ![Mt. Teapot and its waterfall](screenshots/mt-teapot.png) | ![The purple skull atop Syrup Castle](screenshots/syrup-castle.png) |

## Changes in v1.1

Hidden item boxes now blend into the palm fronds and water reflections at Rice Beach, the cave crystals in Courses 16, 19 and 26, and the forest leaves in Courses 31 and 37. The scenery stays in place while a bumped box rises. All 91 hidden boxes were checked against the original game for their reveal and reward.

## How to play

1. Start with a clean 524,288-byte dump of your own *Wario Land: Super Mario Land 3* (World) Game Boy cartridge. Check its SHA-256 against the value below.
2. Extract the ZIP. Use an IPS patcher to apply the enclosed patch to a copy of your original dump.
3. Save the result as `Wario Land RE.gbc` and open it in Game Boy Color mode. You can check the result against the patched ROM hash.

## File verification

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| Original Game Boy ROM (World) | 524,288 | `ac1682f17abcf590311a233289ee325214c2d71ab3a5aa175004002d85075e56` |
| IPS patch | 575,139 | `d7a4b94ac69a21c1b4fbc0bdde7ef57942b1d2504728558aad059a4ed2d5d3c6` |
| Patched Game Boy Color ROM | 2,097,152 | `aee217192c7d637f8abb54b869149bd03637e2ea01a0cacf08eb66b1bd3c02f0` |

The original cartridge dump also matches CRC32 `40BE3889` and SHA-1 `ae65800302438e37a99e623a71d1c954d73c843e`.
