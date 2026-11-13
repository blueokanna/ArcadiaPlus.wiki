# Build and verification

[中文](Development-zh) · [Home](Home)

Flutter owns the interface and platform integration. Rust owns FFI, state adaptation and native entry points. Corduit supplies proxy protocols and the TUN data path; RecurseX supplies local recursive DNS. The committed `pubspec.lock` and `rust/Cargo.lock` define the dependency graph.

## Toolchain

Use Flutter `>=3.47.0 <3.48.0` with Dart 3.13; CI pins Flutter 3.47.2. The Rust minimum is 1.88 and the pinned toolchain is 1.97.0. Android uses JDK 17, AGP 8.11.1 and NDK 28.2.13676358, with a minimum API level of 24.

```sh
flutter pub get --enforce-lockfile
flutter analyze
flutter test
python -m unittest discover -s scripts/tests
python scripts/check_engine_dependencies.py --offline
cargo fmt --manifest-path rust/Cargo.toml --all -- --check
cargo clippy --manifest-path rust/Cargo.toml --workspace --all-targets --all-features --locked -- -D warnings
cargo test --manifest-path rust/Cargo.toml --workspace --all-targets --all-features --locked
```

After changing public Rust APIs or DTOs, run `flutter_rust_bridge_codegen generate` and review the generated changes. Ordinary interface changes do not require bridge regeneration.

## Android release package

```sh
flutter build apk --release
python scripts/check_android_page_sizes.py build/app/outputs/flutter-apk/app-release.apk
```

Release signing requires all four environment variables: `ARCADIAPLUS_KEYSTORE_PATH`, `ARCADIAPLUS_KEYSTORE_PASSWORD`, `ARCADIAPLUS_KEY_ALIAS` and `ARCADIAPLUS_KEY_PASSWORD`. Without them, local release builds use the debug certificate. Release optimization does not imply production signing.

Production builds accept locked registry dependencies. `scripts/build_android_local.py` temporarily overrides sources for testing sibling Corduit and Courierust repositories, then restores the manifest and lockfile. Do not run concurrent Cargo dependency operations in `rust/` while it runs. Local engine tests do not establish the behavior of published registry packages.

Build Windows, Linux, macOS and iOS with the corresponding host SDK. HarmonyOS NEXT uses a separate Flutter OHOS toolchain; see the [platform guide](https://github.com/blueokanna/ArcadiaPlus/blob/main/ohos/README.md).
