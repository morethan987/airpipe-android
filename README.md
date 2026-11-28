# airpipe-android

Airpipe 的 Android 端（Kotlin）。行为设计见 [docs/behavior.md](docs/behavior.md)，协议契约见上级仓库 `docs/protocol.md`。

## 环境重建

不需要 Android Studio、模拟器和 NDK（zstd-jni 的 AAR 自带各 ABI 的 `.so`）。工具链由 [mise.toml](mise.toml) 声明，在已 `mise activate` 的 shell 里（shims 模式即可）两条命令装完：

```bash
mise install  # Temurin JDK 21 + Android cmdline-tools
android sdk install platform-tools platforms/android-36 build-tools/36.0.0
```

踩坑记录（2026-11 实测：下载 1 GB 出头，落盘约 2.3 GB）：

- mise 的 `android-sdk` **只装 cmdline-tools**（`android`、`sdkmanager`），SDK 包要靠第二条命令。
- cmdline-tools 23.0 起 `sdkmanager` 已弃用，改用 `android sdk install`（包路径用 `/` 分隔）；不再需要 `--licenses`，它会自动写入 `<SDK>/licenses/`。
- `android` 首次运行会额外下载约 340 MB 到 `~/.android`，并默认开启使用统计，介意的话在 `~/.androidrc` 写一行 `--no-metrics`。
- mise 的 `--shims` 模式下 shell 里没有 `ANDROID_HOME`/`JAVA_HOME`，这是正常的：`./gradlew` 经由 `java` shim 启动时才注入。若仍报 `SDK location not found`，在 `local.properties` 加 `sdk.dir=/home/morethan/.local/share/mise/installs/android-sdk/latest`。
- `platforms/android-36` 对应 `compileSdk = 36`，`build-tools/36.0.0` 对应 AGP 8.13.2，升级时同步改这条命令。
- 首次 `./gradlew` 会下载 Gradle 8.14.6 和 Maven 依赖到 `~/.gradle`（约 1 GB）。
- `adb` 来自系统包 `android-tools`，或 SDK 的 `platform-tools`。

## 构建

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## 发布

```bash
./gradlew assembleRelease
# 产物：app/build/outputs/apk/release/app-release.apk
```

签名读取 `local.properties`（已 gitignore）和 `~/.keystores/airpipe.jks`，两者都不入库，重装系统后需从备份恢复。`local.properties` 只需这三项（`keyPassword` 复用 `keystore.password`，见 `app/build.gradle.kts`）：

```properties
keystore.file=/home/morethan/.keystores/airpipe.jks
keystore.password=<密码>
keystore.alias=airpipe
```

恢复后核对证书指纹，SHA-256 应为 `0f2ca09d25b797c4e375ea0e803e6b30e3e9b87ca2e0b2139e641753ac03e9a1`（`keytool` 输出为带冒号的大写）：

```bash
keytool -list -v -keystore ~/.keystores/airpipe.jks
~/.local/share/mise/installs/android-sdk/latest/build-tools/36.0.0/apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk
```

`~/.android/` 下的 `debug.keystore` 和 `adbkey` 与 release 签名无关，但也建议一并备份：前者丢失后新的 debug 包无法覆盖安装旧 debug 包，需先卸载；后者丢失后手机需重新授权 USB 调试。
