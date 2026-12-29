# 小令 Tinymand for Windows

从系统托盘启动常用脚本、应用和本地服务。支持多个工作空间、按键排序、顺序工作流、结果定位、配置备份和脚本迁移修复。

**[下载 Windows 11 x64 便携版 0.1.1 · 76.5 MB](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.1.1/Tinymand-0.1.1-Windows-x64.zip)** · [校验文件](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.1.1/SHA256.txt) · [产品主页](https://xravity.xyz/tinymand/#windows) · [Mac 版](https://xravity.xyz/tinymand/#install)

## Windows 下载与签名说明 · Download and signing

**目前可免费下载的是 ZIP 便携版，其中的程序未签名。** 我们正在准备 Microsoft Store 版，计划使用[微软提供的免费 MSIX 签名](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)。商店版尚未上架。审核通过后，微软的签名只适用于商店分发的包，官网与 GitHub 的直接下载不包含该签名。

- Windows SmartScreen 可能提示“未知发布者”。请核对官网和本页的 ZIP SHA-256。校验值相同仅表示文件一致，不能证明程序安全。
- 如 Microsoft Defender 检测到威胁或隔离文件，请停止运行并查看[保护历史记录](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app)。请保留系统防护，不要添加排除项。若有疑问，可在本仓库反馈版本号和脱敏后的提示原文。

**The free portable ZIP contains an unsigned app.** A Microsoft Store edition is in preparation and is not yet available. If certified, Microsoft will sign the Store MSIX at no charge. That signature will not cover ZIP downloads from this site or GitHub. SmartScreen may flag an unknown publisher. Check the source and SHA-256. If Defender detects or quarantines a threat, stop and check Protection History. Keep system protections enabled.

## 34 种界面语言 · 34 interface options

默认跟随系统语言。首次启动点 **Language**，或右键点击托盘星芒 → **Language**，也可在设置中切换。切换不会改写工具名称、脚本、历史或确认记录。新增翻译使用了机器辅助，部分提示会回退到英文。

The interface follows Windows by default. Choose **Language** during setup, in Settings or from the tray context menu. Switching languages preserves your tools, scripts, history and approvals. New translations are machine-assisted. Some messages fall back to English.

简体中文 · 繁體中文 · English · العربية · Български · Català · Čeština · Dansk · Deutsch · Ελληνικά · Español · Suomi · Français · עברית · हिन्दी · Magyar · Bahasa Indonesia · Italiano · 日本語 · 한국어 · Bahasa Melayu · Norsk bokmål · Nederlands · Polski · Português (Brasil) · Português (Portugal) · Română · Русский · Slovenčina · Svenska · ไทย · Türkçe · Українська · Tiếng Việt

## 快速上手

升级先退出旧版，再把新 ZIP 解压到一个单独文件夹。

1. 下载 `Tinymand-0.1.1-Windows-x64.zip`，右键选择「全部解压」。程序自带运行库，请保留同目录的文件。
2. 双击 `Tinymand.exe`，选择项目文件夹，或添加单个工具。支持 `.bat`、`.cmd`、`.ps1`。PowerShell 遵循本机执行策略。
3. 点击系统托盘中的星芒，或按 **Ctrl + Alt + T** 打开遥控器。先核对文件，确认后再点一次才运行。右键点击星芒可打开管理中心或退出。

脚本以当前账号的权限执行，只运行来源可信、内容和依赖已经核实的工具。资料库保存在 `%LOCALAPPDATA%\Tinymand`。配置备份不含脚本，升级前请单独保存脚本文件。

ZIP 的 SHA-256 为 `f0a4e6bd39500269ce0e8c6e92b50b098fda94e79df3499a6cfdbcb55136b901`。可在下载目录中用 PowerShell 核对。

```powershell
Get-FileHash .\Tinymand-0.1.1-Windows-x64.zip -Algorithm SHA256
```

## Windows 11 x64

Quit the previous version before upgrading.

[Download the portable ZIP](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.1.1/Tinymand-0.1.1-Windows-x64.zip) and extract the entire folder. Launch **Tinymand.exe**, then click the tray star or press **Ctrl + Alt + T**. The app includes its runtime.

This repository hosts Windows binaries and documentation. The automatically generated “Source code” archives contain the contents of this distribution repository. Use the Windows ZIP listed above.

[反馈问题 / Report an issue](https://github.com/xravitycapital/Tinymand-Windows-Releases/issues/new)

