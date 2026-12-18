# 如何核对安装包

[返回首页](../README.md) · [获取三个附件的 SHA-256](SHA256SUMS.txt)

两端均为 **beta 1.04 / 40056**。下面是发布附件的文件指纹，**不是配对用的设备指纹**。

| 设备 | 应用 ID | 最低系统 |
| --- | --- | --- |
| 手机 | `cn.local.unilink.next.phone` | Android 12 / API 31 |
| 平板 | `cn.local.unilink.next.tablet` | Android 10 / API 29 |

### 文件校验

```text
D3AF5D7041082ED5491D16CC5BCC287A00B942EEC7420C7D2AF70A3DFCB0B55E  UniLink-Phone.apk
81E29AD8838A6F027214EFD0B5B5CA2564C39741FD7302E5D9A902C46782D55F  UniLink-Tablet.apk
C293776DD001A6B3B3F50C9A92CBFA231A5309D8021949772A9721D88F203AE2  UniLink-Next.zip
```

如果两个 APK 都在当前目录，可用 PowerShell：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\UniLink-Phone.apk, .\UniLink-Tablet.apk
```

只下载其中一个文件时，保留对应的文件名即可。若下载了三个附件和外层校验文件，在支持 sha256sum 的环境可运行 `sha256sum -c SHA256SUMS.txt`。ZIP 内另有清单，用于校验解压出的文件，请勿与外层清单混用。

### APK 签名证书

两个 APK 使用同一签名。证书 SHA-256：

```text
B5C5AAA0ACE1A1BB89C0BD07DFBAE36A080725A24566DD627D7107BB1A427F94
```

装有 Android SDK Build Tools 的用户可在相应环境运行 `apksigner verify --print-certs UniLink-Phone.apk`。平板换成对应文件名，核对 `certificate SHA-256 digest`，忽略字母大小写。证书名称为 UniLink Next Development。

更新前也可与此前可信版本独立比对。文件摘要只能说明文件一致，不能单独证明发布者身份。若签名、摘要或设备角色不符，请暂停安装。
