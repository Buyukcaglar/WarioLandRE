# Wario Land RE

Wario Land RE (Reimagined) brings *Wario Land: Super Mario Land 3* to Game Boy Color with new artwork across all 40 courses and seven regions. Gulls circle above Rice Beach, water spills from Mt. Teapot, and a purple skull crowns the brick towers of Syrup Castle. The original course layouts, controls and music are intact.

The opening chase, file selection, Wario’s transformations, boss fights, treasure room, bonus games and all six endings have color artwork. Look for the diagonal **RE** badge on the wooden title sign.

[Download the v1.2 IPS patch and readme](https://github.com/Buyukcaglar/WarioLandRE/releases/download/v1.2/Wario-Land-RE-v1.2.zip)

## Screenshots

Captured from v1.2 at the original 160 × 144 resolution.

| Title screen | File select | Rice Beach |
| :---: | :---: | :---: |
| ![Wario under the wooden RE sign](screenshots/title.png) | ![The three file pipes and red curtains](screenshots/file-select.png) | ![Gulls over the palms at low tide](screenshots/rice-beach.png) |

| Course 3 at high tide | Mt. Teapot | Sherbet Land |
| :---: | :---: | :---: |
| ![Wario at the waterline in the crystal cave](screenshots/crystal-pool.png) | ![Water spilling down the side of Mt. Teapot](screenshots/mt-teapot.png) | ![Wario on an ice ledge above the clouds](screenshots/sherbet-land.png) |

| Stove Canyon | Parsley Woods | Syrup Castle |
| :---: | :---: | :---: |
| ![A lava pool beneath the orange sky](screenshots/stove-canyon.png) | ![Wario under the forest canopy](screenshots/parsley-woods.png) | ![The purple skull above the castle gates](screenshots/syrup-castle.png) |

## What’s new in v1.2

- **Rice Beach.** Gulls circle and cross paths in the opening and along the coast. At both tides, the water and distant islands scroll at different speeds. You can see the moving scenery between barrels and around coins.
- **Beyond the beach.** Layered mountains, forest canopies and clouds give distant scenery depth as Wario moves. Crystals glint, leaves stir and torch flames flicker.
- **Maps and menus.** The file-select curtains sway, waves move around Kitchen Island and water ripples behind the bonus-game pier.
- **Artwork fixes.** The Course 3 checkpoint cave follows the shore’s foam and reflections at both tides. Skull carvings match the stone pillars beneath them. This update also corrects colors on shared tiles and closes gaps in the scenery.

## Changes in v1.1

Hidden item boxes now blend into the palm fronds and water reflections at Rice Beach, the cave crystals in Courses 16, 19 and 26, and the forest leaves in Courses 31 and 37. The scenery stays in place while a bumped box rises. All 91 hidden boxes were checked against the original game for their reveal and reward.

## How to play

1. Start with a clean 524,288-byte dump of your own *Wario Land: Super Mario Land 3* (World) Game Boy cartridge. Check its SHA-256 below.
2. Extract the ZIP and use an IPS patcher to apply `Wario Land RE.ips` to a copy of that clean dump.
3. Save the 4 MiB result as `Wario Land RE.gbc` and open it in Game Boy Color mode.

**Upgrading from v1.0 or v1.1?** Back up your save and apply v1.2 to a fresh copy of the original game. Avoid stacking patches or loading an older emulator save state.

## File verification

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| Original Game Boy ROM (World) | 524,288 | `ac1682f17abcf590311a233289ee325214c2d71ab3a5aa175004002d85075e56` |
| IPS patch | 2,409,372 | `ebbd2c737ed98d7c5e2abdb15dcfb15b888c8d10245923d56f36c01610d193a2` |
| Patched Game Boy Color ROM | 4,194,304 | `94644d7df9fdf1d390f1dae0139ecca24331fa13b2c509584e55ec3ebc516d96` |

The original cartridge dump also matches CRC32 `40BE3889` and SHA-1 `ae65800302438e37a99e623a71d1c954d73c843e`.

## Compatibility

Tested in Gambatte and mGBA. Physical hardware remains unverified. In busy scenes, small details in the distant palms can simplify around barrels and coins to keep sprites visible.

## Credits

Wario Land RE by Buyukcaglar. Original game by Nintendo. [Wario Land disassembly](https://github.com/Kak2X/wl) by Kak2X and contributors.
