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
4. A bridge (`platforms/aether`, off unless `A07_AETHER_BRIDGE` is set, so the plain ARMSX2 app
   is unchanged) that lets the AetherSX2 screens drive this core, plus a few optional hooks in
   the core (`common/A07Hooks.h`, all null unless a front end sets them).

## Two builds

* **A07 PS2 app** (`build-app.yml`): the plain ARMSX2 app with changes 1 to 3. Run `a07_build.sh`.
* **A07 core for the AetherSX2 screens** (`build-aether.yml`): only the core, its libraries, the
  bridge's Java classes and the core's data files, nothing from AetherSX2. Run `a07_aether_build.sh`
  in Termux, then `a07_aether_make.sh`, which builds the app on the phone from the player's own
  copy of AetherSX2 (AetherSX2 is licensed CC BY-NC-ND 4.0, so it is never put on GitHub).

Tested only with a replay tool on a computer (changes 1 and 2) and on a phone (change 1 to 3).

## Building

Run `a07_build.sh` / `a07_aether_build.sh` in Termux, or start the workflow on the Actions page.
`build-app.yml` needs the secrets `A07_KEYSTORE_B64` and `A07_KEYSTORE_PASS` (a PKCS12 key with
the alias `a07`); `build-aether.yml` needs none.
