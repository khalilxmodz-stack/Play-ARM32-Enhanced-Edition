# Play! ARM32 Enhanced Edition

An ARMv7-only Android adaptation of the open-source Play! PlayStation 2 emulator.

## Project target

- **Android ABI:** armeabi-v7a only
- **Native code:** C and C++
- **Graphics:** the upstream Android OpenGL ES and Vulkan backends
- **CPU acceleration:** upstream JIT/code-generation path, with ARMv7-specific profiling and optimization planned
- **SIMD:** ARM NEON where supported by the selected build configuration

This project prioritizes correctness, reproducible builds, measurable performance improvements, and compatibility on 32-bit ARM devices. It does not promise that every PS2 game will run at full speed.

## Upstream

This project is based on [Play!](https://github.com/jpd002/Play-) by Jean-Philip Desjardins and contributors. Upstream source files and third-party dependencies retain their respective copyright notices and licenses. See [License.txt](License.txt) and each dependency's license.

## Build

The Android release workflow builds an APK for armeabi-v7a only. It uses the Android SDK, NDK, CMake, and the Gradle wrapper versions declared by the project.

The generated APK is unsigned unless signing credentials are deliberately configured in CI.

## Performance roadmap

See [docs/ARM32_PERFORMANCE_ROADMAP.md](docs/ARM32_PERFORMANCE_ROADMAP.md) for the staged optimization plan and validation rules.

## Important

Play! uses a built-in high-level emulation BIOS; an external PS2 BIOS file is not required by the upstream emulator. Use only game images that you are legally entitled to use.
