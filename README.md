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
