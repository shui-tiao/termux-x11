# Termux:X11 简体中文版

基于上游 [termux/termux-x11](https://github.com/termux/termux-x11) 的简体中文汉化构建，构建流程与上游 `.github/workflows/debug_build.yml` 完全一致（同一套 Gradle 任务、JDK 17、NDK 29.0.14206865），未改动任何 Java / C / C++ 代码逻辑。

## 本次改动

- 新增 `lorie/src/main/res/values-zh-rCN/strings.xml`：覆盖全部 108 条界面字符串（主界面按钮、通知栏、四个设置页、各类开关与说明）
- 新增 `lorie/src/main/res/values-zh-rCN/arrays.xml`：下拉选项的中文显示文本
- `values/arrays.xml` 增补 `*Entries` 显示数组；**entryValues 保持上游原值不变**，因此偏好设置存取、`"native"` / `"exact"` / `"1"` 等逻辑判断不受影响
- `xml/preferences.xml` 仅把列表项的 `app:entries` 指向新增的显示数组，其余配置未动

## 产物

| 文件 | 说明 |
| --- | --- |
| `termux-x11-default-release.apk` | 默认版，任意 Termux（GitHub / F-Droid / Google Play）均可使用 |
| `termux-x11-sharedUid-release.apk` | 共享 UID 版，避免切到桌面后 Termux 被 Android 降频；**仅适配 GitHub 版 Termux** |
| `termux-x11-default-debug.apk` | 调试版，便于排查问题 |
| `termux-x11-nightly-1.03.01-0-all.deb` | 配套 Termux 软件包（Debian 系） |
| `termux-x11-nightly-1.03.01-0-any.pkg.tar.xz` | 配套 Termux 软件包（Arch 系） |
| `SHA256SUMS.txt` | 以上文件的校验值 |

APK 含 `arm64-v8a` / `armeabi-v7a` / `x86` / `x86_64` 四套 `libXlorie.so`，全架构通用；按上游 `build.gradle` 约定，release 变体同样使用仓库内置的 `testkey_untrusted.jks` 签名。

## 安装

1. 安装 APK（二选一，不要同时装两个）
2. Termux 内执行：`pkg i x11-repo && pkg i termux-x11-nightly`
3. 启动桌面：`termux-x11 :1 -xstartup "dbus-launch --exit-with-session xfce4-session"`

## 已知说明

- 界面语言跟随系统：**系统语言为简体中文时生效**，其他语言回落到英文（上游默认资源）
- 少数选项（如分辨率 `1280x720`、`displayResolution` 列表）本身是语言中立的值，未做翻译
- 应用名仍为 `Termux:X11`，包名 `com.termux.x11` 与上游一致，可与官方版本互相覆盖安装（签名不同需先卸载）
