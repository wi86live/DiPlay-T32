# NiPlay（Nissan X-Trail T32 专版）离线安装与 ADB 配置指南

本文档适用于在无外网环境下，将 **NiPlay**（基于 `DiPlay-Legacy-Android-T32` `v0.2.46-t32.7` 深度精简的日产奇骏 T32 / 航盛 NTDA3 USB 有线专版）离线安装并配置到车机。

---

## 1. 版本与上游说明

- **应用名称**：`NiPlay`
- **应用包名**：`com.kdd.wisdomeyes`（可直接显示在航盛 NTDA3 原车桌面，无需额外安装 Bridge 壳应用）
- **适用车机**：日产奇骏（X-Trail T32）/ 东风日产航盛 `NTDA3`（Android 4.4.3 / API 19，`armeabi-v7a`）
- **连接方式**：仅保留 **USB 有线 CarPlay**（已清理 Wi-Fi、蓝牙配对、热点及比亚迪 HUD/仪表等无关模块与多语言资源）
- **上游来源**：
  - 原始上游项目：[shihabal3amri/DiPlay](https://github.com/shihabal3amri/DiPlay)（基于 `xcertplay` GPL-3.0 与 `DiAuto` AGPL-3.0 界面设计）
  - 适配基础分支：[winkinwong/DiPlay-Legacy-Android-T32](https://github.com/winkinwong/DiPlay-Legacy-Android-T32) `v0.2.46-t32.7`（`7c0d804`）

---

## 2. 离线安装 APK
  - **进入设置 USB HOST设置，调成设备模式使用双公头A口数据线连接笔记本电脑和车机，有尝试过插笔记本电脑的C口电脑不认，好像必须插电脑USB2.0的接口**
  - 原车系统不需要刷机，参考汽车之家这篇帖子[日产智联屏(19-21..款)菜鸟级安装APP方法](https://club.autohome.com.cn/bbs/thread/d43eb414f75b6753/94285692-1.html)
### 2.1 卸载旧版本（若存在）

如果车机此前安装过原版 `DiPlay`（`com.shihab.diplay`）必须先卸载再安装：

```bash
adb uninstall com.shihab.diplay
adb uninstall com.kdd.wisdomeyes
adb shell "rm -rf /data/data/com.shihab.diplay /data/user/0/com.shihab.diplay"
```
禁用原车 `iPod`（`iPod USB服务`）防止和DiPlay抢占手机USB：

```bash
adb.exe shell "su -c 'pm disable com.hsae.d531mc.ipod'"
adb.exe shell "su -c 'pm disable com.hsae.ipod'"
```

> 若电脑端存在多个 ADB 设备或无序列号设备，可先运行 `adb devices -l` 查看 `transport_id`，并使用 `adb -t <id> ...` 指定目标车机。

### 2.2 安装新版本

```bash
adb install NiPlay-v0.2.46-t32.7-trim2-nissan-t32.apk
```

看到 `Success` 即表示安装完成。

---

## 3. 离线开启无障碍权限（推荐）

由于部分老款车机精简了系统无障碍设置入口或 `appops` 命令，可通过 ADB 直接启用 NiPlay 的两个无障碍服务，实现**插入 iPhone 自动确认 USB 读取弹窗**以及**方向盘按键控制**：

1. **先查询车机当前已启用的无障碍服务**（避免覆盖原车自带服务）：
   ```bash
   adb shell settings get secure enabled_accessibility_services
   ```
   在航盛 NTDA3 车机上，常见原有服务为：
   `com.hsae.d531mc.userbehaviors/com.hsae.d531mc.userbehaviors.accessibilityservice.AppChangeService`

2. **在原有服务后用冒号 `:` 追加 NiPlay 的两个服务**：
   - USB 自动确认服务：`com.kdd.wisdomeyes/com.shilapi.xcertplay.UsbAutoConfirmService`
   - 方向盘按键服务：`com.kdd.wisdomeyes/com.shilapi.xcertplay.WheelKeyService`

   完整命令示例：
   ```bash
   adb shell "settings put secure enabled_accessibility_services 'com.hsae.d531mc.userbehaviors/com.hsae.d531mc.userbehaviors.accessibilityservice.AppChangeService:com.kdd.wisdomeyes/com.shilapi.xcertplay.UsbAutoConfirmService:com.kdd.wisdomeyes/com.shilapi.xcertplay.WheelKeyService'"
   adb shell settings put secure accessibility_enabled 1
   ```

3. **验证是否生效**：
   ```bash
   adb shell settings get secure enabled_accessibility_services
   adb shell settings get secure accessibility_enabled
   ```
   确认输出中包含上述三个服务且 `accessibility_enabled` 为 `1`。

---

## 系统优化（可选）
   - 如果需要可以禁用一些系统组件，运行更丝滑
```bash
adb shell "pm disable com.hsae.d531mc.logservice; pm disable com.szlanyou.appstore; pm disable com.szlanyou.appstoreupdate; am force-stop com.hsae.d531mc.logservice; am force-stop com.szlanyou.appstore; am force-stop com.szlanyou.appstoreupdate"
```
将 window_animation_scale、transition_animation_scale、animator_duration_scale 设为 0（或 0.5），减少双核 CPU 和 GPU 的动画渲染开销。
   
-禁用系统过度动画，流畅度加一
   ```bash
  adb shell "settings put global window_animation_scale 0; settings put global transition_animation_scale 0; settings put global animator_duration_scale 0"
   ```
## 4. 离线源码编译说明（可选）

如需自行从源码离线编译 Release APK，请准备以下本地文件（均已加入 `.gitignore`，不会提交到仓库）：

1. **`local.properties`**：配置本地 Android SDK 路径，例如：
   ```properties
   sdk.dir=path/to/android-sdk
   ```
2. **MFi 运行时认证资源**：通过环境变量 `DIPLAY_AUTH_ASSETS_DIR` 指定包含认证资源的目录（或置于 `.private/runtime-assets`）。
3. **签名密钥库**：在项目根目录放置 `release-signing.jks`（或通过 `ANDROID_KEYSTORE_*` 环境变量传入），并在 `mobile/build.gradle.kts` 的 `allowedReleaseFingerprints` 中确认包含对应证书 SHA-256 指纹。
4. **执行编译**：
   ```bash
   ./gradlew :mobile:assembleRelease --offline --no-daemon
   ```
   生成的 APK 位于 `mobile/build/outputs/apk/release/`。
