<p align="center"><img src="docs/unilink.svg" width="76" height="76" alt="UniLink Next"></p>

<h1 align="center">UniLink Next</h1>
<p align="center">把手机里的应用放到平板边上，手机仍能做别的事。</p>
<p align="center"><b>beta1 · 40052</b>　/　局域网协同　/　Android 双端兼容性测试</p>

## 先选安装包

> 本页为兼容性测试说明。请以本仓库 Releases 的公开版本为准，预发布尚未公开时，下方下载链接暂不可用。

打开 [beta1 下载页](https://github.com/lyxad772-create/Unilink-Next/releases/tag/beta1) 的 **Assets**。手机、平板各装一个文件，两个图标都叫 **UniLink Next**。GitHub 自动生成的 `Source code` 压缩包不是安装包。

| 安装在哪 | 在 Assets 中选择 | 使用条件 |
| :-- | :-- | :-- |
| 手机 · 分享端 | **[UniLink-Phone-beta1.apk](https://github.com/lyxad772-create/Unilink-Next/releases/download/beta1/UniLink-Phone-beta1.apk)** · 2.28 MiB | Android 12 / API 31 起，系统须能进行无线调试配对 |
| 平板 · 控制端 | **[UniLink-Tablet-beta1.apk](https://github.com/lyxad772-create/Unilink-Next/releases/download/beta1/UniLink-Tablet-beta1.apk)** · 29.74 MiB | Android 10 / API 29 起，支持悬浮显示 |
| 电脑下载后分发给两端 | **[UniLink-Next-beta1.zip](https://github.com/lyxad772-create/Unilink-Next/releases/download/beta1/UniLink-Next-beta1.zip)** | 同一组 APK，附中文说明、隐私与许可文本 |

[首次连接](docs/SETUP.md) · [兼容性测试与排障](docs/TESTING.md) · [隐私与权限](PRIVACY.md) · [安装包校验](docs/VERIFY.md)

> **配对前请读：** 手机的无线调试授权范围大于 UniLink 的共享列表。只在可信的私人网络中，将自己有权操作的手机与可信平板配对。不要把配对码、二维码或指纹发给任何人。若只想试轻窗，可以跳过通知使用权。

## 第一次试，建议先用计算器

1. 两端连接同一 Wi-Fi，按引导授权。分别点「核对配对」，交叉确认两组指纹一致。
2. 平板点「配对新设备」。手机打开系统「无线调试」扫描平板二维码，或使用配对码。完成后回到 UniLink Next。
3. 手机首页「选择应用」勾选计算器并确认。保持手机亮屏解锁，在平板点「连接手机 → 手机副屏 → 计算器」。
4. 试着移动和缩放轻窗。点平板上的「×」后，检查手机原来的操作是否被打断。**请先保存进度**，窗口退出、手机接管或掉线时，部分系统可能结束页面。

## 可以体验什么

- **手机应用轻窗**：应用仍运行在手机上，支持的设备最多可同时打开三扇。也可以单独连接手机主屏。
- **右侧快捷选取栏**：平板下拉快捷设置点「Unilink」即可打开。拖动左下角调整大小，轻触手柄恢复默认。横竖屏分别记忆。
- **可选通知同步**：可指定应用、接收独立横幅。点击已共享应用的通知打开对应轻窗；未共享时先询问是否连接主屏。
- **文字与声音**：可发送文字或链接；开启手机声音转发时，其他应用的声音也可能传到平板。

## 本轮想验证什么

优先反馈其他机型能否完成首次配对、打开一个真实副屏、接管后保持在手机前台，以及切网后能否重新找到设备。遇到问题先看 [排障与测试表](docs/TESTING.md)，再从 [Issues → New issue](https://github.com/lyxad772-create/Unilink-Next/issues/new/choose) 选择「设备兼容性」或「故障反馈」。顺利跑通的组合也欢迎反馈。

开发阶段用过一加 Ace 5 Pro 与华为 MatePad 11（2021）。**beta1 做过离线检查，尚未完成真机或跨品牌验收**。最低安装版本不等于功能兼容，平板可用也不代表同品牌手机能作为分享端。

---

本仓库提供安装包说明与反馈入口，不含 UniLink 应用源码。第三方组件仍按各自许可提供。  
[更新记录](CHANGELOG.md) · [第三方声明](THIRD_PARTY_NOTICES.md) · [安全问题](SECURITY.md)
