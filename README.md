[README.md](https://github.com/user-attachments/files/37011993/README.md)
[README.md](https://github.com/user-attachments/files/37007789/README.md)
<div align="center">

# ETS2 3D Highway Lyrics · 欧卡2 3D 公路悬浮歌词 Mod

**把网易云歌词，真正“种”在《欧洲卡车模拟2》的 3D 高速公路上。**

*A native DirectX 11 plugin for Euro Truck Simulator 2 (1.62) that plants live NetEase Cloud Music lyrics into true 3D world space — drive past them like roadside trees and highway gantries.*

[![ETS2](https://img.shields.io/badge/ETS2-1.62_DX11-2b7a78?style=flat-square)](#安装与使用)
[![Platform](https://img.shields.io/badge/Windows-10%2F11_x64-1f6feb?style=flat-square)](#安装与使用)
[![Native](https://img.shields.io/badge/Runtime-Zero_Dependency_C%2B%2B17-6f42c1?style=flat-square)](#构建源码)
[![License](https://img.shields.io/badge/License-MIT-3fb950?style=flat-square)](#开源致谢与协议)

</div>

---

## 这是什么？

这不是贴在屏幕上的 2D 桌面歌词，而是**真正内置于欧卡2 DX11 渲染管线的 3D 世界坐标歌词 Mod**：
<div align="center">

# ETS2 3D Highway Lyrics · 欧卡2 3D 公路悬浮歌词 Mod

**把网易云歌词，真正“种”在《欧洲卡车模拟2》的 3D 高速公路上。**

*A native DirectX 11 plugin for Euro Truck Simulator 2 (1.62) that plants live NetEase Cloud Music lyrics into true 3D world space — drive past them like roadside trees and highway gantries.*

[![ETS2](https://img.shields.io/badge/ETS2-1.62_DX11-2b7a78?style=flat-square)](#安装与使用)
[![Platform](https://img.shields.io/badge/Windows-10%2F11_x64-1f6feb?style=flat-square)](#安装与使用)
[![Native](https://img.shields.io/badge/Runtime-Zero_Dependency_C%2B%2B17-6f42c1?style=flat-square)](#构建源码)
[![License](https://img.shields.io/badge/License-MIT-3fb950?style=flat-square)](#开源致谢与协议)

</div>

---

## 这是什么？

这不是贴在屏幕上的 2D 桌面歌词，而是**真正内置于欧卡2 DX11 渲染管线的 3D 世界坐标歌词 Mod**：

- **世界坐标原地冻结**：每句歌词生成后永久钉死在前方公路的 3D 空间原地——踩油门迎面放大、贴着车窗呼啸掠过甩在身后，过弯按道路曲率贴合弯道，停车悬停在半空等你。
- **多元 3D 空间构图**：默认自动混搭 4 种 3D 姿态——左/右路侧纵深透视墙、远处天空横正巨幕、电影感横斜飘带，同时智能识别第一人称（贴合挡风玻璃不挡遮阳板）与第三人称（近身环绕卡车、贴着挂车滑过车尾）。
- **GPU 电影级逐字动效**：32 段柔性 3D 网格硬件渲染——入场逐字波浪弹起、演唱中逐字 3D 跃起 + 流动极光扫光彗星拖尾、退场逐字随风升空光雾消散。
- **零外部依赖、开箱即用**：纯 C++17 单文件原生 DLL 插件，**无需安装 Python、无需外部窗口、全屏与录屏直出**；自动识别网易云音乐 PC 版（无需额外配置），自动拉取 LRC/YRC 原词与中文翻译。

---

## 快速安装（30 秒搞定）

> ⚠️ **注意**：本 Mod 是原生 DX11 插件，**不是**传统的 `.scs` 资源包，请勿放进 `Documents\Euro Truck Simulator 2\mod`。

1. 前往本仓库右侧 [**Releases**](../../releases/latest) 下载 `ETS2-3D-Highway-Lyrics-v1.6.zip` 并解压。
2. **方法一（推荐）**：直接双击运行 **`一键安装.bat`**（自动查找 Steam 欧卡2 目录并安装；如未找到，把游戏根目录拖进窗口回车即可）。
3. **方法二（手动）**：将压缩包里的 `bin` 文件夹覆盖复制到游戏根目录，确保以下文件位于：
   ```text
   Euro Truck Simulator 2\bin\win_x64\plugins\
   ├── ets2_3d_lyrics.dll   # 核心原生 DX11 3D 歌词插件
   ├── ets2_3d_lyrics.ini   # 可自定义配置文件
   └── ets2la_plugin.dll    # ETS2 1.62 真实主相机共享内存插件
   ```
4. 打开网易云音乐放歌，再启动《欧洲卡车模拟2》（DirectX 11 模式），首次弹窗提示「检测到使用高阶 SDK」点 **确定** 即可上路！

**卸载**：双击 `一键卸载.bat` 或删除 `plugins\` 下的上述 3 个文件。

---

## 游戏内快捷键（仅游戏前台响应）

| 快捷键 | 功能 |
| --- | --- |
| `F8` | 开启 / 隐藏 3D 歌词 |
| `F9` | 切换模式：`多元纵深墙（默认）` / `高速龙门架` / `正对路侧交替` |
| `F10` | 在前方 `20m / 40m / 70m` 放置 3 个 3D 空间校准十字架 |
| `Alt + ↑ / ↓` | 微调悬浮高度（`±0.5m`） |
| `Alt + PageUp / PageDown` | 拉远 / 拉近种植距离倍率（`0.5x ~ 2.0x`） |
| `Alt + ← / →` | 微调歌词时间轴（`±500ms`） |
| `Shift + Alt + ← / →` | 大步快退 / 快进歌词时间轴（`±5s`，半路放歌秒对齐） |
| `Alt + M` | 立刻在车前方刷一句测试歌词（不开音乐也能预览完整动效） |
| `Alt + V` | 切换视角识别模式（`自动识别` / `锁定第一人称` / `锁定第三人称`） |

---

## 自定义配置（`ets2_3d_lyrics.ini`）

使用记事本编辑 `bin\win_x64\plugins\ets2_3d_lyrics.ini`：

```ini
[settings]
mode=corridor             ; corridor (默认多元纵深墙) / gantry (龙门架) / roadside (正对路侧)
height_offset=0.0         ; 悬浮高度偏移(米)
distance_scale=1.0        ; 种植距离倍率(0.5 ~ 2.0)
view_mode=auto            ; 视角识别: auto / first / third (游戏内可按 Alt+V 切换)
show_translation=1        ; 是否显示中文翻译 (1=显示, 0=关闭)
online_lyrics=1           ; 自动在线拉取网易云歌词 (1=开启, 0=仅本地)
font_name=Microsoft YaHei UI
glow_hex=71ebff
lookahead_ms=2500
```

- **本地歌词优先**：可将 `.lrc` / `.yrc` 放入 `plugins\ets2_3d_lyrics_data\lyrics\` 优先加载。
- **半路切歌说明**：原版网易云 3.x PC 端不向系统汇报当前秒数，半路播放时歌词默认从 0s 计时；正常切歌可自动对齐，或用 `Shift + Alt + ←/→` 快速对齐进度。

---

## 重要说明

- **仅限单机模式**：本插件包含 DX11 画面绘制 Hook，请勿带入 TruckersMP 等联机环境（联机前运行 `一键卸载.bat` 或移走插件即可）。
- **游戏版本**：当前内置的 `ets2la_plugin.dll` 适配 **ETS2 1.62（DX11）**；后续游戏大版本更新时替换对应版本的 `ets2la_plugin.dll` 即可。

---

## 构建源码

- 编译器：`llvm-mingw`（Clang C++17 UCRT x86_64，静态链接 C/C++/winpthread 运行库，零外部依赖）
- 一键编译 DLL：
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\native\build_dll.ps1
  ```
- 一键打包发布包：
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\package_release.ps1
  ```

---

## 开源致谢与协议

本项目核心代码以 **MIT License** 开源，以下优秀开源项目为本 Mod 提供了关键基础或灵感：

- [ETS2LA / plugin](https://github.com/ETS2LA/ETS2LA) — 提供 ETS2 1.62 真实主相机共享内存接口（`ets2la_plugin.dll`）
- [MinHook](https://github.com/TsudaKageyu/minhook) — 轻量级 x64 API Hook 库（BSD-2-Clause）
- [nlohmann/json](https://github.com/nlohmann/json) — C++ JSON 解析库（MIT）
- [MuoniumPlayer](https://github.com/zihe114514/MuoniumPlayer-multiversion) — 3D 空间歌词视觉与歌词匹配打分思路参考（Apache-2.0）

- **世界坐标原地冻结**：每句歌词生成后永久钉死在前方公路的 3D 空间原地——踩油门迎面放大、贴着车窗呼啸掠过甩在身后，过弯按道路曲率贴合弯道，停车悬停在半空等你。
- **多元 3D 空间构图**：默认自动混搭 4 种 3D 姿态——左/右路侧纵深透视墙、远处天空横正巨幕、电影感横斜飘带，同时智能识别第一人称（贴合挡风玻璃不挡遮阳板）与第三人称（近身环绕卡车、贴着挂车滑过车尾）。
- **GPU 电影级逐字动效**：32 段柔性 3D 网格硬件渲染——入场逐字波浪弹起、演唱中逐字 3D 跃起 + 流动极光扫光彗星拖尾、退场逐字随风升空光雾消散。
- **零外部依赖、开箱即用**：纯 C++17 单文件原生 DLL 插件，**无需安装 Python、无需外部窗口、全屏与录屏直出**；自动识别网易云音乐 PC 版（无需额外配置），自动拉取 LRC/YRC 原词与中文翻译。

---

## 快速安装（30 秒搞定）

> ⚠️ **注意**：本 Mod 是原生 DX11 插件，**不是**传统的 `.scs` 资源包，请勿放进 `Documents\Euro Truck Simulator 2\mod`。

1. 前往本仓库右侧 [**Releases**](../../releases/latest) 下载 `ETS2-3D-Highway-Lyrics-v1.6.zip` 并解压。
2. **方法一（推荐）**：直接双击运行 **`一键安装.bat`**（自动查找 Steam 欧卡2 目录并安装；如未找到，把游戏根目录拖进窗口回车即可）。
3. **方法二（手动）**：将压缩包里的 `bin` 文件夹覆盖复制到游戏根目录，确保以下文件位于：
   ```text
   Euro Truck Simulator 2\bin\win_x64\plugins\
   ├── ets2_3d_lyrics.dll   # 核心原生 DX11 3D 歌词插件
   ├── ets2_3d_lyrics.ini   # 可自定义配置文件
   └── ets2la_plugin.dll    # ETS2 1.62 真实主相机共享内存插件
   ```
4. 打开网易云音乐放歌，再启动《欧洲卡车模拟2》（DirectX 11 模式），首次弹窗提示「检测到使用高阶 SDK」点 **确定** 即可上路！

**卸载**：双击 `一键卸载.bat` 或删除 `plugins\` 下的上述 3 个文件。

---

## 游戏内快捷键（仅游戏前台响应）

| 快捷键 | 功能 |
| --- | --- |
| `F8` | 开启 / 隐藏 3D 歌词 |
| `F9` | 切换模式：`多元纵深墙（默认）` / `高速龙门架` / `正对路侧交替` |
| `F10` | 在前方 `20m / 40m / 70m` 放置 3 个 3D 空间校准十字架 |
| `Alt + ↑ / ↓` | 微调悬浮高度（`±0.5m`） |
| `Alt + PageUp / PageDown` | 拉远 / 拉近种植距离倍率（`0.5x ~ 2.0x`） |
| `Alt + ← / →` | 微调歌词时间轴（`±500ms`） |
| `Shift + Alt + ← / →` | 大步快退 / 快进歌词时间轴（`±5s`，半路放歌秒对齐） |
| `Alt + M` | 立刻在车前方刷一句测试歌词（不开音乐也能预览完整动效） |

---

## 自定义配置（`ets2_3d_lyrics.ini`）

使用记事本编辑 `bin\win_x64\plugins\ets2_3d_lyrics.ini`：

```ini
[settings]
mode=corridor             ; corridor (默认多元纵深墙) / gantry (龙门架) / roadside (正对路侧)
height_offset=0.0         ; 悬浮高度偏移(米)
distance_scale=1.0        ; 种植距离倍率(0.5 ~ 2.0)
show_translation=1        ; 是否显示中文翻译 (1=显示, 0=关闭)
online_lyrics=1           ; 自动在线拉取网易云歌词 (1=开启, 0=仅本地)
font_name=Microsoft YaHei UI
glow_hex=71ebff
lookahead_ms=2500
```

- **本地歌词优先**：可将 `.lrc` / `.yrc` 放入 `plugins\ets2_3d_lyrics_data\lyrics\` 优先加载。
- **半路切歌说明**：原版网易云 3.x PC 端不向系统汇报当前秒数，半路播放时歌词默认从 0s 计时；正常切歌可自动对齐，或用 `Shift + Alt + ←/→` 快速对齐进度。

---

## 重要说明

- **仅限单机模式**：本插件包含 DX11 画面绘制 Hook，请勿带入 TruckersMP 等联机环境（联机前运行 `一键卸载.bat` 或移走插件即可）。
- **游戏版本**：当前内置的 `ets2la_plugin.dll` 适配 **ETS2 1.62（DX11）**；后续游戏大版本更新时替换对应版本的 `ets2la_plugin.dll` 即可。

---

## 构建源码

- 编译器：`llvm-mingw`（Clang C++17 UCRT x86_64，静态链接 C/C++/winpthread 运行库，零外部依赖）
- 一键编译 DLL：
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\native\build_dll.ps1
  ```
- 一键打包发布包：
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\package_release.ps1
  ```

---

## 开源致谢与协议

本项目核心代码以 **MIT License** 开源，以下优秀开源项目为本 Mod 提供了关键基础或灵感：

- [ETS2LA / plugin](https://github.com/ETS2LA/ETS2LA) — 提供 ETS2 1.62 真实主相机共享内存接口（`ets2la_plugin.dll`）
- [MinHook](https://github.com/TsudaKageyu/minhook) — 轻量级 x64 API Hook 库（BSD-2-Clause）
- [nlohmann/json](https://github.com/nlohmann/json) — C++ JSON 解析库（MIT）
- [MuoniumPlayer](https://github.com/zihe114514/MuoniumPlayer-multiversion) — 3D 空间歌词视觉与歌词匹配打分思路参考（Apache-2.0）
