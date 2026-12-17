# 如何核对安装包

[返回首页](../README.md) · [获取三个附件的 SHA-256](SHA256SUMS.txt)

两端均为 **beta1 / 40052**。下面是发布附件的文件指纹，**不是配对用的设备指纹**。

| 设备 | 应用 ID | 最低系统 |
| --- | --- | --- |
| 手机 | `cn.local.unilink.next.phone` | Android 12 / API 31 |
| 平板 | `cn.local.unilink.next.tablet` | Android 10 / API 29 |

### 文件校验

```text
838A46A67A752DCF056454C035A82FCE4749337C8D9680C666490D1B4C74E8DC  UniLink-Phone-beta1.apk
C6D4161E4C29ED7645DC4CFAF570FF237840ECB06CE854A250B6610448D17389  UniLink-Tablet-beta1.apk
E797B375D831F81BAAC21EECEBF74794595B3D5EC4E11BB3E2DF58A3B6F6F351  UniLink-Next-beta1.zip
```

如果两个 APK 都在当前目录，可用 PowerShell：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\UniLink-Phone-beta1.apk, .\UniLink-Tablet-beta1.apk
```

只下载其中一个文件时，保留对应的文件名即可。若下载了三个附件和外层校验文件，在支持 sha256sum 的环境可运行 `sha256sum -c SHA256SUMS.txt`。ZIP 内另有清单，用于校验解压出的文件，请勿与外层清单混用。

### APK 签名证书

两个 APK 使用同一签名。证书 SHA-256：

```text
B5C5AAA0ACE1A1BB89C0BD07DFBAE36A080725A24566DD627D7107BB1A427F94
```

装有 Android SDK Build Tools 的用户可在相应环境运行 `apksigner verify --print-certs UniLink-Phone-beta1.apk`。平板换成对应文件名，核对 `certificate SHA-256 digest`，忽略字母大小写。证书名称为 UniLink Next Development。

更新前也可与此前可信版本独立比对。文件摘要只能说明文件一致，不能单独证明发布者身份。若签名、摘要或设备角色不符，请暂停安装。
