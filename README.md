# sysmon

Linux（GNOME 桌面）系统监控悬浮窗：CPU、内存、实时上下行网速，外加当地气温。

![license](https://img.shields.io/badge/license-MIT-blue)
![GNOME%20Shell](https://img.shields.io/badge/GNOME%20Shell-45%20--%2051-4a86cf)

## 特性

- **悬浮窗**：桌面可拖拽，显示 CPU / 内存 / ↓下载 / ↑上传 / 气温，位置和背景透明度可调
- **顶栏标签**：两行三列网格（↑↓ | 网速 | CPU·内存），最左侧可再追加一列天气，
  天气字号默认跟随主题（与顶栏时钟同大），面板字号 8–18px、天气字号 0–24px 均可调，
  与悬浮窗各自独立开关
- **天气**：主源中国天气网（中文描述 + 图标），失败时自动退回 wttr.in；
  悬浮窗和顶栏可分别开关
- **零依赖**：纯 JS 扩展，只用 GNOME Shell 自带库，不安装任何软件包
- **设置界面**：显示 / 外观 / 采样 / 天气四页，改完即时生效

## 要求

| | |
|---|---|
| 桌面环境 | **GNOME**（KDE / XFCE / Cinnamon 等不适用） |
| GNOME Shell | **45 – 51** |
| 会话类型 | Wayland 或 X11 均可 |
| 权限 | 普通用户，全程不需要 sudo |

安装脚本只用到 `gsettings`、`glib-compile-schemas`、`python3`，三者均随系统自带，
缺失时会明确提示 `缺少命令 xxx`。

## 安装

```bash
git clone https://github.com/Naruto-q/gnome-sysmon.git
bash gnome-sysmon/install.sh
```

**装完必须注销重新登录** —— GNOME 45+ 不会热重载扩展代码。

确认安装状态：

```bash
bash gnome-sysmon/install.sh --status
```

三行都应是正向结果：`文件：已安装`、`启用列表：已启用`、`运行时：shell 已识别`。
若最后一行显示未识别，说明还没注销重登。

## 使用

- 悬浮窗按住左键拖动即可挪位，位置自动记住
- 打开设置：在扩展管理器里点 **System Monitor** 的齿轮，或执行
  `gnome-extensions prefs sysmon@local`
- 天气城市支持中文（如 `青岛`）或拼音（如 `Qingdao`）

## 卸载

```bash
bash gnome-sysmon/install.sh --uninstall
```

再注销重登，组件即消失。

## 说明

- CPU / 内存 / 网速直接读本地 `/proc`，**完全离线**；只有天气需要联网，
  两个源都连不上时仅天气不显示，其余指标不受影响
- 天气请求失败会自动重试，休眠唤醒后自动刷新

## License

[MIT](LICENSE)

开发过程中有 AI（DeepSeek）辅助编写，所有代码均经人工审阅并在
GNOME Shell 50.1 / Wayland 实机验证。
