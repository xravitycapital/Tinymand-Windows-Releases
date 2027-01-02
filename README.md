# 小令 Tinymand for Windows

从系统托盘启动常用脚本、应用和本地服务。支持多个工作空间、按键排序、顺序工作流、结果定位、配置备份和脚本迁移修复。

**[下载 Windows 11 x64 便携版 0.5.0 · 76.9 MB](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.5.0/Tinymand-0.5.0-Windows-x64.zip)** · [校验文件](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.5.0/SHA256.txt) · [产品主页](https://xravity.xyz/tinymand/#windows) · [Mac 版](https://xravity.xyz/tinymand/#install)

**[Mac 和 Windows 共同讨论区 · Community for Mac & Windows](https://github.com/xravitycapital/Tinymand/discussions)**<br>
分享你用 AI 做的小工具，或说说你想省下哪一步。提问时请注明 Mac 或 Windows。<br>
Share a tool you built with AI, ask for help, or tell us what you'd like to automate. Please mention your platform.

## 0.5.0 · 新手引导与批量整理 / Setup and cleanup

第一次使用，在托盘星芒点「试用示例（无需 AI）」→「确认并保留按键」→「试运行」。示例统计三行文字，结果应为 3。

- 选择「设置 AI」，连接已登录的 Codex CLI、Claude Code、本地模型或 API。发送前可预览，服务商可能收费。生成的工具自动导入待审核，运行需要单独操作。也可继续复制提示词。
- 在管理中心搜索后点「多选」。可批量加入常用、移出常用、仅移除登记并立即撤销，或核对路径后将脚本移到系统回收站。清理文件前请备份需要保留的脚本。
- 按工具名称或编号查找运行历史，可以只看失败记录。试运行使用当前用户权限。请使用样例或副本，发布前检查公开内容。

Try the offline example, then use **Set up AI** to connect a signed-in assistant, a local model or an API. Review outbound requests and check imported scripts before testing them. Third-party fees may apply. In the library choose **Select** to pin, unpin or remove several tools. Removing entries keeps files and offers immediate undo. Moving scripts to the Recycle Bin changes real files.

[连接指南 · Setup](https://github.com/xravitycapital/Tinymand/blob/v1.6.0/Docs/Connect.md) · [批量整理 · Cleanup](https://github.com/xravitycapital/Tinymand/blob/v1.6.0/Docs/Cleanup.md) · [制作与分享 · Make and share](https://github.com/xravitycapital/Tinymand/blob/v1.6.0/Docs/Make.md)

[制作界面](maker-zh-Hans.png) · [Make a tool](maker-en.png)

## 上次运行与结果 / Last run and output

按键显示上次运行时间和成败。已配置结果文件时，还会显示「本次生成」「本次更新」或「文件未更新」。管理中心和运行历史可核对运行编号、文件名和文件修改时间。同名文件后来被覆盖，旧记录会标为「文件已变」。旧记录缺少依据时不会补造。升级前请退出旧版并备份配置和脚本。

Each key shows the last run time and outcome separately from the output file. History includes a run ID and observed modification time. If another run replaces the same file, the old entry no longer opens it. Automatic verification uses metadata only. [How to read the labels](https://github.com/xravitycapital/Tinymand/blob/v1.6.0/Docs/RunResults.md)

[中文界面](pad-zh-Hans.png) · [English interface](pad-en.png)

## Windows 下载与签名说明 · Download and signing

**目前可免费下载的是 ZIP 便携版，其中的程序未签名。** 我们正在准备 Microsoft Store 版，计划使用[微软提供的免费 MSIX 签名](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)。商店版尚未上架。审核通过后，微软的签名只适用于商店分发的包，官网与 GitHub 的直接下载不包含该签名。

- Windows SmartScreen 可能提示“未知发布者”。请核对官网和本页的 ZIP SHA-256。校验值相同仅表示文件一致，不能证明程序安全。
- 如 Microsoft Defender 检测到威胁或隔离文件，请停止运行并查看[保护历史记录](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app)。请保留系统防护，不要添加排除项。若有疑问，可在本仓库反馈版本号和脱敏后的提示原文。

**The free portable ZIP contains an unsigned app.** A Microsoft Store edition is in preparation and is not yet available. If certified, Microsoft will sign the Store MSIX at no charge. That signature will not cover ZIP downloads from this site or GitHub. SmartScreen may flag an unknown publisher. Check the source and SHA-256. If Defender detects or quarantines a threat, stop and check Protection History. Keep system protections enabled.

## 发现 AI 工具 · Find AI tools

在首次引导或管理中心选择「发现 AI 工具」，勾选 Codex、Claude Code、DeepSeek Harness、Cursor 或 OpenCode 的本机项目目录，查找 `.bat`、`.cmd` 和 `.ps1`。可以只扫描一次，也可以持续监控新脚本。发现脚本不会自动授权或运行。

对话来源匹配默认关闭。主动勾选并再次确认后，小令才会在本机读取支持的记录，按路径匹配工具。关闭后清除自动匹配结果，保留手动关联。匹配结果仅供参考，打开脚本前请核对内容和依赖。

Choose **Find AI tools** during setup or in the management window. Scan selected local project folders once or watch for new scripts. Discovery never approves or runs a script. Matching scripts to local chat records is off by default and requires a second confirmation. Turning it off clears automatic matches and preserves manual links.

## 找不到托盘星芒？ · Finding the tray icon

先展开任务栏的隐藏图标。也可以按 **Ctrl + Alt + T** 或再次打开同一份 `Tinymand.exe` 唤回窗口。在设置中可「修复托盘图标」，或开启「在任务栏保留管理中心」。

Check the taskbar’s hidden icons, press **Ctrl + Alt + T**, or reopen the same `Tinymand.exe` to bring back the window. In Settings, choose **Restore tray icon** or **Keep the library on the taskbar**.

## 34 种界面语言 · 34 interface options

默认跟随系统语言。首次启动点 **Language**，或右键点击托盘星芒 → **Language**，也可在设置中切换。切换不会改写工具名称、脚本、历史或确认记录。新增翻译使用了机器辅助，部分提示会回退到英文。

The interface follows Windows by default. Choose **Language** during setup, in Settings or from the tray context menu. Switching languages preserves your tools, scripts, history and approvals. New translations are machine-assisted. Some messages fall back to English.

简体中文 · 繁體中文 · English · العربية · Български · Català · Čeština · Dansk · Deutsch · Ελληνικά · Español · Suomi · Français · עברית · हिन्दी · Magyar · Bahasa Indonesia · Italiano · 日本語 · 한국어 · Bahasa Melayu · Norsk bokmål · Nederlands · Polski · Português (Brasil) · Português (Portugal) · Română · Русский · Slovenčina · Svenska · ไทย · Türkçe · Українська · Tiếng Việt

## 快速上手

升级先退出旧版，再把新 ZIP 解压到一个单独文件夹。

1. 下载 `Tinymand-0.5.0-Windows-x64.zip`，右键选择「全部解压」。程序自带运行库，请保留同目录的文件。
2. 双击 `Tinymand.exe`，选择项目文件夹，或添加单个工具。支持 `.bat`、`.cmd`、`.ps1`。PowerShell 遵循本机执行策略。
3. 点击系统托盘中的星芒，或按 **Ctrl + Alt + T** 打开遥控器。先核对文件，确认后再点一次才运行。右键点击星芒可打开管理中心或退出。

脚本以当前账号的权限执行，只运行来源可信、内容和依赖已经核实的工具。资料库保存在 `%LOCALAPPDATA%\Tinymand`。配置备份不含脚本，升级前请单独保存脚本文件。

ZIP 的 SHA-256 为 `6b82309ae4702a8cb9694dac6fa06e9d72aaf9043cd94d6e27640b2e8242a202`。可在下载目录中用 PowerShell 核对。

```powershell
Get-FileHash .\Tinymand-0.5.0-Windows-x64.zip -Algorithm SHA256
```

## Windows 11 x64

Quit the previous version before upgrading.

[Download the portable ZIP](https://github.com/xravitycapital/Tinymand-Windows-Releases/releases/download/v0.5.0/Tinymand-0.5.0-Windows-x64.zip) and extract the entire folder. Launch **Tinymand.exe**, then click the tray star or press **Ctrl + Alt + T**. The app includes its runtime.

This repository hosts Windows binaries and documentation. The automatically generated “Source code” archives contain the contents of this distribution repository. Use the Windows ZIP listed above.

[反馈问题 / Report an issue](https://github.com/xravitycapital/Tinymand-Windows-Releases/issues/new)

