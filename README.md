# AOSC OS (LoongArch64) Gaming Setup & Launchers
# AOSC OS (LoongArch64) 游戏运行配置与启动脚本

High-stability, low-power launch scripts and runtime configurations for running x86_64 Windows and Linux games on **AOSC OS 14.0.3 (`loongarch64`)** using **Box64**, **Wine / DXVK**, and **Gamescope** on a **Loongson-3A6000** + **AMD Radeon RX 580 2048SP** multi-monitor **XFCE (X11)** system.

适用于 **AOSC OS 14.0.3 (`loongarch64`)** 平台的高稳定性、低功耗游戏启动脚本与运行环境配置，基于 **龙芯 Loongson-3A6000**、**Box64**、**Wine / DXVK**、**Gamescope** 与 **XFCE 原生 X11** 多屏桌面（显卡：**AMD Radeon RX 580 2048SP**）。

---

## Guides & Launchers / 指南与启动脚本

### 1. *EVE Online* (`Wine` + `DXVK 3.2.1` + `Gamescope`)
* **[EVE Online on AOSC OS (LoongArch64) — Complete Guide & Script](./eve-loongarch64-guild.md)**
  * Clean `win64` Wine prefix setup with `winetricks` and custom **DXVK `3.2.1`** DLLs.
  * Movable `1600x900` X11 `gamescope` virtual window (`-r 60`) to prevent Alt+Tab and live shader-change crashes.
  * Power-saving `40 FPS` DXVK frame limiter (`dxvk.maxFrameRate=40`) with Medium graphics settings.
  * Detached background launcher (`nohup` + `disown`) with unified error and exit-code logging (`eve.log`).
* **[《EVE Online》AOSC OS (LoongArch64) 流畅运行完整指南与脚本](./eve-loongarch64-guild.md)**
  * 基于 `winetricks` 与自定义 **DXVK `3.2.1`** DLL 的纯净 `win64` Wine 容器配置。
  * 使用可拖动的 `1600x900` X11 `gamescope` 虚拟屏幕（`-r 60`），彻底解决切屏（Alt+Tab）及游戏内调整画质崩溃问题。
  * 启用 `40 FPS` DXVK 省电限帧（`dxvk.maxFrameRate=40`）并开启“中（Medium）”画质选项。
  * 后台独立启动（不占用终端窗口），完整记录报错信息与退出状态码至 `eve.log`。

### 2. 64-Bit Steam Client (`Box64 v0.4.5` + `steamrt64` + Forced Vulkan + Pure X11)
* **[64-Bit Steam Launcher for LoongArch64 (Box64 + Vulkan + X11) — Updated Guide & Script](./steam-launcher-64bit-v2.md)**
  * Launches the native 64-bit Steam client (`~/.local/share/Steam/steamrt64/steam`) directly under Box64 `v0.4.5` with `steamrt64` and `ubuntu12_64` library paths wired automatically.
  * Forces hardware Vulkan (`BOX64_STEAM_VULKAN=1`, `Browser Vulkan: Enabled`, `Browser Video Decode: Enabled`) pinned to `radeon_icd.loongarch64.json` (`1002:6fdf`), with a clean `Vulkan -> D3D11/D3D9 (DXVK) -> OpenGL` fallback chain.
  * Enforces strict X11 globally (`WAYLAND_DISPLAY` unset) and defaults to zero-overhead quiet mode (`DEBUG_LIBS=0`), with `--debug-libs` (`missing-libs.log`) and `--force-opengl` CLI flags plus a full Troubleshooting & FAQ section.
  * Includes hardware verification screenshots: [`screenshots/steam-gpu-vulkan-info.png`](./screenshots/steam-gpu-vulkan-info.png) & [`screenshots/steam-cpu-box64-info.png`](./screenshots/steam-cpu-box64-info.png).
  * *(Legacy 32-bit/bootstrapper reference: [Steam Launcher on AOSC OS (LoongArch64)](./steam-launcher-loongarch64.md))*
* **[64 位 Steam 客户端 AOSC OS (LoongArch64) 启动脚本与配置指南（Box64 + Vulkan + 纯 X11）](./steam-launcher-64bit-v2.md)**
  * 直接通过 Box64 `v0.4.5` 启动 64 位 Steam 客户端（`~/.local/share/Steam/steamrt64/steam`），自动配置 `steamrt64` 与 `ubuntu12_64` 动态库路径。
  * 强制开启硬件 Vulkan 加速（`BOX64_STEAM_VULKAN=1`、`Browser Vulkan: Enabled`、`Browser Video Decode: Enabled`），锁定 `radeon_icd.loongarch64.json`（`1002:6fdf`），并提供 `Vulkan -> D3D11/D3D9 (DXVK) -> OpenGL` 图形回退链。
  * 全局禁用 Wayland 仅保留原生 X11，默认静默无日志运行（`DEBUG_LIBS=0`），支持 `--debug-libs`（生成 `missing-libs.log`）与 `--force-opengl` 命令行开关及完整常见问题排查（FAQ）。
  * 附实机验证截图：[`screenshots/steam-gpu-vulkan-info.png`](./screenshots/steam-gpu-vulkan-info.png) 与 [`screenshots/steam-cpu-box64-info.png`](./screenshots/steam-cpu-box64-info.png)。
  * *（旧版兼容参考：[Steam 客户端 AOSC OS (LoongArch64) 旧版启动脚本](./steam-launcher-loongarch64.md)）*

### 3. X11 vs. Wayland & XFCE Desktop Tuning (`modesetting` + `TearFree`)
* **[X11 vs. Wayland for OpenGL & Box64 Gaming on LoongArch64 — Desktop Tuning Guide](./x11-vs-wayland-opengl-gaming.md)**
  * Compares native X11 against Wayland/`XWayland` for OpenGL frame rates, input latency, and Box64/Wine stability.
  * Explains why multi-monitor setups, XFCE virtual desktops (workspaces), and movable `1600x900` `gamescope` windows work seamlessly on native X11.
  * Includes `/etc/X11/xorg.conf.d/20-amdgpu.conf` (`modesetting` + `Glamor` + `DRI3` + hardware `TearFree`) and `xfwm4` zero-compositing commands.
* **[面向 LoongArch64 游戏的 X11 与 Wayland 对比及 XFCE 调优指南](./x11-vs-wayland-opengl-gaming.md)**
  * 对比原生 X11 与 Wayland/`XWayland` 在 OpenGL 帧率、输入延迟以及 Box64/Wine 稳定性上的差异。
  * 详解多显示器、XFCE 虚拟桌面（工作区）与可跨屏拖动的 `1600x900` `gamescope` 窗口在原生 X11 下的优势。
  * 附带 `/etc/X11/xorg.conf.d/20-amdgpu.conf`（`modesetting` + `Glamor` + `DRI3` + 硬件 `TearFree`）与关闭 `xfwm4` 合成器命令。

---

## Hardware & Software Environment / 软硬件环境

| Component / 组件 | Details / 配置详情 |
| :--- | :--- |
| **Host / Motherboard (主机与主板)** | `Loongson-3A6000-7A2000-XA61200` (`XA61200_v1.0`) |
| **CPU (处理器)** | Loongson-3A6000 (8 cores @ 2.50 GHz) |
| **Memory & Swap (内存与交换空间)** | 32 GiB RAM (`31.28 GiB` usable) + 32 GiB Swap |
| **OS / Kernel (操作系统与内核)** | AOSC OS `14.0.3` (`loongarch64`) / Linux `7.1.13-aosc-main-4k` / `bash 5.2.37` |
| **GPU & Driver (显卡与驱动)** | AMD Radeon RX 580 2048SP (`1002:6fdf`, 8192 MB VRAM, Mesa `26.2.6` RADV Vulkan 1.4.354 / `radeonsi` OpenGL 4.6 + ACO) |
| **Display & Desktop (显示服务与桌面)** | Native Xorg (X11) + `modesetting` (`Glamor`, `DRI3`, `TearFree=true`) + Multi-Monitor **XFCE** (compositing disabled) |
| **Translation & Runtime (转译与运行环境)** | `box64` `v0.4.5` (`BOX64_MAXCPU=8`) + 64-bit Steam (`steamrt64`) + Proton 9.0 + System `wine64` + `gamescope` (`--backend sdl`, X11 only) |
| **Graphics API (图形接口)** | Native Vulkan 1.4 + DXVK (`3.2.1`, DirectX 11/9) + VKD3D-Proton (`12_0` for Electron launcher) + OpenGL fallback |

---

## License / 开源协议

This project is licensed under the **[MIT License](./LICENSE)** — Copyright (c) 2026 `circle0cookies`.
