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
