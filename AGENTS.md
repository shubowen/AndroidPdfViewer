# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

Android PDF viewer library (fork of barteksc/AndroidPdfViewer) that uses precompiled pdfium-binaries. A Gradle multi-module Android project with 3 modules:

- `pdfium-android` — JNI bindings to pdfium native library (C++ via CMake)
- `android-pdf-viewer` — High-level PDF viewer widget (depends on `pdfium-android`)
- `sample` — Demo Android app (depends on `android-pdf-viewer`)

### Environment

- **JDK 11** is required (Gradle 6.7.1 + AGP 4.1.3 are incompatible with JDK 17+)
- **Android SDK** at `/opt/android-sdk` (API 33, build-tools 33.0.2, NDK 25.2, CMake 3.10.2)
- Environment variables are set in `~/.bashrc`: `JAVA_HOME`, `ANDROID_SDK_ROOT`, `ANDROID_HOME`
- `local.properties` must point to the SDK/NDK locations (auto-generated during setup)

### Build Commands

```bash
# Debug build (must restrict ABIs — only arm64-v8a and armeabi-v7a .so files are available)
./gradlew assembleDebug -Pandroid.injected.build.abi=arm64-v8a

# Release build
./gradlew assembleRelease -Pandroid.injected.build.abi=arm64-v8a

# Lint (library modules only — sample has a known lint error)
./gradlew :android-pdf-viewer:lint :pdfium-android:lint
```

### Important Gotchas

- **ABI restriction is required**: The precompiled `libpdfium.so` files only exist for `arm64-v8a` and `armeabi-v7a`. Without `-Pandroid.injected.build.abi=arm64-v8a`, the build will fail trying to find x86/x86_64 `.so` files.
- **No unit/instrumented tests**: Only a placeholder `ApplicationTest.java` exists in `pdfium-android`. There are no meaningful automated tests.
- **Lint on `:sample` will fail** with `abortOnError` due to a pre-existing `Range` lint issue in `PDFViewActivity.java`.
- **No emulator testing possible** on x86_64 hosts: prebuilt native libs are ARM-only, so the sample APK cannot run on x86 emulators.
- **JDK 21 is needed for `sdkmanager`** commands (the latest Android cmdline-tools require class file version 61.0). Use `JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64` when running `sdkmanager`, but switch back to JDK 11 for Gradle builds.
