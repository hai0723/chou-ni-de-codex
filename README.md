# 抽你的codex

Codex 还在思考？点一下它，让它也感受一下时间的流逝。

![催更机器人挨抽时的反应](preview.png)

**实际提速 0%。** 这是一个非官方的 Windows 桌面小玩具。机器人趴在 Codex 窗口角落，平时只有它和电脑。点一下，鞭子才出现，伴随音效和一句嘴硬的回复。

## 1.4.2 更新

将浮窗和自启动监听器的单实例标识改为通用名称，保留 1.4.1 的卡死修复。现在浮窗重新显示时会主动刷新，超过 350 毫秒没收到新帧也会尝试恢复。

已有用户请先右键关闭旧浮窗，解压新版到原项目目录，再运行下方的准备脚本。通过 Codex 插件安装的用户还需重新运行 `codex plugin add whip@whip-local`。

## 先抽一下

[下载 1.4.2 完整源码包](./chou-ni-de-codex.zip?raw=true) 并解压，双击 [催更鞭.html](催更鞭.html) 就能玩独立网页版。网页版保留了漫画背景和连击计数，无需安装插件。

## 在 Codex 窗口里玩

需要 Windows x64、Windows PowerShell 5.1、Edge WebView2 运行时和正在运行的 Codex 桌面客户端。在完整源码包解压后的根目录打开 PowerShell，运行

~~~powershell
.\prepare.ps1
.\plugins\whip\start.ps1
~~~

第一次准备会从 NuGet 下载指定版本的 WebView2 SDK 并核对 SHA-256。以后只需运行第二条命令。

| 操作 | 效果 |
| --- | --- |
| 点脸或电脑 | 抽一下 |
| 按住电脑甩动后松手 | 加重这一鞭 |
| 拖动脸部 | 移动机器人 |
| 拖动轮廓边缘 | 等比例缩放，自动记住尺寸 |
| 右键 | 静音、选择尺寸、归位或关闭 |

## 可选安装为本地插件

先运行上面的准备脚本。需要支持插件管理的 Codex CLI，在完整源码包解压后的根目录运行

~~~powershell
codex plugin marketplace add .
codex plugin add whip@whip-local
~~~

安装后可在新对话中说「打开催更鞭」。安装本身不会修改 Windows 启动项。

想随 Codex 启动，可以在安装后运行 ` .\autostart.ps1 `。脚本每三秒检查一次 Codex 窗口，按 Ctrl+C 停止监听。手动关闭机器人后，同一个窗口不会反复弹出。若要卸载，先关闭浮窗和监听器，再运行 `codex plugin remove whip@whip-local`。

浮窗通过 Windows 窗口句柄跟随 Codex，不读取聊天内容，也不会修改模型的任务或速度。
