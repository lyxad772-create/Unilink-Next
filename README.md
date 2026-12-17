<p align="center"><img src="docs/unilink.svg" width="76" height="76" alt="UniLink Next"></p>

<h1 align="center">UniLink Next</h1>
<p align="center">在平板上独立操作手机应用，手机主屏可同时使用。</p>
<p align="center"><b>beta1 · 40052</b>　|　Android 局域网协同　|　兼容性测试版</p>

## 主要功能

- **应用轻窗**：应用在手机上运行，平板最多可同时显示三个独立窗口。手机打开同一应用时，对应轻窗自动关闭。
- **主屏控制**：在平板上查看并操作手机主屏，支持声音转发。
- **通知同步**：按应用同步通知。点击已共享应用的通知可直接打开轻窗。
- **文本传输**：在手机与平板之间发送文字和链接。

## 下载与安装

两端分别安装对应的 APK，无需电脑、Root 或额外安装 scrcpy。下载链接在 [beta1 公开发布](https://github.com/lyxad772-create/Unilink-Next/releases)后生效。

| 设备 | 系统要求 | 安装包 |
| :--- | :--- | :--- |
| 手机（分享端） | Android 12 及以上，必须支持无线调试 | [手机端 APK · 2.28 MiB](https://github.com/lyxad772-create/Unilink-Next/releases/download/beta1/UniLink-Phone-beta1.apk) |
| 平板（控制端） | Android 10 及以上，支持悬浮窗 | [平板端 APK · 29.74 MiB](https://github.com/lyxad772-create/Unilink-Next/releases/download/beta1/UniLink-Tablet-beta1.apk) |

[双端安装包及文档（ZIP）](https://github.com/lyxad772-create/Unilink-Next/releases/download/beta1/UniLink-Next-beta1.zip) · [安装包校验](docs/VERIFY.md)

## 首次连接

1. 两端连接同一可信 Wi-Fi，按引导完成授权。如需同步通知，另行授予手机端「通知使用权」。
2. 两端打开「核对配对」，交叉核对本机与对方的指纹。两组均一致后确认。
3. 平板选择「配对新设备」，在手机「无线调试」中扫码配对，或在平板手动输入配对信息。
4. 手机通过「选择应用」授权共享，保持亮屏解锁。在平板「连接手机 → 手机副屏」中选择应用。

> **安全提示**：无线调试的授权范围超出共享应用列表。仅与可信设备配对，勿泄露二维码、配对码或指纹。声音转发可能包含其他应用的音频。

## 兼容性与反馈

beta1 已通过离线检查，尚未完成真机及跨品牌验证。部分系统可能在关窗、接管或断线时结束应用页面，测试前请保存进度。

[连接指南](docs/SETUP.md) · [测试与排障](docs/TESTING.md) · [提交兼容性报告或故障反馈](https://github.com/lyxad772-create/Unilink-Next/issues/new/choose)

---

本仓库仅提供发行说明、安装包和反馈入口，不含应用源码。

[更新记录](CHANGELOG.md) · [隐私与权限](PRIVACY.md) · [第三方声明](THIRD_PARTY_NOTICES.md) · [安全问题](SECURITY.md)
