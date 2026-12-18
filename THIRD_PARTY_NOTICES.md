# 第三方声明与分发范围

此仓库用于发布 UniLink Next 的安装包说明、兼容性反馈和随附许可，不包含应用源代码。本次不为 UniLink 自有代码授予开源许可证。第三方组件及其许可独立适用，原有的许可、署名和权利不受此说明替代。

平板端基于 **Scrcpy Android 3.5.7**（Copyright (C) 2026 dhun2666，Apache-2.0）修改。涉及入口和本地化、无线调试配对界面、轻窗及多窗管理、输入、音频，以及与 UniLink 身份确认和应用共享的衔接。这是独立的修改版，并非上游官方发行版或设备厂商官方产品。

- [scrcpy](https://github.com/Genymobile/scrcpy) server 5.0.1：双端安装包均内置上游服务端，手机端用于 Root 协同，无需另行安装。
- [libadb-android](https://github.com/MuntashirAkon/libadb-android) 3.1.1：包含本地修改，选用 Apache-2.0，保留适用的 BSD-3-Clause、MIT 等声明，修改记录见全文。
- [Nayuki QR Code generator](https://www.nayuki.io/page/qr-code-generator-library) 1.8.0：用于本地生成配对二维码。
- 通知同步参考同一项目提供者的 LanNotifySync 2.0.1，已与 UniLink 的设备配对及传输流程整合，不需另装独立工具。

[查看 14 项组件的原始许可、声明和修改记录](docs/THIRD_PARTY_NOTICES.txt)。此文本直接来自本次双端合集，包含平板 APK 随附的许可。
