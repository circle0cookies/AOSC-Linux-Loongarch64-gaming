# *EVE Online* on AOSC OS (`LoongArch64`) — Complete Guide & Launcher Script
# 《EVE Online》AOSC OS (`LoongArch64`) 流畅运行完整指南与启动脚本

High-stability, low-power guide and detached launcher script for running ***EVE Online*** on **AOSC OS 14.0.3 (`loongarch64`)** using **Box64**, **Wine (`win64`)**, **DXVK `3.2.1`**, and a movable **X11 `gamescope`** window on a **Loongson-3A6000** + **AMD Radeon RX 580 2048SP** multi-monitor **XFCE (X11)** system.

适用于 **AOSC OS 14.0.3 (`loongarch64`)** 平台的 ***《EVE Online》*** 高稳定性、低功耗运行配置指南与后台启动脚本，基于 **龙芯 Loongson-3A6000**、**Box64**、**Wine (`win64`)**、**DXVK `3.2.1`** 与可跨屏拖动的 **X11 `gamescope`** 窗口（显卡：**AMD Radeon RX 580 2048SP**）。

---

## Key Highlights / 核心特性

* **Clean `win64` Wine Prefix (`winetricks`):** Isolated 64-bit prefix configured with core Windows fonts and runtime dependencies (`corefonts`, `vcrun2019`/`vcrun2022`).
* **Custom DXVK `3.2.1` + VKD3D-Proton (`12_0`):** Uses custom DXVK `3.2.1` DLLs (`d3d11.dll`, `d3d10core.dll`, `d3d9.dll`, `dxgi.dll`) for in-game DirectX 11 (`SM_3_0_HI`) rendering, alongside VKD3D-Proton (`12_0`) support for the Electron-based EVE Launcher.
* **Movable `1600x900` X11 `gamescope` Virtual Screen (`-r 60`):** Runs inside a windowed `1600x900` X11 `gamescope` container (`--backend sdl`), eliminating Alt+Tab focus crashes and live in-game graphics/shader-setting freezes on multi-monitor XFCE setups.
* **Power-Saving `40 FPS` Frame Limiter (`dxvk.conf`):** Caps frame rate at `40 FPS` (`dxvk.maxFrameRate = 40`) paired with **Medium** graphics settings to keep RX 580 power draw, fan noise, and CPU translation load low during long sessions.
* **Detached Background Execution & Crash Logging:** Uses `nohup` + `disown` so closing the terminal will not terminate the game, while writing unified runtime diagnostics and exit/signal reports to `eve.log`.

---

## Hardware & Software Stack / 软硬件环境

| Component / 组件 | Details / 配置详情 |
| :--- | :--- |
| **Host / Motherboard** | `Loongson-3A6000-7A2000-XA61200` |
| **CPU** | Loongson-3A6000 (8 cores @ 2.50 GHz, `BOX64_MAXCPU=8`) |
| **Memory & Swap** | 32 GiB RAM (`31.28 GiB` usable) + 32 GiB Swap |
| **OS / Architecture** | AOSC OS `14.0.3` (`loongarch64`) / `bash 5.2.37` |
| **GPU & Driver** | AMD Radeon RX 580 2048SP (`1002:6fdf`, Mesa `26.2.6` RADV + ACO) |
| **Display Server** | Native Xorg (X11) + `modesetting` (`Glamor`, `DRI3`, `TearFree=true`) + XFCE (compositing disabled) |
| **Translation & Runtime** | `box64` (`v0.4.5`) + System `wine64` + `gamescope` (`--backend sdl`, X11 only) |
| **Graphics Translation** | DXVK `3.2.1` (`D3D11` / `SM_3_0_HI`) + VKD3D-Proton (`12_0` for Electron launcher) |

---

## 1. Wine Prefix & DXVK `3.2.1` Setup / Wine 容器与 DXVK 配置

### Step 1: Initialize a Clean 64-Bit Prefix
```bash
export WINEPREFIX="$HOME/games/eve-prefix"
export WINEARCH=win64
mkdir -p "$WINEPREFIX"

box64 wineboot --init
box64 winetricks -q corefonts vcrun2022
```

### Step 2: Install Custom DXVK `3.2.1` & VKD3D-Proton DLLs
Copy your x86_64 **DXVK `3.2.1`** DLLs (`d3d11.dll`, `d3d10core.dll`, `d3d9.dll`, `dxgi.dll`) into `$WINEPREFIX/drive_c/windows/system32/` and set native DLL overrides:

```bash
cp /path/to/dxvk-3.2.1/x64/*.dll "$WINEPREFIX/drive_c/windows/system32/"
# Optional: VKD3D-Proton 12_0 for the Electron EVE Launcher
cp /path/to/vkd3d-proton/x64/*.dll "$WINEPREFIX/drive_c/windows/system32/"

box64 wine reg add "HKEY_CURRENT_USER\Software\Wine\DllOverrides" /v d3d11 /t REG_SZ /d native /f
box64 wine reg add "HKEY_CURRENT_USER\Software\Wine\DllOverrides" /v d3d10core /t REG_SZ /d native /f
box64 wine reg add "HKEY_CURRENT_USER\Software\Wine\DllOverrides" /v d3d9 /t REG_SZ /d native /f
box64 wine reg add "HKEY_CURRENT_USER\Software\Wine\DllOverrides" /v dxgi /t REG_SZ /d native /f
box64 wine reg add "HKEY_CURRENT_USER\Software\Wine\DllOverrides" /v d3d12 /t REG_SZ /d native /f
box64 wine reg add "HKEY_CURRENT_USER\Software\Wine\DllOverrides" /v d3d12core /t REG_SZ /d native /f
```

### Step 3: Create `dxvk.conf` (`40 FPS` Power-Saving Cap)
Save the following configuration to `$HOME/games/eve-prefix/dxvk.conf`:

```ini
# Power-saving 40 FPS frame limiter for RX 580 2048SP on LoongArch64
dxvk.maxFrameRate = 40
dxvk.enableGraphicsPipelineLibrary = Auto
d3d11.maxFeatureLevel = 11_0
```

---

## 2. Recommended `~/.box64rc` Profile / 推荐 Box64 配置

Add or verify the following entries in `~/.box64rc` for optimal multi-core performance and stability on Loongson-3A6000:

```ini
[eve-online.exe]
BOX64_DYNAREC=1
BOX64_DYNACACHE=1
BOX64_MAXCPU=8
BOX64_BIGBLOCK=1
BOX64_STRONGMEM=1
BOX64_NOGTK=1

[exefile.exe]
BOX64_DYNAREC=1
BOX64_DYNACACHE=1
BOX64_MAXCPU=8
BOX64_BIGBLOCK=1
BOX64_STRONGMEM=1
```

---

## 3. Detached X11 Gamescope Launcher Script (`eve-launcher.sh`)

Save this script as `~/games/eve-launcher.sh` and make it executable (`chmod +x ~/games/eve-launcher.sh`).

```bash
#!/usr/bin/env bash
# ================================ BEGIN ================================
set -euo pipefail

# ==============================================================================
# 1. PATHS & EXECUTABLE CHECKS
# ==============================================================================
BASE_DIR="/home/guest77/games"
LOG_DIR="$BASE_DIR/eve-log"
mkdir -p "$LOG_DIR"
EVE_LOG="$LOG_DIR/eve.log"

export WINEPREFIX="$BASE_DIR/eve-prefix"
export WINEARCH="win64"
export DXVK_CONFIG_FILE="$WINEPREFIX/dxvk.conf"

EVE_LAUNCHER_EXE="$WINEPREFIX/drive_c/Program Files/EVE/eve-online.exe"
if [ ! -f "$EVE_LAUNCHER_EXE" ]; then
    EVE_LAUNCHER_EXE="$WINEPREFIX/drive_c/EVE/eve-online.exe"
fi

BOX64_BIN="${BOX64_BIN:-$(command -v box64 || echo "/bin/box64")}"
WINE_BIN="${WINE_BIN:-$(command -v wine64 || command -v wine)}"
GAMESCOPE_BIN="${GAMESCOPE_BIN:-$(command -v gamescope)}"

for bin in "$BOX64_BIN" "$WINE_BIN" "$GAMESCOPE_BIN"; do
    if [ ! -x "$bin" ]; then
        echo "Error: required executable not found: $bin"
        exit 1
    fi
done

# ==============================================================================
# 2. DISPLAY (STRICTLY NATIVE X11 — WAYLAND DISABLED)
# ==============================================================================
unset WAYLAND_DISPLAY XDG_SESSION_TYPE MANGOHUD MANGOHUD_CONFIG
export DISPLAY="${DISPLAY:-:0}"
export SDL_VIDEODRIVER="x11"
export GDK_BACKEND="x11"
export ELECTRON_OZONE_PLATFORM_HINT="x11"
export QT_QPA_PLATFORM="xcb"
export DBUS_FATAL_WARNINGS=0

# ==============================================================================
# 3. GPU & VULKAN / DXVK 3.2.1 (RX 580 2048SP - LOONGARCH64 RADV)
# ==============================================================================
export DRI_PRIME="pci-0000_07_00_0!"
export MESA_VK_DEVICE_SELECT="1002:6fdf"
export VK_DRIVER_FILES="/usr/share/vulkan/icd.d/radeon_icd.loongarch64.json"
export VK_ICD_FILENAMES="$VK_DRIVER_FILES"
export RADV_PERFTEST="gpl"
export AMD_DEBUG="useaco"
export mesa_glthread=false

# 10GB Disk Shader Cache
export MESA_SHADER_CACHE_DISABLE=false
export MESA_GLSL_CACHE_DISABLE=false
export MESA_SHADER_CACHE_MAX_SIZE="10G"
export MESA_SHADER_CACHE_DIR="$LOG_DIR/mesa_cache"
mkdir -p "$MESA_SHADER_CACHE_DIR"

export DXVK_LOG_LEVEL="error"
export DXVK_LOG_PATH="$LOG_DIR"
export DXVK_STATE_CACHE=1
export DXVK_STATE_CACHE_PATH="$LOG_DIR"
export VKD3D_CONFIG="dx12"
export WINEDEBUG="-all"

# ==============================================================================
# 4. BOX64 PERFORMANCE & STABILITY
# ==============================================================================
export BOX64_DYNAREC=1
export BOX64_DYNACACHE=1
export BOX64_MAXCPU=8
export BOX64_ALLOWMISSINGLIBS=1
export BOX64_LOG=0
export BOX64_NOBANNER=1

# ==============================================================================
# 5. GAMESCOPE (MOVABLE 1600x900 @ 60Hz X11 WINDOW)
# ==============================================================================
GAMESCOPE_ARGS=(
    --backend sdl
    -W 1600
    -H 900
    -r 60
    --prefer-vk-device 1002:6fdf
    --force-grab-cursor
)

FINAL_CMD=(
    "$GAMESCOPE_BIN" "${GAMESCOPE_ARGS[@]}" --
    "$BOX64_BIN" "$WINE_BIN" "$EVE_LAUNCHER_EXE" --no-sandbox
)

# ==============================================================================
# 6. DETACH FROM SHELL & LOG EXIT STATUS
# ==============================================================================
: > "$EVE_LOG"

nohup bash -c '
    set +e
    EVE_LOG="$1"
    LOG_DIR="$2"
    shift 2

    "$@" >>"$EVE_LOG" 2>&1
    EXIT_CODE=$?

    TIMESTAMP="$(date "+%Y-%m-%d %H:%M:%S")"
    {
        echo ""
        echo "=============================================================================="
        echo "[EXIT REPORT] Timestamp:      $TIMESTAMP"
        echo "[EXIT REPORT] Game Exit Code: $EXIT_CODE"
        echo "=============================================================================="
    } >> "$EVE_LOG"

    if [ "$EXIT_CODE" -ne 0 ]; then
        cp -f "$EVE_LOG" "$LOG_DIR/eve-crash-$(date "+%Y%m%d-%H%M%S").log"
    fi
' _ "$EVE_LOG" "$LOG_DIR" "${FINAL_CMD[@]}" </dev/null >/dev/null 2>&1 &

BG_PID=$!
disown "$BG_PID" 2>/dev/null || true

echo "[Launch] EVE Online started inside movable 1600x900 X11 gamescope (PID: $BG_PID)."
echo "[Launch] Log file: $EVE_LOG"
# ================================= END =================================
```

---

## 4. Recommended In-Game Settings / 推荐游戏内画质设置

To maintain smooth stability and low power draw (`~40 FPS` cap) on Loongson-3A6000 + RX 580:

* **Display Mode:** Windowed or Fixed Window (`1600x900` inside `gamescope`).
* **DirectX Version (Launcher Settings):** **DirectX 11** (`SM_3_0_HI` via DXVK `3.2.1`).
* **Shader Quality / Texture Quality / LOD:** **Medium**.
* **Anti-Aliasing / Post-Processing / Shadows:** **Low** or **Disabled**.
* **Interval (VSync):** **Interval One** (works alongside `dxvk.maxFrameRate = 40` to eliminate tearing without busy-waiting).

---

## License / 开源协议

This project is licensed under the **[MIT License](./LICENSE)** — Copyright (c) 2026 `circle0cookies`.
