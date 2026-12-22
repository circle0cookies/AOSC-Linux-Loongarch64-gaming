# X11 vs. Wayland for OpenGL & Box64 Gaming on LoongArch64 (Multi-Monitor + XFCE + `modesetting` + `TearFree`)
# 面向 LoongArch64 游戏的 X11 与 Wayland 对比指南：多显示器 + 虚拟桌面 + 可移动窗口的原生 X11 方案（XFCE + `modesetting` + `TearFree`）

---

## Overview / 概述

**English:**
While Wayland has become the default display protocol on many mainstream x86_64 desktop distributions, **native X11** paired with the **`modesetting`** Xorg driver (`Glamor` + `DRI3` + hardware **`TearFree`**) and a lightweight window manager (**XFCE** with `xfwm4` compositing disabled) remains the superior choice for **OpenGL games**, **Wine/DXVK**, **Box64** translation, and **multi-monitor + virtual desktop** workflows on **AOSC OS (`loongarch64`)**. This document compares X11 and Wayland directly and explains why staying on tuned X11 delivers higher OpenGL performance, lower input latency, and true window/workspace freedom.

**中文：**
尽管 Wayland 已成为许多主流 x86_64 桌面发行版的默认显示协议，但在 **AOSC OS (`loongarch64`)** 上运行 **OpenGL 游戏**、**Wine/DXVK**、**Box64** 转译以及 **多显示器 + 虚拟桌面（工作区）** 场景时，**原生 X11** 搭配 **`modesetting`** 驱动（`Glamor` + `DRI3` + 硬件级 **`TearFree`**）和轻量级桌面（**XFCE** 并关闭 `xfwm4` 合成器）依然是更优的选择。本文直接对比了 X11 与 Wayland，并详细说明了为什么坚持使用调优后的原生 X11 能带来更高的 OpenGL 帧率、更低的输入延迟以及真正自由的窗口与多屏管理体验。

---

## Tested Hardware & Desktop Stack / 实测软硬件环境

| Component / 组件 | Details / 配置详情 |
| :--- | :--- |
| **Host / Motherboard (主机与主板)** | `Loongson-3A6000-7A2000-XA61200` |
| **CPU (处理器)** | Loongson-3A6000 (8 cores @ 2.50 GHz) |
| **Memory & Swap (内存与交换空间)** | 32 GiB RAM (`31.28 GiB` usable) + 32 GiB Swap |
| **OS / Architecture (操作系统与架构)** | AOSC OS `14.0.3` (`loongarch64`) |
| **GPU (显卡)** | AMD Radeon RX 580 2048SP (`1002:6fdf`, `amdgpu` kernel DRM + Mesa RADV/RadeonSI) |
| **Display Setup (显示器布局)** | Multi-Monitor (`RandR` unified X11 screen) + XFCE Virtual Workspaces / 多显示器 + XFCE 虚拟桌面 |
| **Display Server & DDX Driver (显示服务与驱动)** | Native Xorg (X11) + `modesetting` DDX (`Glamor` + `DRI3` + `TearFree=true`) |
| **Desktop Environment / WM (桌面与窗口管理器)** | XFCE (`xfwm4` with compositing disabled / 关闭窗口合成) |

---

## 1. Direct Comparison: Tuned Native X11 vs. Wayland / 核心对比：调优原生 X11 vs. Wayland

| Feature / 特性维度 | Tuned Native X11 (`XFCE` + `modesetting` + `TearFree`) | Wayland (Native Wayland / `XWayland`) |
| :--- | :--- | :--- |
| **OpenGL Frame Rate (OpenGL 原生帧率)** | **Higher (`1%–5%+` faster)** in CPU-bound, legacy, and Box64-translated OpenGL games via direct DRI3 buffer submission. | **Slightly lower** when legacy OpenGL games fall back to `XWayland` due to extra surface compositing and IPC overhead. |
| **Input Latency (输入延迟)** | **Lowest possible** when `xfwm4` compositing is disabled—frames scan out directly with zero compositor queuing. | **Slightly higher (`+1–3 ms`)** under `XWayland` or non-tearing Wayland compositors due to mailbox/frame-callback synchronization. |
| **Multi-Monitor & Movable Virtual Game Windows (多屏与可移动虚拟游戏窗口)** | **First-class & effortless** — a movable `1600x900` `gamescope --backend sdl` window drags smoothly across monitors and XFCE virtual workspaces without crashing the game inside. | **Restrictive under `XWayland`** — XWayland apps cannot freely query/set global window positions across outputs, and moving/resizing often triggers GL/Vulkan context resets. |
| **Virtual Desktops / Workspaces (虚拟桌面切换)** | **Instant & non-destructive** — switching XFCE workspaces keeps the game rendering smoothly in its virtual display without minimizing or resetting OpenGL/DXVK. | Workspace switching or minimizing frequently suspends frame callbacks or triggers swapchain recreation in Wine/Unity games. |
| **Legacy OpenGL & Unity 5 Compatibility (传统 OpenGL 与 Unity 5 兼容性)** | **Native & rock-solid** (`Cities: Skylines`, SDL1/SDL2 games, older GLX engines run directly on Xorg). | **Relies on `XWayland`**, which frequently triggers OpenGL context resets (`Forcing GfxDevice: OpenGL Core`) on Alt+Tab or resize. |
| **Wine / DXVK & Electron Launchers (Wine / DXVK 与启动器稳定性)** | **Zero translation layer** — Wine, DXVK, Steam (`steamwebhelper`), and EVE Launcher run natively on X11. | **Requires `XWayland`** (Wine's experimental Wayland driver still has cursor, IME, and multi-window issues under Box64). |
| **Screen Tearing Control (画面撕裂控制)** | **Hardware `TearFree=true`** in `modesetting` eliminates tearing across all monitors without adding compositor lag to games. | Always tear-free via mandatory compositing (unless explicit tearing protocols are enabled per-app). |
| **Lightweight Desktop Maturity (轻量桌面成熟度)** | **XFCE on X11 is 100% mature**, lightweight on RAM/VRAM/CPU, and free of experimental compositor bugs. | XFCE's Wayland session is still experimental and requires external wlroots compositors (`labwc`), losing native X11 tools/applets. |

---

## 2. Why Multi-Monitor + Virtual Desktop + Movable Windows Shine on X11 / 为什么多屏 + 虚拟桌面 + 可移动窗口在 X11 上体验最佳

### 1. Movable `1600x900` Virtual Game Screen Across Monitors (`gamescope` on X11) / 跨显示器自由拖动 `1600x900` 虚拟游戏窗口
* **English:**
  * Wayland's security model prevents client windows from controlling their own global screen coordinates, which often breaks multi-monitor window placement and causes `XWayland` games to snap, stretch, or reset their swapchain when dragged between screens.
  * On **native X11**, launching a game inside a decorated **`1600x900` `gamescope --backend sdl` window** lets you drag the entire game freely between your primary and secondary monitors—or park it cleanly in a corner—while the game engine inside sees a permanent, unchanging `1600x900` fullscreen display and never crashes.
* **中文：**
  * Wayland 的安全模型禁止客户端窗口自主获取或控制全局屏幕坐标，这经常导致多显示器下的窗口定位异常，且 `XWayland` 游戏在跨屏拖动时极易发生画面拉伸或交换链重置崩溃。
  * 在 **原生 X11** 下，将游戏运行在带标题栏的 **`1600x900` `gamescope --backend sdl` 窗口** 中，你可以随时把整个游戏窗口在主副显示器之间自由拖动或停靠，而内部的游戏引擎始终看到一个固定不变的 `1600x900` 全屏虚拟显示器，完全不会闪退。

### 2. Seamless XFCE Virtual Desktops (Workspaces) Without Game Suspension / 虚拟桌面无缝切换，游戏不卡顿不崩溃
* **English:**
  * With **XFCE virtual desktops** on X11, you can keep *EVE Online* or *Cities: Skylines* running on Workspace 1 while switching to browsers, terminals, or Discord on Workspace 2 (or on your second monitor) with zero minimize/unmap events sent to the game.
* **中文：**
  * 借助 X11 下的 **XFCE 虚拟桌面（工作区）**，你可以让《EVE Online》或《都市：天际线》在工作区 1 持续稳定运行，同时在工作区 2（或副屏）自由切换浏览器、终端或聊天工具，不会向游戏发送最小化或窗口隐藏事件。

### 3. OpenGL Games Were Built on GLX + X11 / 绝大多数 Linux OpenGL 游戏基于 GLX + X11 构建
* **English:**
  * Almost all classic and mid-era Linux OpenGL games—including Unity 5 titles (*Cities: Skylines*), id Tech engines, Source engine titles, and SDL1/SDL2 ports—use **GLX** over X11 rather than native Wayland EGL.
  * Staying on native X11 avoids the **XWayland** translation layer, delivering **1%–5%+ higher raw OpenGL FPS** and **lowest input latency** when XFCE compositing is disabled.
* **中文：**
  * 绝大多数经典与中生代 Linux OpenGL 游戏（包括 Unity 5 作品、id Tech、起源引擎及 SDL1/SDL2 移植游戏）均基于 X11 的 **GLX** 接口构建。
  * 留在原生 X11 省去了 **XWayland** 中间转译层，并在关闭 XFCE 合成器后实现 **1%–5%+ 的更高原生 OpenGL 帧率** 与 **最低输入延迟**。

---

## 3. Why `modesetting` + `TearFree` + XFCE (No Compositing) Is the Sweet Spot / 为什么 `modesetting` + `TearFree` + 无合成 XFCE 是黄金组合

### A. `modesetting` DDX Driver (`Glamor` + `DRI3`) / 内核 `modesetting` 驱动的优势
* **English:** Uses Xorg's modern built-in `modesetting` driver backed by Mesa **Glamor** and **DRI3**, handling multi-monitor `RandR` outputs cleanly without legacy `xf86-video-amdgpu` page-flipping bugs.
* **中文：** 使用 Xorg 内置的现代 `modesetting` 驱动（由 Mesa **Glamor** 与 **DRI3** 提供加速），完美支持多显示器 `RandR` 输出配置，避开传统 `xf86-video-amdgpu` 驱动的翻页兼容问题。

### B. Hardware `TearFree` Across Multi-Monitors Without Game VSync Penalty / 多屏硬件级 `TearFree` 消除撕裂且不拖累游戏
* **English:** Turning off `xfwm4` compositing eliminates game latency, while `Option "TearFree" "true"` in `modesetting` uses the RX 580's display controller to eliminate desktop/browser tearing **in hardware** across your monitors—with zero CPU/GPU compositing overhead.
* **中文：** 关闭 `xfwm4` 合成器消除了游戏延迟，而 `modesetting` 中的 `Option "TearFree" "true"` 则利用 RX 580 显示控制器在 **硬件层面** 消除多屏桌面与浏览器滚动撕裂，全程零 CPU/GPU 合成开销。

### C. Lightweight XFCE Leaves Maximum Resources for Box64 / 轻量级 XFCE 把硬件资源留给 Box64
* **English:** XFCE uses minimal RAM, VRAM, and background CPU cycles, dedicating the **Loongson-3A6000**'s memory bandwidth and cores to **Box64 Dynarec** translation and game threads.
* **中文：** XFCE 占用的内存、显存与后台 CPU 极低，将 **龙芯 3A6000** 的内存带宽与核心算力最大限度留给 **Box64 动态重编译（Dynarec）** 与游戏主线程。

---

## 4. Configuration Reference / 配置文件参考

### Xorg Configuration (`/etc/X11/xorg.conf.d/20-amdgpu.conf`)

```conf
Section "Device"
    Identifier "AMD RX 580"
    Driver "modesetting"
    Option "AccelMethod" "glamor"
    Option "DRI" "3"
    Option "TearFree" "true"
EndSection
```

### Disable XFCE Compositing via Terminal / 命令行关闭 XFCE 合成器

```bash
# Disable xfwm4 compositing for lowest OpenGL/Vulkan latency
xfconf-query -c xfwm4 -p /general/use_compositing -s false

# Verify status (should output: false)
xfconf-query -c xfwm4 -p /general/use_compositing
```
