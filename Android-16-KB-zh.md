# Android 16 KB 页面兼容性

[English](Android-16-KB) · [首页](Home)

ArcadiaPlus 包含 Flutter 引擎、Dart AOT、Rust 和插件原生库。16 KB 兼容性需要同时满足 ELF 段对齐、APK 内 ZIP 对齐和运行时行为要求；只修改 Gradle 或 NDK 版本不足以完成验收。[Android 官方指南](https://developer.android.com/guide/practices/page-sizes?hl=zh-cn)

## 构建约束

- AGP 8.11.1 与 NDK 28.2.13676358。
- `useLegacyPackaging = false`，原生库按未压缩方式打包，由现代 AGP 完成 ZIP 对齐。
- `rust/build.rs` 在 Android cdylib 最终链接时设置 `max-page-size=16384` 和 `common-page-size=16384`。Cargokit 会设置 `CARGO_ENCODED_RUSTFLAGS`，因此不能只依赖 `.cargo/config.toml`。
- CI 和发布流程运行 `scripts/check_android_page_sizes.py`，检查 APK 内所有 arm64-v8a、x86_64 的 `.so`，包括 Flutter 与第三方插件。检查失败即阻止后续发布步骤。

脚本检查 PT_LOAD 对齐、文件偏移与虚拟地址同余、共享可写页面上的 GNU_RELRO 边界，以及未压缩库的 ZIP 数据偏移。不解包原生库，也不将整个库载入内存。

## 验证流程

```sh
python scripts/check_android_page_sizes.py build/app/outputs/flutter-apk/app-release.apk
zipalign -c -P 16 -v 4 build/app/outputs/flutter-apk/app-release.apk
adb shell getconf PAGE_SIZE
```

`zipalign` 来自 Android SDK Build Tools 35 或更新版本。设备必须返回 `16384` 才属于 16 KB 运行测试。随后验证冷启动、配置导入、VPN 启停、DNS、HTTPS、大文件传输、后台恢复及旋转。用兼容模式启动成功不能代替原生 16 KB 验收。

若分发 AAB，还应检查 `bundletool dump config --bundle=app-release.aab` 中的 `PAGE_ALIGNMENT_16K`，并对由 bundletool 或 Play 生成的 APK 重复检查。

## 本次构建记录

2026-11-13 完整 release APK 构建成功，arm64-v8a 和 x86_64 的十个原生库全部通过 ELF、RELRO 与 ZIP 16 KB 检查。每种 ABI 包含 `libapp.so`、`libdartjni.so`、`libdatastore_shared_counter.so`、`libflutter.so` 和 `librust_lib_arcadiaplus.so`；Android SDK 的 `zipalign -c -P 16 4` 与 APK v2 签名检查也通过。本地产物使用 Android Debug 证书，正式分发需配置发布签名。

连接的一加 Android API 37 设备返回 `4096`，不能用于证明 16 KB 运行兼容性。16 KB 系统运行测试和 AAB 交付仍按上述流程分别验收。
