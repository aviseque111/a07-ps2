# A07 PS2 app

A test build for one phone (Samsung Galaxy A07, Mali-G57, Android 15), with
switches for heavy see-through effects such as smoke, fire and fog, and the look of
NetherSX2 v1.5-3668 (controller, colours, game list, side drawer).

It is **ARMSX2** (https://github.com/ARMSX2/ARMSX2), which is built on **PCSX2**,
at commit `2232a8133a5ccaab539110205b2a15fe902ce220`, plus the changes in
`patches/`. The emulator, its ARM64 translator and its app are the work of the
ARMSX2 and PCSX2 authors. Licence: GPL-3.0+, the same as theirs. The changes
here were written with Claude. This is not an official ARMSX2 or PCSX2 build.

## Changes

1. Switches for heavy see-through effects: `HeavyGlowEffects` and
   `HeavyCloudyEffects` = 0 (Normal, the default), 1 (Half size, Vulkan only) or
   2 (Remove), and `HeavyEffectLimit` (default 4).
2. Menu rows for them in the app's graphics settings and in the in-game menu.
3. A build option which turns the in-app updater off.
4. The on-screen controller: only one skin (NetherSX2), no Skins screen, the controls at the
   positions NetherSX2 v1.5-3668 gives them (distances from the screen corners, turned into
   screen fractions at run time), 75% opacity, and a one-time reset of saved layouts. The
   build deletes the "NetherSX2 Old" art.

5. The NetherSX2 look, step 1: NetherSX2's day and night colours as the only theme (they
   follow the phone's day/night setting), no start-up video, a new game list (plain bar with
   menu, search and grid/list buttons, cover grid or list rows, a folder button that starts a
   file) and a NetherSX2-style side drawer. The wave background, shelves, recents, news,
   friends, arcade and remote play are no longer shown on these screens (the code stays).

Changes 1 and 2 were tested with a replay tool on a computer and on a phone (1 to 3). Changes 4 and 5 are new.

## Building

Run `a07_build.sh` in Termux, or start the "Build A07 PS2 app" workflow on the
Actions page. The workflow needs the secrets `A07_KEYSTORE_B64` and
`A07_KEYSTORE_PASS` (a PKCS12 key with the alias `a07`).
