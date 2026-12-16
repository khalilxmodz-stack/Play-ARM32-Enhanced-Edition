# Play! ARM32 Enhanced Edition

An ARMv7-only Android adaptation of the open-source Play! PlayStation 2 emulator.

## Target

- Android native ABI: armeabi-v7a only.
- Native implementation: C and C++.
- Graphics: upstream Android OpenGL ES and Vulkan backends.
- CPU execution: the upstream JIT/code-generation path, with ARMv7 validation and profiling.
- SIMD: ARM NEON where supported by the selected build configuration.

This project prioritizes correctness, reproducible builds, measured performance improvements, and compatibility on 32-bit ARM devices. It does not claim that every PS2 game will run at full speed.

## Upstream and licensing

Based on [Play!](https://github.com/jpd002/Play-) by Jean-Philip Desjardins and contributors. Upstream source files and third-party dependencies retain their respective copyright notices and licenses. See License.txt and the license files in each dependency.

## Building

The Android ARM32 GitHub Actions workflow builds and verifies an unsigned APK for armeabi-v7a only.

## Performance roadmap

See [docs/ARM32_PERFORMANCE_ROADMAP.md](docs/ARM32_PERFORMANCE_ROADMAP.md).

## BIOS and game images

Play! uses a built-in high-level emulation BIOS; an external PS2 BIOS file is not required by the upstream emulator. Use only game images that you are legally entitled to use.


## P!S game library

On first launch, Play! creates a dedicated `P!S` folder inside the app-specific external files directory (`Android/data/com.virtualapplications.play/files/P!S`). Put PS2 disc images there; the library is scanned automatically on startup and when the game list is refreshed. Supported disc formats include `.iso`, `.mds`, `.isz`, `.cso`, `.cue`, and `.chd`; for CUE images, keep the referenced `.bin` file beside the `.cue` file. Standalone `.bin` files are not bootable entries.

## Speed and low-load settings

The Android emulator settings include global emulation speeds from `0.25x` to `2.0x`, with `1.0x` as normal. Slow speeds reduce emulated CPU work; audio is time-stretched to follow the selected rate. For lower-end devices, use the OpenGL/Vulkan option that performs best on the device, keep the resolution factor at `1x`, and leave forced bilinear filtering disabled unless a game needs it. Performance varies by game and device.
