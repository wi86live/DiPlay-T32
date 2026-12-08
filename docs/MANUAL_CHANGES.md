# NiPlay（Nissan X-Trail T32 专版）手动修改说明

本文档记录在 `DiPlay-Legacy-Android-T32`（`v0.2.46-t32.7`）基础上定制 **NiPlay（USB 有线专版）** 的全部手动修改项，便于后续维护或按步骤复现。

---

## 1. 修改包名与应用显示名称（免 Bridge 壳）

为适配日产奇骏 T32 / 航盛 NTDA3 原车桌面白名单，直接将主应用包名修改为 `com.kdd.wisdomeyes`，并将显示名称改为 `NiPlay`：

1. **[mobile/build.gradle.kts](../mobile/build.gradle.kts)**（`android.defaultConfig`）：
   - 将 `applicationId` 从 `"com.shihab.diplay"` 修改为 `"com.kdd.wisdomeyes"`。
   - `ndk.abiFilters` 仅保留 `"armeabi-v7a"`。
   - `androidResources.localeFilters` 仅保留 `listOf("en", "zh-rCN")`。
2. **应用名称与界面文案**：
   - 修改 `mobile/src/main/res/values/strings.xml` 中的 `app_name` 为 `NiPlay`。
   - 将 `common/src/main/res/values/` 与 `common/src/main/res/values-zh-rCN/` 下 `strings.xml`、`strings_default_connection.xml`、`update_strings.xml` 中面向用户的 `DiPlay` 文案替换为 `NiPlay`（保留 `Downloads/DiPlay` 路径说明）。

---

## 2. 替换桌面图标与 CarPlay 默认车辆图标 / 名称

1. **应用桌面图标**：
   - 替换 `common/src/main/res/drawable/ic_carplay.png`（192×192），在日产风格圆弧图标基础上将中心文字由 `NISSAN` 替换为 `NiPlay`。
2. **CarPlay 车辆返回图标与默认名称**：
   - 将原 `NiPlay-Bridge-com.kdd.wisdomeyes.apk` 中的 `NISSAN` 图标替换到：
     - `common/src/main/res/raw/ic_car_home.png`
     - `common/src/main/res/raw/placeholder_icon.png`
     - `common/src/main/assets/car_brands/nissan.png`
   - 在 `common/src/main/java/com/shilapi/xcertplay/AirPlayPersistence.kt` 中将 `DEFAULT_OEM_LABEL` 由 `"BYD"` 修改为 `"Nissan"`。

---

## 3. 彻底清理 Wi-Fi、蓝牙与热点连接选项（仅保留 USB）

1. **`common/src/main/java/com/shilapi/xcertplay/AirPlayPersistence.kt`**：
   - `loadWirelessEnabled` / `saveWirelessEnabled` 固定返回并写入 `false`。
2. **`common/src/main/java/com/shilapi/xcertplay/DiPlayActivity.kt`**：
   - 首页（`home`）：移除 `choosePhone()`（“选择 iPhone”蓝牙按钮），连接按钮固定调用 `connect(false)`。
   - 连接设置（`SettingsSection.CONNECTION_SETUP`）：移除车机蓝牙 MAC 配置项（`settings_car_bluetooth_mac_title` / `promptCarBluetoothMac()`）。
   - 自动连接（`SettingsSection.AUTOMATIC_CONNECTION`）：移除“选择 iPhone”按钮，将开机自启 `needsAdb` 设为 `{ false }`。
   - 权限与帮助（`SettingsSection.PERMISSIONS_AND_HELP`）：移除“蓝牙设置”和“无线连接帮助”按钮。
   - 连接向导（`connectionSetup`）：移除“配对你的 iPhone（蓝牙/Wi-Fi）”步骤，仅保留 USB 有线连接与权限检查。
   - `connect(wirelessRequested)`：内部强制 `val wireless = false`。
3. **`common/src/main/java/com/shilapi/xcertplay/CarPlayHostActivity.kt`**：
   - `loadConnectionSettings()` 强制 `wirelessEnabled = false` 并持久化。
   - 移除浮层设置菜单中的无线 CarPlay 开关、热点模式选择与热点状态区块。

---

## 4. 精简 BYD 专属功能、无用模块与多语言资源

1. **移除未使用模块与资源**：
   - `settings.gradle.kts` 移除 `:home`、`:maphost`，并删除 `samples/` 目录。
   - `common/src/main/res/xml/locales_config.xml` 仅保留 `en`、`zh-CN`，删除 `values-ar`、`values-es`、`values-ru`、`values-uk`、`values-zh-rTW` 资源目录。
   - 删除 `shared/src/main/assets/byd-hud-icons/` 与 `common/src/main/assets/car_brands/byd.png`，并在 `CarBrandPresets.kt` 中移除 `"byd"` 预设。
   - 清理根目录历史 `DiPlay-v0.2.*.apk.sha256` 校验文件及旧版 `DiPlay-v0.2.14-验证说明.md`，将辅助文档统一整理至 `docs/`。
2. **Manifest 与业务逻辑解耦**：
   - `common/src/main/AndroidManifest.xml`：移除 `AdbClusterActivity` 声明、`PACKAGE_USAGE_STATS` 权限与 `com.byd.carsettings` 包查询。
   - `shared/src/main/AndroidManifest.xml`：移除 BYD 相关 `<queries>` 包名声明。
   - `CarPlayController.kt`、`CarPlayVideo.kt`、`DiPlaySessionService.kt`、`WheelKeyService.kt`：移除 `BydNavigationOutputs` 调用与 BYD 专属状态判断（`DiPlaySessionService.onTaskRemoved` 固定走 `TaskRemovalPolicy.actionFor(false)` 保持后台存活）。

---

## 5. 修复裁剪后遗留的运行时与逻辑隐患

1. **防止拉起已移除的 `AdbClusterActivity`**：
   - `common/src/main/java/com/shilapi/xcertplay/AdbClusterRouter.kt`：`enabled(context)` 固定返回 `false`。
   - `common/src/main/java/com/shilapi/xcertplay/AirPlayPersistence.kt`：`loadAdbClusterEnabled(context)` 固定返回 `false`，`saveAdbClusterEnabled(...)` 统一写入 `false`。
2. **统一关闭车辆电池状态提供者**：
   - `common/src/main/java/com/shilapi/xcertplay/CarPlayHostActivity.kt`：构造 `CarPlayController` 时将 `vehicleStatusProvider` 直接设为 `null`（与 `vehicleStatusEnabled = false` 保持一致）。

---

## 6. 编译签名与车机 ADB 无障碍注意事项

1. **本地签名配置（`mobile/build.gradle.kts`）**：
   - 本地编译需准备 `release-signing.jks` 与 `DIPLAY_AUTH_ASSETS_DIR`（均已加入 `.gitignore`），并在 `VerifyDiPlaySigningTask.allowedReleaseFingerprints` 中包含本地签名证书的 SHA-256 指纹。
2. **航盛 NTDA3 无障碍服务开机重置**：
   - 航盛系统（`com.hsae.d531mc.userbehaviors`）在车机重启后可能将 `enabled_accessibility_services` 重置为仅剩原厂 `AppChangeService`。若重启后再次出现 VPN/USB 授权弹窗，请按 [离线安装与 ADB 配置指南](OFFLINE_INSTALL.md) 重新通过 ADB 追加 `UsbAutoConfirmService` 与 `WheelKeyService`。
