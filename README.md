<p align="center">
  <img src="images/icon.png" width="80" alt="晴屿清单图标">
</p>

<h1 align="center">晴屿清单</h1>

<p align="center">在电脑上用悬浮窗看倒计时，把手机横过来当一座桌钟。</p>
<p align="center">任务清单 · 番茄专注 · 沉浸时钟 · 习惯打卡</p>

## 下载

点击下表中对应的文件即可下载。Windows 用户选一种方式就够了。

| 设备 | 下载 | 使用说明 |
| --- | --- | --- |
| Windows 10 / 11 · 64 位 | **[桌面安装版 MSI 1.0.1](https://github.com/pauli589/Qingyu/releases/download/v1.0.1/Qingyu-1.0.1-Windows-x64.msi)** · 1.11 MB | [安装和悬浮计时](docs/windows.md) |
| Windows 10 / 11 · 64 位 | **[桌面免安装版 EXE 1.0.1](https://github.com/pauli589/Qingyu/releases/download/v1.0.1/Qingyu-1.0.1-Windows-x64-Portable.exe)** · 1.50 MB | [直接运行和数据位置](docs/windows.md) |
| Android 8.0 及以上 | **[安卓安装包 APK 1.0.0](https://github.com/pauli589/Qingyu/releases/download/v1.0.0/Qingyu-1.0.0-Android.apk)** · 633 KB | [全屏时钟和画中画](docs/android.md) |

[桌面版更新说明](https://github.com/pauli589/Qingyu/releases/tag/v1.0.1) · [Windows 校验值](https://github.com/pauli589/Qingyu/releases/download/v1.0.1/SHA256SUMS.txt) · [安卓校验值](https://github.com/pauli589/Qingyu/releases/download/v1.0.0/SHA256SUMS.txt) · [第一次使用](docs/getting-started.md)

安卓 APK 已签名。Windows 版需要 WebView2，尚未做代码签名，系统可能显示“未知发布者”。

## 在电脑上专注做一件事

**Windows 1.0.1 新增长休息间隔设置。** 在「设置 → 专注 → 长休息间隔」填入 1 到 99 之间的整数，再点「保存设置」。默认每完成 4 次专注安排一次长休息。也可以[查看设置示例](docs/windows.md#长休息间隔)。

打开「番茄专注」，点时间数字，输入 **1 到 180 分钟**。选好铃声后点「保存并开始」，倒计时就会悬浮在其他普通窗口上方。可以直接在小窗里暂停、继续或修改时长。

<p align="center">
  <img src="images/timer.png" width="294" alt="Windows 置顶悬浮窗，计时 37 分钟">
  &nbsp;&nbsp;
  <img src="images/compact.png" width="194" alt="精简悬浮窗">
</p>

## 把手机放在桌上

点底栏正中的「时钟」，横放手机，约 4 秒后操作栏会自动隐藏。轻触屏幕唤出按钮，左右滑动可在时钟、专注、倒计时和秒表之间切换。需要在其他应用里看时间时，点右下角打开画中画。

![安卓横屏翻页时钟，夜航主题](images/clock.png)

## 安排今天的任务

在输入框试试 `明天下午三点 开会 #工作 p1`。确认识别出的日期、时间、清单和优先级，再保存任务。也可以从任务菜单直接开始专注，结束后到统计页查看用时。

![Windows 今日清单、月历和番茄专注面板](images/windows.png)

| 想做的事 | 在哪里操作 |
| --- | --- |
| 安排本周日程 | 在「日历」查看任务，给重要事项设提醒或重复周期 |
| 区分轻重缓急 | 在「四象限」按重要性和紧急程度整理 |
| 记录阅读和运动 | 在「习惯打卡」设每周目标，按日期打卡或补记 |
| 查看完成情况 | 在「数据统计」回顾已完成的任务与专注时长 |
| 调整提示音 | 在「设置 → 通用」选择风铃、清泉或叮咚，调整音量并试听 |

## 数据与备份

晴屿清单无需注册，可以离线使用。手机和电脑分别在本机保存数据，暂不自动同步。换设备时，可以从「设置 → 数据与备份」导出 JSON 文件，再在另一台设备导入。

**导入会覆盖接收设备上已有的数据。** 请先备份两端，尤其是卸载或换机之前。[查看迁移步骤和常见问题](docs/getting-started.md)

本仓库用于发布安装包和使用文档。GitHub 自动生成的 “Source code” 压缩包仅包含这里的说明和配图，应用源码暂未公开。
