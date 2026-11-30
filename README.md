# a07-ps2

Changes for a PS2 emulator tailored to a Mali Android phone, built on PCSX2.

## patches/0001-heavy-effect-switches.patch

Adds switches, off by default, which leave out heavy see-through effects:
`SkipHeavyGlowEffects`, `SkipHeavyCloudyEffects` and `HeavyEffectLimit` (default 4).

Tested only with a replay tool on a computer, on Metal Gear Solid 3 Subsistence
captures. Not tested on a phone. Skipping can noticeably change a scene.

It applies to PCSX2 commit `51e3036bdb7cad7ae7e25ad8caa438b06f538c4e`:

    git clone https://github.com/PCSX2/pcsx2
    cd pcsx2
    git checkout 51e3036bdb7cad7ae7e25ad8caa438b06f538c4e
    git apply /path/to/0001-heavy-effect-switches.patch

Licence: GPL-3.0+, the same as PCSX2. Written with Claude.

## patches/0002-heavy-effect-half-size.patch

Apply after 0001. Each switch now has three values instead of on and off:
`HeavyGlowEffects` and `HeavyCloudyEffects` = 0 (Normal, the default),
1 (Half size) or 2 (Skip). These replace the two `Skip...` settings of 0001.

Half size works with the Vulkan renderer; other renderers draw normally.
Tested only with a replay tool on a computer. Speed on a phone is not measured.

    git apply /path/to/0001-heavy-effect-switches.patch
    git apply /path/to/0002-heavy-effect-half-size.patch

## patches/0003-heavy-effect-half-size-limit.patch

Apply after 0002. Half size now applies to single draws of one screenful or
more (before: two).

First phone timing, on a Mali-G57 with the malisx2 0.6.1 driver at native
resolution. A test program redrew one effect from Metal Gear Solid 3
Subsistence, and these are milliseconds for each redraw:

| Effect | Normal | Half size | Skip |
|--------|--------|-----------|------|
| Fire   | 19.2   | 7.0       | 0.4  |
| Fog    | 8.4    | 2.9       | 0.4  |

The 0.4 in the Skip column is the test's own work, included in every number.
This is not game speed. Half size broke even at about 0.6 screenfuls of fire.

    git apply /path/to/0001-heavy-effect-switches.patch
    git apply /path/to/0002-heavy-effect-half-size.patch
    git apply /path/to/0003-heavy-effect-half-size-limit.patch

## patches/0004-keep-textures-after-submit.patch

Apply after 0003. Fixes a fault which was already in PCSX2's Vulkan renderer:
if an upload buffer filled up part way through a draw, that draw went ahead
without its textures. Found by testing on a computer. How often games hit it is
not known.

## patches/0005-heavy-effect-shared-layer.patch

Apply after 0004. Heavy draws which follow one another now share one half-size
layer, so an effect made of many small pieces can gain from Half size too.

Tested only with a replay tool on a computer. With fire cut into 64 pieces, the
frame needed 154 rendering passes with a shared layer and 910 with a layer for
each piece, and the picture was identical to the uncut one. The phone test
program, which imitates this, had measured such fire at 20.4 ms with a layer
each and 7.1 ms with a shared one (19.5 ms at full size). The emulator's own
version has not been timed on a phone. In the captured Metal Gear Solid 3
scenes each effect is already one draw, so no change is expected there.

    git apply /path/to/0001-heavy-effect-switches.patch
    git apply /path/to/0002-heavy-effect-half-size.patch
    git apply /path/to/0003-heavy-effect-half-size-limit.patch
    git apply /path/to/0004-keep-textures-after-submit.patch
    git apply /path/to/0005-heavy-effect-shared-layer.patch
