# Wario Land RE

Wario Land RE (Reimagined) brings *Wario Land: Super Mario Land 3* to Game Boy Color with new artwork across all 40 courses and seven regions. Gulls circle above Rice Beach, water spills from Mt. Teapot, and lightning strikes over the skull at Syrup Castle. The game keeps its original course layouts, controls and music.

The opening chase, file selection, Wario’s transformations, boss fights, treasure room, bonus games and all six endings have color artwork. Look for the diagonal **RE** badge on the wooden title sign.

[Download the v1.6 IPS patch and readme](https://github.com/Buyukcaglar/WarioLandRE/releases/download/v1.6/Wario-Land-RE-v1.6.zip)

## Changes in v1.6

- Hearts and Garlic, Bull, Jet and Dragon Pots now show their own colors as they pop out of item boxes. Course 1 keeps its original colors.
- Wario's yellow shirt and skin tones now show on the Kitchen Island map and all seven area maps.
- Corrected the colors of Wario's arms and gloves on File Select, when he stands or crouches, and in rooms with treasure chests.
- Fixed glove colors in the Stove Canyon and Genie boss rooms. The backgrounds keep their v1.5 timing during the coin shower and the Genie fight.

## Changes in v1.5

Course markers and route dots now preserve the scenery beneath them on all seven area maps. The scenery stays in place as paths open and when you return to a map.

- **Rice Beach** has smoother low-tide shading. Barrels and shorelines stay visible around markers, and waves roll beneath the paths.
- **Mt. Teapot and Stove Canyon** retain their map details when you find a secret exit late. The lid and flag stay in place on Mt. Teapot, and the boss emblem remains visible in Stove Canyon.
- **Sherbet Land** keeps snowy ridges and cave edges visible around course markers.
- **Parsley Woods** has clearer foliage, carts and dock edges before and after the lake drains.
- **Syrup Castle** has cleaner shorelines, steps and walls through both tower collapses.
- **SS Tea Cup** has a shaded wooden hull, a carved bow and a brighter wake. Waves move through the gaps beneath all three sails.

## Changes in v1.4

- Wario's nose now matches its gameplay pink throughout the treasure room, with all four hats and in both directions.
- Removed stray purple shading from his arms and gloves when he crouches to throw treasure, counts coins, shrugs, folds his arms or blinks.

## Screenshots

Captured from v1.3 at the original 160 × 144 resolution.

| Title screen | File select | Rice Beach |
| :---: | :---: | :---: |
| ![Wario under the wooden RE sign](screenshots/title.png) | ![The three file pipes and red curtains](screenshots/file-select.png) | ![Gulls over the palms at low tide](screenshots/rice-beach.png) |

| Course 3 at high tide | Mt. Teapot | Sherbet Land |
| :---: | :---: | :---: |
| ![Wario at the waterline in the crystal cave](screenshots/crystal-pool.png) | ![Water spilling down the side of Mt. Teapot](screenshots/mt-teapot.png) | ![Wario on an ice ledge above the clouds](screenshots/sherbet-land.png) |

| Stove Canyon | Parsley Woods | Syrup Castle |
| :---: | :---: | :---: |
| ![A lava pool beneath the orange sky](screenshots/stove-canyon.png) | ![Wario under the forest canopy](screenshots/parsley-woods.png) | ![Lightning over the skull at Syrup Castle](screenshots/syrup-castle.png) |

## What’s new in v1.3

- **Status bar.** Restored the blinking cursor in the status bar editor. Pause during a course and press Select 16 times. Hold B and press Left or Right to move, or Up or Down to change a digit.
- **Syrup Castle.** Lightning forks across a dark sky and thunder sounds over the map music. The castle and water light up with each strike. Four treetops now keep their foliage colors where they meet the castle steps and the water.
- **Wario’s face.** His nose now keeps its pink color in the opening, on both figures at file select, on the maps and during play. The jump and boat landing no longer pick up stray purple pixels under his chin.
- **Mt. Teapot.** The peaks and nearer ridge in Course 10 stay aligned when Wario turns around.
- **Rice Beach.** Adjusted the outlines of Wario’s gloves so more distant palm details stay visible when he carries a coin through a busy scene.

**Flashing lights** occur on the Syrup Castle map.

## Changes in v1.2

Version 1.2 fixed purple and green pixels on Wario’s face and gloves, the extra arm on ladders and the camera jitter on the moving platform in Course 4. The Heart Game targets now use their course colors, and waves roll past both bonus doors.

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

**Upgrading from an earlier version?** Back up your save and apply v1.6 to a fresh copy of the original game. Avoid stacking patches or loading an older emulator save state.

## File verification

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| Original Game Boy ROM (World) | 524,288 | `ac1682f17abcf590311a233289ee325214c2d71ab3a5aa175004002d85075e56` |
| IPS patch | 2,434,720 | `602332a6ac9bb646e2b511242c2eec21ebb3f2543aab0077932449f1ea75d52c` |
| Patched Game Boy Color ROM | 4,194,304 | `8bbb10c4112f62a8206f659eed6d7bc923c935e7d8cde4a53223b9412c947b8b` |

The original cartridge dump also matches CRC32 `40BE3889` and SHA-1 `ae65800302438e37a99e623a71d1c954d73c843e`.

## Compatibility

Tested in Gambatte and mGBA. In busy scenes, small details in the distant palms can simplify around barrels and coins to keep sprites visible. During the six-bag payment, the Genie’s eye highlights use a pale blue from the background palette.

## Credits

Wario Land RE by Buyukcaglar. Original game by Nintendo. [Wario Land disassembly](https://github.com/Kak2X/wl) by Kak2X and contributors.
