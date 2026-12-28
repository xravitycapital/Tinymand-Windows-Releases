# 小令 Tinymand for Windows

从系统托盘启动常用脚本、应用和本地服务。支持多个工作空间、按键排序、顺序工作流、结果定位、配置备份和脚本迁移修复。

**[下载 Windows 11 x64 便携版 0.1.0 · 76.4 MB](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.1.0/Tinymand-0.1.0-Windows-x64.zip)** · [校验文件](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.1.0/SHA256.txt) · [产品主页](https://xravity.xyz/tinymand/#windows) · [Mac 版](https://xravity.xyz/tinymand/#install)

## 快速上手

1. 下载 `Tinymand-0.1.0-Windows-x64.zip`，右键选择「全部解压」。程序自带运行库，请保留同目录的文件。
2. 双击 `Tinymand.exe`，选择项目文件夹，或添加单个工具。支持 `.bat`、`.cmd`、`.ps1`。PowerShell 遵循本机执行策略。
3. 点击系统托盘中的星芒，或按 **Ctrl + Alt + T** 打开遥控器。先核对文件，确认后再点一次才运行。右键点击星芒可打开管理中心或退出。

本版为简体中文界面，未进行 Windows 代码签名。如系统拦截，请保留安全设置。脚本以当前账号的权限执行，只运行来源可信、内容和依赖已经核实的工具。资料库保存在 `%LOCALAPPDATA%\Tinymand`。配置备份不含脚本，升级前请单独保存脚本文件。

ZIP 的 SHA-256 为 `abb38275dff1f8473f74620fba86de1e5aba11d0c98d83cf435ec336148449cd`。可在下载目录中用 PowerShell 核对。

```powershell
Get-FileHash .\Tinymand-0.1.0-Windows-x64.zip -Algorithm SHA256
```

## Windows 11 x64

[Download the portable ZIP](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.1.0/Tinymand-0.1.0-Windows-x64.zip) and extract the entire folder. Launch **Tinymand.exe**, then click the tray star or press **Ctrl + Alt + T**. The app includes its runtime and has a Simplified Chinese interface. This build is unsigned. Verify the ZIP checksum and keep system protections enabled.

This repository hosts Windows binaries and documentation. The automatically generated “Source code” archives contain the contents of this distribution repository. Use the Windows ZIP listed above.

[反馈问题 / Report an issue](https://github.com/xravitycapital/Tinymand-Windows-Releases/issues/new)

