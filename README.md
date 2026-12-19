# 聚财 Pro+ 联网公开版

**Windows 10 / 11 x64 · 2.3.0 RC6 · 自签名公开预览**

[下载完整资源包 ZIP](https://github.com/kirsbae920/Jucai-Pro-Releases/releases/download/v2.3.0-rc.6/JucaiProPlus-Online-2.3.0-rc6-Windows-x64-Full.zip)　|　[仅下载安装包 EXE](https://github.com/kirsbae920/Jucai-Pro-Releases/releases/download/v2.3.0-rc.6/JucaiProPlus-Online-2.3.0-rc6-Preview-Setup-x64.exe)　|　[查看发布说明与校验值](https://github.com/kirsbae920/Jucai-Pro-Releases/releases/tag/v2.3.0-rc.6)

**首次使用建议下载 ZIP**，完整解压后打开「开始使用.txt」。内含安装程序、中文指南、导入模板、接口示例、授权与数据来源说明、文件校验清单。单独下载 EXE 也能安装全部功能，无需额外安装 Python。GitHub 自动提供的 Source code 压缩包仅包含本仓库的说明文件。

## 启动后能看到什么

联网模式默认打开官方公告页，向已启用的美联储、欧洲央行、加拿大央行、英国财政部和美国联邦贸易委员会订阅源各请求一次。公告按发布时间排序，采集时间单独显示。启动更新不发送搜索词、联系人或导入文件，不调用付费查询接口。

| 想做什么 | 操作 |
| --- | --- |
| 立即更新 | 在公告页点「联网刷新」。某个来源失败时，上次成功的记录会标为「旧缓存」并保留原采集时间。 |
| 定期刷新并保存 | 在公告页先勾选「查询后自动导出 Excel 和 CSV」，再勾选「每 30 分钟刷新公告」。定时刷新限当前会话。 |
| 关闭启动更新 | 在「设置 → 公开数据源管理」取消「联网运行时，启动后打开并刷新官方公告」，点击「保存设置」。原有本地运行设置也会保留。 |
| 查询公开资料 | 在「公开数据源 → Google、公开检索与公告」切换到 22 个公开接口之一。例如选 FDIC 银行证书号，输入 `3510`，点击「查询公开源」。 |
| 核对本地名单 | 「任务筛选 → 开始联网筛选」下载适用公开目录并在本机比对。离线时选择极速或深度模式，点击「按所选模式」。 |

手动查询会把输入的检索条件发送给所选服务。请仅提交有权查询的公开资料。Google 站点接口需自行配置，可能产生费用。外部服务可能限流，查询结果需人工复核。

## 安装与升级

1. 升级前退出程序，备份整个 `%USERPROFILE%\JuCaiV2` 目录。建议先用数据副本试用。
2. 在下载目录用 PowerShell 执行以下命令，将已下载文件的 SHA-256 与[校验清单](https://github.com/kirsbae920/Jucai-Pro-Releases/releases/download/v2.3.0-rc.6/SHA256SUMS.txt)逐项比对。忽略字母大小写。校验不一致请勿使用。

   ```powershell
   Get-FileHash .\JucaiProPlus-Online-2.3.0-rc6-* -Algorithm SHA256
   ```

3. 自签名证书没有公共信任链或可信时间戳，Windows 可能提示未知发布者。请勿导入信任证书或关闭系统防护。需要受信任发布者签名的环境请等待正式签名版本。
4. 运行安装程序，按提示安装。从开始菜单打开「聚财Pro+」。

[以往版本与回退下载](https://github.com/kirsbae920/Jucai-Pro-Releases/releases) · 反馈问题时请勿公开上传联系人、密钥或数据库。
