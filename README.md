# AOSC OS (LoongArch64) Gaming Setup & Launchers
# AOSC OS (LoongArch64) 游戏运行配置与启动脚本

High-stability, low-power launch scripts and runtime configurations for running x86_64 Windows and Linux games on **AOSC OS 14.0.3 (`loongarch64`)** using **Box64**, **Wine / DXVK**, and **Gamescope** on a **Loongson-3A6000** + **AMD Radeon RX 580 2048SP** system.

适用于 **AOSC OS 14.0.3 (`loongarch64`)** 平台的高稳定性、低功耗游戏启动脚本与运行环境配置，基于 **龙芯 Loongson-3A6000**、**Box64**、**Wine / DXVK** 与 **Gamescope**（显卡：**AMD Radeon RX 580 2048SP**）。

---

## Guides & Documentation / 指南与文档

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

---

## Hardware & Software Environment / 软硬件环境

| Component / 组件 | Details / 配置详情 |
| :--- | :--- |
| **Host / Motherboard (主机与主板)** | `Loongson-3A6000-7A2000-XA61200` |
| **CPU (处理器)** | Loongson-3A6000 (8 cores @ 2.50 GHz) |
| **Memory & Swap (内存与交换空间)** | 32 GiB RAM (`31.28 GiB` usable) + 32 GiB Swap |
| **OS / Architecture (操作系统与架构)** | AOSC OS `14.0.3` (`loongarch64`) / `bash 5.2.37` |
| **GPU (显卡)** | AMD Radeon RX 580 2048SP (`1002:6fdf`, Mesa RADV + ACO) |
| **Translation & Runtime (转译与运行环境)** | `box64` (`BOX64_MAXCPU=8`) + System `wine64` + `gamescope` (`--backend sdl`, X11 only) |
| **Graphics API (图形接口)** | DXVK `3.2.1` (DirectX 11 `SM_3_0_HI`) + VKD3D-Proton (`12_0` for Electron launcher) |

---

## License / 开源协议

This project is licensed under the **[MIT License](./LICENSE)** — Copyright (c) 2026 `circle0cookies`.
