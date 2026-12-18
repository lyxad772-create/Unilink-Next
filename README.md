<p align="center"><img src="docs/unilink.svg" width="76" height="76" alt="UniLink Next"></p>

<h1 align="center">UniLink Next</h1>
<p align="center">在平板上操作手机应用，手机主屏仍可独立使用。</p>
<p align="center"><b>Android 局域网协同</b> · 兼容性测试版 · <a href="https://github.com/lyxad772-create/Unilink-Next/releases/latest">最新版本</a></p>

## 主要功能

- **应用轻窗**：平板最多同时打开三个独立副屏。手机接管同一应用时，对应轻窗自动关闭。
- **主屏控制**：在平板上查看并操作手机主屏，支持声音转发。
- **通知同步**：按应用同步手机通知，支持独立横幅。点击已共享应用的通知可打开对应副屏。
- **文本传输**：在手机与平板之间发送文字和链接。

## 下载与安装

手机端可选 **无线调试** 或 **Root 协同**。平板无需 Root，连接时不需要电脑，也不必另装 scrcpy。

| 设备 | 系统要求 | 最新安装包 |
| :--- | :--- | :--- |
| 手机（分享端） | Android 12 及以上，支持无线调试配对或具备兼容的 Root 环境 | [手机端 APK](https://github.com/lyxad772-create/Unilink-Next/releases/latest/download/UniLink-Phone.apk) |
| 平板（控制端） | Android 10 及以上，支持悬浮窗 | [平板端 APK](https://github.com/lyxad772-create/Unilink-Next/releases/latest/download/UniLink-Tablet.apk) |

[双端安装包及文档（ZIP）](https://github.com/lyxad772-create/Unilink-Next/releases/latest/download/UniLink-Next.zip) · [SHA-256](https://github.com/lyxad772-create/Unilink-Next/releases/latest/download/SHA256SUMS.txt) · [校验说明](docs/VERIFY.md) · [历史版本](https://github.com/lyxad772-create/Unilink-Next/releases)

建议两端使用同一版本。已有用户可直接覆盖安装。默认每 24 小时检查更新，可在「设置 → 检查更新」调整或关闭，不自动下载安装。

## 首次连接

1. **核对身份**：两端连接同一可信 Wi-Fi，按引导完成必选授权，强烈建议开启自启动权限。在「核对配对」中交叉核对指纹，两组均一致后确认。
2. **选择投屏方式**：
   - **无线调试**：平板点「配对新设备」，手机通过系统「无线调试」扫码配对。也可在平板手动输入配对信息。
   - **Root 协同**：在引导页下方找到「已有 Root 的手机可选」。手机先点「管理 Root 协同服务」并确认开启，平板再点「核对 Root 协同」。无需开启无线调试。
3. **打开轻窗**：手机在「选择应用」中保存共享列表并保持亮屏解锁。平板点「连接手机」，选择应用打开副屏，或直接连接主屏。

> 只与可信设备配对。共享列表仅限制副屏直开，不限制主屏反控。请勿分享二维码、配对码或指纹。声音转发可能包含其他应用。使用 Root 协同时，Root 授权适用于整个手机端应用。

## 兼容性与反馈

[连接指南](docs/SETUP.md) · [测试与排障](docs/TESTING.md) · [提交兼容性报告或故障反馈](https://github.com/lyxad772-create/Unilink-Next/issues/new/choose)

---

本仓库仅提供发行说明、安装包和反馈入口，不含应用源码。

[更新记录](CHANGELOG.md) · [隐私与权限](PRIVACY.md) · [第三方声明](THIRD_PARTY_NOTICES.md) · [安全问题](SECURITY.md)
