# 构建与验证

[English](Development) · [首页](Home)

Flutter 负责界面与平台集成，Rust 负责 FFI、状态适配和平台入口。代理协议与 TUN 数据路径由 Corduit 提供，本地递归 DNS 由 RecurseX 提供。实际依赖以 `pubspec.lock` 和 `rust/Cargo.lock` 为准。

## 工具链

Flutter 版本须满足 `pubspec.yaml` 的 `>=3.47.0 <3.48.0`，Dart 为 3.13；CI 固定 Flutter 3.47.2。Rust 最低版本为 1.88，项目工具链固定为 1.97.0。Android 构建使用 JDK 17、AGP 8.11.1、NDK 28.2.13676358，最低 Android API 为 24。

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

修改 Rust 公共 API 或 DTO 后，运行 `flutter_rust_bridge_codegen generate` 并审查生成文件。普通界面改动不需要重新生成桥接代码。

## Android 发布包

```sh
flutter build apk --release
python scripts/check_android_page_sizes.py build/app/outputs/flutter-apk/app-release.apk
```

发布签名使用 `ARCADIAPLUS_KEYSTORE_PATH`、`ARCADIAPLUS_KEYSTORE_PASSWORD`、`ARCADIAPLUS_KEY_ALIAS` 和 `ARCADIAPLUS_KEY_PASSWORD` 环境变量，四项必须同时配置。没有配置时，本地 release 包使用调试证书；release 优化不代表已使用正式签名。

正式构建只接受锁定的注册表依赖。`scripts/build_android_local.py` 用于相邻 Corduit、Courierust 仓库联调，会临时设置源码覆盖并在结束时恢复清单与锁文件。运行期间不要同时操作 `rust/` 的 Cargo 依赖；联调结果不能代替注册表版本验收。

Windows、Linux、macOS、iOS 分别使用对应宿主 SDK 执行 `flutter build`。HarmonyOS NEXT 使用独立 Flutter OHOS 工具链，见[平台说明](https://github.com/blueokanna/ArcadiaPlus/blob/main/ohos/README.md)。
