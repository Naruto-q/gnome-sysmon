# sysmon —— GNOME 网速 / CPU / 内存 悬浮窗

在 GNOME 桌面顶栏或可拖拽悬浮窗里显示 **CPU 占用、内存占用、实时下载/上传网速**，
外加 **当地气温**（主源中国天气网，备用源 wttr.in）。带完整图形设置界面。

当前版本：**v6**（`metadata.json` 里 `version: 6`）。仓库里只保留这一版，目录结构：

```
sysmon/
├── README.md
├── LICENSE             # MIT
├── install.sh          # 安装 / 状态 / 卸载
└── sysmon@local/       # 扩展源码（目录名 = 扩展 UUID）
    ├── extension.js
    ├── prefs.js
    ├── metadata.json
    └── schemas/
```

---

## 一、系统要求

| 项目 | 要求 | 说明 |
|---|---|---|
| 桌面环境 | **GNOME** | 这是 GNOME Shell 扩展，KDE / XFCE / Cinnamon / Unity 一律不能用 |
| GNOME Shell 版本 | **45 – 51** | 写在 `metadata.json` 的 `shell-version` 里 |
| 会话类型 | Wayland 或 X11 均可 | 两种都测过 |
| 架构 | x86_64 / arm64 均可 | 无编译步骤，纯 JS 扩展 |
| 权限 | **普通用户** | 全程不需要 root / sudo |
| 磁盘 | 约 1 MB | — |
| 网络 | 仅天气功能需要 | 详见下方「关于联网」 |

**唯一硬性条件是 GNOME 桌面 + Shell 45 及以上**，其他都不挑。

## 二、安装前需要的东西

### 1. 必须存在的命令（系统自带，无需安装）

脚本运行前会检查，缺哪个会明确报 `缺少命令 xxx`：

| 命令 | 用途 | 属于哪个包 |
|---|---|---|
| `bash` | 跑安装脚本 | bash |
| `gsettings` | 读写 `org.gnome.shell` 的启用列表 | libglib2.0-bin |
| `glib-compile-schemas` | 编译 `schemas/` 下的 GSettings | libglib2.0-bin |
| `python3` | 安全地改写启用列表（不破坏原有条目） | python3 |

### 2. 可选命令（缺了不影响安装）

| 命令 | 用途 |
|---|---|
| `gnome-extensions` | 仅 `--status` 查运行时状态时用到 |

### 3. 运行时依赖：**零安装**

扩展 `import` 的 `Gio`、`GLib`、`Clutter`、`St`、`Soup`(libsoup 3)，
以及设置界面的 `Adw`、`Gtk 4` —— **全部由 GNOME Shell 运行时自带**。

> 不需要 `apt install` 任何东西，不需要 pip、npm、meson、gcc，也不需要 `curl`。
> 天气请求走 Shell 内置的 Soup HTTP 会话；CPU / 内存 / 网速直接读
> `/proc/stat`、`/proc/meminfo`、`/proc/net/dev`。

一条命令自查环境是否齐备：

```bash
for c in bash gsettings glib-compile-schemas python3; do
  printf '%-22s' "$c"; command -v $c || echo 缺失
done
gnome-shell --version
```

### 4. 一个容易漏的前置开关

用户扩展总开关必须是开的：

```bash
gsettings get org.gnome.shell.disable-user-extensions   # 必须是 false
```

若为 `true`，执行 `gsettings set org.gnome.shell.disable-user-extensions false`。

### 5. 关于联网

- **CPU / 内存 / 网速三项完全离线工作**，断网也正常显示。
- **只有天气需要联网**，两个数据源，主源挂了自动切备用：

| 顺序 | 数据源 | 说明 |
|---|---|---|
| 主 | 中国天气网 `d1.weather.com.cn` + `toy1.weather.com.cn/search` | 中国气象局官方观测数据，免 key，中文天气描述；城市名先换成 9 位城市编码并缓存 |
| 备 | `https://wttr.in` | 境外站点，主源失败时退回 |

两个都连不上时只有天气不显示，其余指标不受影响。
默认城市是 `Rizhao`（日照），可在设置里改成中文名如 `青岛`。

---

## 三、安装

### 方式一：git clone（推荐）

```bash
git clone https://github.com/Naruto-q/gnome-sysmon.git ~/soft/sysmon
bash ~/soft/sysmon/install.sh
# 然后注销并重新登录
```

### 方式二：拷目录

```bash
# 1. 把整个 sysmon 目录拷到目标机器（U 盘 / 网盘 / NAS / scp 都行）
#    注意：install.sh 和 sysmon@local/ 必须保持在同一目录
# 2. 安装
bash install.sh
# 3. 注销并重新登录（必须）
```

为什么必须重登：GNOME 45+ 在 Wayland 下只在会话启动时扫描扩展目录，
且 ESM 模块有缓存，`disable`/`enable` 不会重新加载已加载的代码。

### 验证

```bash
bash install.sh --status
```

期望输出三行都是正向：

```
  文件：已安装  (/home/<你>/.local/share/gnome-shell/extensions/sysmon@local)
  启用列表：已启用
  运行时：shell 已识别
```

若「运行时」显示未识别，说明还没注销重登。

### 可选：打包成单文件迁移

```bash
tar czf sysmon.tar.gz --exclude='*.bak*' install.sh README.md sysmon@local
```

---

## 四、使用与设置

- **两种显示方式可各自开关**：桌面可拖拽悬浮窗（默认开）、顶栏一行文字（默认关）。
- 悬浮窗按住左键拖动即可挪位，位置自动记住；设置里有「重置位置」回到右上角。
- 设置入口：扩展管理器里点 **System Monitor** 的齿轮，或命令行：

```bash
gnome-extensions prefs sysmon@local
```

设置界面四页：

| 页 | 可调项 |
|---|---|
| 显示 | 悬浮窗开关、顶栏标签开关 |
| 外观 | 背景不透明度（10–100%）、重置位置 |
| 采样 | CPU/内存刷新间隔（秒，1–60）、网速刷新间隔（毫秒，默认 2500）、K/M 单位分界 |
| 天气 | 天气开关、城市（**中文或拼音**，默认 `Rizhao`）、刷新间隔（分钟，默认 60）、立即刷新 |

天气在休眠唤醒后会自动刷新，请求失败会自动重试。

---

## 五、卸载

```bash
bash install.sh --uninstall
# 再注销重登，组件即消失
```

等价于删除 `~/.local/share/gnome-shell/extensions/sysmon@local/`
并把它从 `org.gnome.shell enabled-extensions` 里移除。

---

## 六、许可证

[MIT](LICENSE)。随意使用、修改、再分发，保留版权声明即可。

---

## 七、开发说明

本项目在开发过程中借助 AI（DeepSeek）辅助编写与调试部分代码，
所有代码均经人工审阅并在实机（GNOME Shell 50.1 / Wayland）验证后发布。
