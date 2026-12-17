[返回首页](../README.md) · [清单与备份](getting-started.md) · [安卓指南](android.md)

# Windows 使用指南

## 选一个版本

|  | [安装版 MSI](https://github.com/pauli589/Qingyu/releases/download/v1.0.0/Qingyu-1.0.0-Windows-x64.msi) | [免安装版 EXE](https://github.com/pauli589/Qingyu/releases/download/v1.0.0/Qingyu-1.0.0-Windows-x64-Portable.exe) |
| --- | --- | --- |
| 如何使用 | 双击 MSI，按向导安装到当前用户 | 把 EXE 放在固定文件夹，双击启动 |
| 下次从哪里打开 | 桌面或开始菜单的「晴屿清单」 | 双击该文件，也可自行建快捷方式 |
| 如何移除 | 在 Windows 已安装应用中卸载 | 先从托盘退出，再删除 EXE |

两个版本功能相同，在同一 Windows 用户下共用本机数据。只复制 EXE 不会带走个人任务。更换版本或移除应用前，建议先导出一份备份。

请使用 64 位 Windows 10 或 11，需具备 .NET Framework 4.8 和 Microsoft Edge WebView2 运行时。如果启动时提示缺少 WebView2，可从 [微软 WebView2 页面](https://developer.microsoft.com/zh-cn/microsoft-edge/webview2/) 获取常青版运行时。

Windows 文件尚未做代码签名。遇到“未知发布者”提示，请核对下载来源和 [SHA-256 校验值](https://github.com/pauli589/Qingyu/releases/download/v1.0.0/SHA256SUMS.txt)。若文件与校验值不符，请勿运行。

## 第一次用置顶计时

1. 点击首页右侧「番茄专注」里的时间数字。窗口较窄时，可以从顶部进入「番茄专注」。
2. 输入整分钟数，范围为 **1 到 180**。想先试一下，可以输入 1，点「试听」后再点「保存并开始」。
3. 切到其他软件，拖动小窗到合适的位置。到点会播放提示音，完整结束的专注会计入统计。

<p align="center">
  <img src="../images/duration.png" width="318" alt="自定义专注时长对话框">
</p>

### 小窗里的按钮

| 普通模式 | 精简模式 |
| --- | --- |
| ![普通悬浮窗](../images/timer.png) | ![精简悬浮窗](../images/compact.png) |

- 点左侧圆形按钮暂停或继续，点时间数字修改时长。
- 点右上角的大小切换按钮可收成精简模式。点 × 只隐藏小窗，计时仍然继续。
- 想找回小窗，在专注页点「悬浮窗」，或右击系统托盘中的晴屿图标。
- 按默认设置，关闭主窗口会最小化到托盘。要彻底退出，请在托盘菜单中选择退出。

## 结束后休息，还是继续专注

默认会在一轮专注后准备休息计时，点播放键开始。想直接进入下一轮，可以在悬浮窗右键菜单中跳过休息，或在「设置 → 专注」关闭「专注结束后切换到休息计时」。这里也可以修改专注、短休息和长休息的默认时长。

## 为什么没有响铃

先到「设置 → 通用」打开任务提醒和计时结束提示音，选好声音并试听。专注页中的细雨、海浪、白噪音属于背景音，可以单独关闭。

计时提醒需要电脑保持唤醒，并让应用在前台或托盘中运行。电脑睡眠、关机或程序完全退出期间无法准时响铃。全屏独占应用或其他置顶窗口也可能挡住悬浮窗。

## 本地数据

左下角「本地数据与备份」可导出任务与专注记录。当前数据文件位于 `%LOCALAPPDATA%\QingYuPlanner\planner.json`，同目录的 `planner.previous.json` 是上一次保存的副本。迁移设备请使用应用里的 [导出和导入](getting-started.md)。
