# 小令 Tinymand for Windows

从系统托盘启动常用脚本、应用和本地服务。支持多个工作空间、按键排序、顺序工作流、结果定位、配置备份和脚本迁移修复。

**[下载 Windows 11 x64 便携版 0.1.1 · 76.5 MB](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.1.1/Tinymand-0.1.1-Windows-x64.zip)** · [校验文件](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.1.1/SHA256.txt) · [产品主页](https://xravity.xyz/tinymand/#windows) · [Mac 版](https://xravity.xyz/tinymand/#install)

## 34 种界面语言 · 34 interface options

默认跟随系统语言。首次启动点 **Language**，或右键点击托盘星芒 → **Language**，也可在设置中切换。切换不会改写工具名称、脚本、历史或确认记录。新增翻译使用了机器辅助，部分提示会回退到英文。

The interface follows Windows by default. Choose **Language** during setup, in Settings or from the tray context menu. Switching languages preserves your tools, scripts, history and approvals. New translations are machine-assisted. Some messages fall back to English.

简体中文 · 繁體中文 · English · العربية · Български · Català · Čeština · Dansk · Deutsch · Ελληνικά · Español · Suomi · Français · עברית · हिन्दी · Magyar · Bahasa Indonesia · Italiano · 日本語 · 한국어 · Bahasa Melayu · Norsk bokmål · Nederlands · Polski · Português (Brasil) · Português (Portugal) · Română · Русский · Slovenčina · Svenska · ไทย · Türkçe · Українська · Tiếng Việt

## 快速上手

升级先退出旧版，再把新 ZIP 解压到一个单独文件夹。

1. 下载 `Tinymand-0.1.1-Windows-x64.zip`，右键选择「全部解压」。程序自带运行库，请保留同目录的文件。
2. 双击 `Tinymand.exe`，选择项目文件夹，或添加单个工具。支持 `.bat`、`.cmd`、`.ps1`。PowerShell 遵循本机执行策略。
3. 点击系统托盘中的星芒，或按 **Ctrl + Alt + T** 打开遥控器。先核对文件，确认后再点一次才运行。右键点击星芒可打开管理中心或退出。

此 Windows 便携包未进行代码签名。如系统拦截，请保留安全设置。脚本以当前账号的权限执行，只运行来源可信、内容和依赖已经核实的工具。资料库保存在 `%LOCALAPPDATA%\Tinymand`。配置备份不含脚本，升级前请单独保存脚本文件。

ZIP 的 SHA-256 为 `f0a4e6bd39500269ce0e8c6e92b50b098fda94e79df3499a6cfdbcb55136b901`。可在下载目录中用 PowerShell 核对。

```powershell
Get-FileHash .\Tinymand-0.1.1-Windows-x64.zip -Algorithm SHA256
```

## Windows 11 x64

Quit the previous version before upgrading.

[Download the portable ZIP](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.1.1/Tinymand-0.1.1-Windows-x64.zip) and extract the entire folder. Launch **Tinymand.exe**, then click the tray star or press **Ctrl + Alt + T**. The app includes its runtime. This build is unsigned. Verify the ZIP checksum and keep system protections enabled.

This repository hosts Windows binaries and documentation. The automatically generated “Source code” archives contain the contents of this distribution repository. Use the Windows ZIP listed above.

[反馈问题 / Report an issue](https://github.com/xravitycapital/Tinymand-Windows-Releases/issues/new)

