# ARM32 Performance Roadmap

## Phase 0 — Reproducible baseline

- Restrict the Android application to armeabi-v7a.
- Build with the Android SDK, NDK, CMake, and Gradle versions declared by the project.
- Verify that the packaged native library is ELF32/ARM and that no 64-bit or x86 ABI is present.
- Record per-game frame rate, frame-time percentiles, CPU utilization, memory use, and thermal state before changing performance-sensitive code.

## Phase 1 — ARMv7 JIT validation

- The upstream CodeGen dependency contains an AArch32 code generator and selects it for the ARM EABI build.
- Confirm that the Android toolchain defines the expected ARM EABI macros and selects this backend in the actual APK build.
- Identify interpreter fallbacks, code-cache misses, dispatch overhead, and expensive helper calls.
- Add correctness tests before changing generated instruction sequences.

## Phase 2 — NEON and hot-path optimization

- Profile CPU and graphics paths on real ARMv7 hardware.
- Vectorize only measured kernels where data layout and alignment make NEON beneficial.
- Keep a portable scalar implementation and runtime-safe feature selection.
- Compare output and timing against the scalar path.

## Phase 3 — Memory and graphics pipeline

- Reduce avoidable allocations and copies.
- Measure texture upload, framebuffer transfer, synchronization, and cache behavior.
- Improve resource lifetime and reuse without changing GS-visible behavior.

## Phase 4 — Validation and compatibility

- Run available unit tests and Android build verification.
- Maintain a repeatable game test set with known boot and rendering checkpoints.
- Reject optimizations that improve average FPS but introduce timing, audio, or rendering regressions.

## Measurement policy

No performance gain is claimed until it is measured on the same device, game, scene, resolution, and thermal conditions against a recorded baseline. Correct emulation takes priority over speed.
