# 聚财 Pro+ 商业版

面向 Windows 10 / 11 x64 的桌面资料核对工具。这里提供安装包、版本说明和 SHA-256 校验值。

**[下载完整资源包 ZIP](https://github.com/kirsbae920/Jucai-Pro-Releases/releases/download/v2.3.0-rc.5/JucaiProPlus-2.3.0-rc5-Windows-x64-Full.zip)**

解压后打开「开始使用.txt」。资源包包含安装程序、导入模板、接口示例、使用指南、授权与数据来源说明、文件校验清单。只需安装的用户也可以单独下载下方 EXE。

**[下载 Windows x64 安装包（2.3.0 RC5 自签名预览版）](https://github.com/kirsbae920/Jucai-Pro-Releases/releases/download/v2.3.0-rc.5/JucaiProPlus-2.3.0-rc5-Preview-Setup-x64.exe)**

下载后运行安装程序，按提示完成安装，无需解压或安装 Python。Windows 可能提示未知发布者。

[查看所有版本与下载文件](https://github.com/kirsbae920/Jucai-Pro-Releases/releases)

## 2.3.0 RC5 公开预览版

- 在「公开数据源 → Google、公开检索与公告」中使用 22 个公开查询接口。美国 FDIC 银行证书号可试用 `3510`，芬兰 PRH 有限公司登记号可试用 `0112038-9`。
- 可在应用运行期间每 30 分钟刷新 5 个官方公告源，并导出 Excel 与 CSV。重复查询优先使用缓存。遇到服务限流请等待配额恢复。
- Google 网页搜索在默认浏览器打开。Google Cloud 站点索引需要自行配置，可能产生费用。只提交有权查询的公开信息。来源返回结果需人工复核。

## 下载与校验

如需单独校验安装包，在版本页面的 Assets 区下载名称以 `Preview-Setup-x64.exe` 结尾的安装包。GitHub 自动提供的 Source code 压缩包仅包含本仓库的说明文件。

在下载目录打开 PowerShell，运行以下命令。
```powershell
Get-FileHash .\JucaiProPlus-2.3.0-rc5-Preview-Setup-x64.exe -Algorithm SHA256
```
将结果与[发布页](https://github.com/kirsbae920/Jucai-Pro-Releases/releases/tag/v2.3.0-rc.5)的 SHA-256 比对，两个哈希值应一致，忽略字母大小写。校验不一致请勿使用。

**此预览版采用自动生成的自签名证书。** 证书没有公共信任链或可信时间戳，Windows 可能显示未知发布者。哈希校验只能检查文件一致性。请勿将证书加入系统信任库或关闭安全防护。需要受信任发布者签名的环境请等待正式签名版本。

升级前退出程序并备份整个 `%USERPROFILE%\JuCaiV2` 目录。备份含本地资料，请妥善保管。建议先用数据副本验证导入、筛选及导出。反馈问题时请勿公开上传联系人、密钥或数据库。
