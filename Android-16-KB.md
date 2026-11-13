# Android 16 KB page compatibility

[中文](Android-16-KB-zh) · [Home](Home)

ArcadiaPlus ships native Flutter, Dart AOT, Rust and plugin libraries. Compatibility requires ELF segment alignment, APK ZIP alignment and correct runtime behavior. Updating Gradle or the NDK alone is not sufficient. [Android guidance](https://developer.android.com/guide/practices/page-sizes)

## Build requirements

- AGP 8.11.1 and NDK 28.2.13676358.
- `useLegacyPackaging = false` keeps native libraries uncompressed and lets modern AGP align their ZIP entries.
- `rust/build.rs` sets `max-page-size=16384` and `common-page-size=16384` on the final Android cdylib link. Cargokit sets `CARGO_ENCODED_RUSTFLAGS`, so `.cargo/config.toml` alone cannot enforce this.
- CI and release workflows run `scripts/check_android_page_sizes.py` against every arm64-v8a and x86_64 `.so`, including Flutter and third-party plugins. Failure blocks subsequent publishing steps.

The script checks PT_LOAD alignment, congruent file offsets and virtual addresses, GNU_RELRO boundaries sharing writable pages, and ZIP data offsets for uncompressed libraries. It reads headers without extracting or buffering entire libraries.

## Verification

```sh
python scripts/check_android_page_sizes.py build/app/outputs/flutter-apk/app-release.apk
zipalign -c -P 16 -v 4 build/app/outputs/flutter-apk/app-release.apk
adb shell getconf PAGE_SIZE
```

Use `zipalign` from Android SDK Build Tools 35 or later. A runtime test requires the device to return `16384`. Then verify cold start, import, VPN start and stop, DNS, HTTPS, large transfers, background recovery and rotation. Starting in compatibility mode does not establish native 16 KB support.

For AAB distribution, check `PAGE_ALIGNMENT_16K` in `bundletool dump config --bundle=app-release.aab` and repeat APK checks on the packages produced by bundletool or Play.

## Build record

The complete release APK built on 2026-11-13 passed ELF, RELRO and ZIP checks for all ten arm64-v8a and x86_64 native libraries. Each ABI includes `libapp.so`, `libdartjni.so`, `libdatastore_shared_counter.so`, `libflutter.so` and `librust_lib_arcadiaplus.so`. Android SDK `zipalign -c -P 16 4` and APK v2 signature verification also passed. The local artifact uses the Android Debug certificate; production distribution requires release signing.

The connected OnePlus API 37 device returned `4096`; it cannot establish 16 KB runtime compatibility. Runtime testing on a 16 KB system and AAB delivery require separate verification using the procedure above.
