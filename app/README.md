# A07 PS2 app

A test build for one phone (Samsung Galaxy A07, Mali-G57, Android 15), with
switches for heavy see-through effects such as smoke, fire and fog.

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

Tested only with a replay tool on a computer. Not yet tested on a phone.

## Building

Run `a07_build.sh` in Termux, or start the "Build A07 PS2 app" workflow on the
Actions page. The workflow needs the secrets `A07_KEYSTORE_B64` and
`A07_KEYSTORE_PASS` (a PKCS12 key with the alias `a07`).
