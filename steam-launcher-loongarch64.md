# Running Steam Smoothly on AOSC OS (LoongArch64) with Box64 & RX 580
# 在 AOSC OS (LoongArch64) 上使用 Box64 与 RX 580 流畅运行 Steam 客户端指南

---

## Hardware & Software Stack / 软硬件环境配置

| Component / 组件 | Details / 配置详情 |
| :--- | :--- |
| **Host / Motherboard (主机与主板)** | `Loongson-3A6000-7A2000-XA61200` |
| **CPU (处理器)** | Loongson-3A6000 (8 cores @ 2.50 GHz) |
| **Memory & Swap (内存与交换空间)** | 32 GiB RAM (`31.28 GiB` usable) + 32 GiB Swap |
| **OS / Architecture (操作系统与架构)** | AOSC OS `14.0.3` (`loongarch64`) / `bash 5.2.37` |
| **GPU (显卡)** | AMD Radeon RX 580 2048SP (Polaris 10, `1002:6fdf`, Mesa RADV + ACO) |
| **Translation & Runtime (转译与运行环境)** | `box64` (`BOX64_MAXCPU=8`) + Steam Linux Runtime |

---

## 1. Key Optimizations & Fixes / 核心优化与稳定性说明

**English:**
* **Pure X11 Enforcement (`unset WAYLAND_DISPLAY XDG_SESSION_TYPE`):** Steam's Chromium Embedded Framework (`steamwebhelper`) and Electron/GTK components frequently crash or render black windows on Wayland under Box64. Forcing `GDK_BACKEND=x11`, `ELECTRON_OZONE_PLATFORM_HINT=x11`, `SDL_VIDEODRIVER=x11`, and `QT_QPA_PLATFORM=xcb` keeps the entire Steam client on native X11.
* **RX 580 RADV + OpenGL Stability:** Explicitly selects the discrete RX 580 (`DRI_PRIME="pci-0000_07_00_0!"`, `MESA_VK_DEVICE_SELECT="1002:6fdf"`), enables Mesa's ACO shader compiler (`AMD_DEBUG="useaco"`), and disables `mesa_glthread` (`mesa_glthread=false`) to prevent OpenGL context race conditions during long sessions.
* **Smart `box64` Wrapper Detection:** Automatically checks whether `steam` is an x86_64 ELF binary or a shell wrapper script so `box64` is only prepended when needed.
* **Detached Background Execution & Exit Logging:** Starts Steam via `nohup` + `disown` so your terminal prompt returns immediately (closing the terminal will not kill Steam or running games), logs all output to `/home/guest77/games/steam-log/steam.log`, and saves a timestamped crash snapshot (`steam-crash-YYYYMMDD-HHMMSS.log`) on any non-zero exit code.

**中文：**
* **强制纯 X11 运行环境（`unset WAYLAND_DISPLAY XDG_SESSION_TYPE`）：** Steam 内置的 `steamwebhelper`（Chromium 浏览器组件）与 GTK 界面在 Box64 的 Wayland 环境下容易出现黑屏或崩溃。通过强制设置 `GDK_BACKEND=x11`、`ELECTRON_OZONE_PLATFORM_HINT=x11`、`SDL_VIDEODRIVER=x11` 与 `QT_QPA_PLATFORM=xcb`，可确保整个 Steam 客户端稳定运行在原生 X11 下。
* **RX 580 RADV 与 OpenGL 稳定性调优：** 显式指定独立显卡 RX 580（`DRI_PRIME="pci-0000_07_00_0!"`、`MESA_VK_DEVICE_SELECT="1002:6fdf"`），启用 Mesa ACO 着色器编译器（`AMD_DEBUG="useaco"`），并关闭 `mesa_glthread`（`mesa_glthread=false`），防止长时间运行或切换窗口时出现 OpenGL 上下文多线程竞争崩溃。
* **智能检测 `steam` 启动器类型：** 自动判断 `steam` 是 x86_64 ELF 二进制文件还是 Shell 包装脚本，仅在必要时直接调用 `box64`，避免重复嵌套。
* **后台独立运行与完整退出日志：** 使用 `nohup` + `disown` 在后台独立运行 Steam（立即释放当前终端，关闭终端不会中断 Steam 或正在运行的游戏），所有输出与错误记录至 `/home/guest77/games/steam-log/steam.log`，一旦发生非零退出码会自动备份带时间戳的崩溃日志（`steam-crash-YYYYMMDD-HHMMSS.log`）。

---

## 2. Complete Detached Launch Script (`steam-launcher`) / 完整后台独立启动脚本

```bash
#!/usr/bin/env bash
# ================================ BEGIN ================================
set -euo pipefail

# ==============================================================================
# 1. PATHS & LOGGING SETUP / 路径与日志目录设置
# ==============================================================================
LOG_DIR="$HOME/games/steam-log"
mkdir -p "$LOG_DIR"
STEAM_LOG="$LOG_DIR/steam.log"

BOX64_BIN="${BOX64_BIN:-/bin/box64}"
[ ! -x "$BOX64_BIN" ] && BOX64_BIN="$(command -v box64 || true)"

STEAM_BIN="$(command -v steam || echo "$HOME/steam/bin/steam")"
if [ ! -x "$STEAM_BIN" ]; then
    echo "Error: steam executable not found at $STEAM_BIN"
    exit 1
fi

# ==============================================================================
# 2. DISPLAY (DISABLE WAYLAND / FORCE PURE X11 FOR STEAM & CEF)
# ==============================================================================
unset WAYLAND_DISPLAY XDG_SESSION_TYPE MANGOHUD MANGOHUD_CONFIG
export DISPLAY="${DISPLAY:-:0}"
export GDK_BACKEND="x11"
export ELECTRON_OZONE_PLATFORM_HINT="x11"
export SDL_VIDEODRIVER="x11"
export QT_QPA_PLATFORM="xcb"
export CLUTTER_BACKEND="x11"
export WINIT_UNIX_BACKEND="x11"
export DBUS_FATAL_WARNINGS=0

# ==============================================================================
# 3. GPU, VULKAN & OPENGL STABILITY (RX 580 2048SP)
# ==============================================================================
export DRI_PRIME="pci-0000_07_00_0!"
export MESA_VK_DEVICE_SELECT="1002:6fdf"
export RADV_PERFTEST="gpl"
export AMD_DEBUG="useaco"
export mesa_glthread=false

# 10GB Disk Shader Cache / 10GB 磁盘着色器缓存
export MESA_SHADER_CACHE_DISABLE=false
export MESA_GLSL_CACHE_DISABLE=false
export MESA_SHADER_CACHE_MAX_SIZE="10G"
export MESA_SHADER_CACHE_DIR="$LOG_DIR/mesa_cache"
mkdir -p "$MESA_SHADER_CACHE_DIR"

# ==============================================================================
# 4. PROTON, DXVK & STEAM / BOX64 RUNTIME
# ==============================================================================
export PROTON_NO_D3D12=0
export PROTON_USE_WOW64=1
export DXVK_LOG_LEVEL="none"

export STEAMOS=1
export STEAM_RUNTIME=1
export BOX64_ALLOWMISSINGLIBS=1
export BOX64_DYNAREC=1
export BOX64_DYNACACHE=1
export BOX64_LOG=0
export BOX64_NOBANNER=1

# Only invoke box64 directly if STEAM_BIN is an x86_64 ELF binary (not a bash wrapper)
STEAM_CMD=("$STEAM_BIN" -no-cef-sandbox -cef-disable-sandbox -skipinitialbootstrap "$@")
if [ -n "$BOX64_BIN" ] && [ -x "$BOX64_BIN" ] && head -c 4 "$STEAM_BIN" 2>/dev/null | grep -q $'\x7fELF'; then
    STEAM_CMD=("$BOX64_BIN" "${STEAM_CMD[@]}")
fi

# ==============================================================================
# 5. DETACH FROM SHELL & LOG ALL ERROR / EXIT CODES TO steam.log
# ==============================================================================
: > "$STEAM_LOG"

nohup bash -c '
    set +e
    STEAM_LOG="$1"
    LOG_DIR="$2"
    shift 2

    "$@" >>"$STEAM_LOG" 2>&1
    STEAM_EXIT=$?

    decode_signal() {
        local code="$1"
        if [ "$code" -gt 128 ]; then
            local sig_num=$((code - 128))
            local sig_name
            sig_name="$(kill -l "$sig_num" 2>/dev/null || echo "UNKNOWN")"
            echo " (Signal $sig_num: SIG$sig_name)"
        fi
    }

    STEAM_SIG="$(decode_signal "$STEAM_EXIT")"
    TIMESTAMP="$(date "+%Y-%m-%d %H:%M:%S")"

    {
        echo ""
        echo "=============================================================================="
        echo "[EXIT REPORT] Timestamp:       $TIMESTAMP"
        echo "[EXIT REPORT] Steam Exit Code: $STEAM_EXIT$STEAM_SIG"
        echo "=============================================================================="
    } >> "$STEAM_LOG"

    if [ "$STEAM_EXIT" -ne 0 ]; then
        cp -f "$STEAM_LOG" "$LOG_DIR/steam-crash-$(date "+%Y%m%d-%H%M%S").log"
    fi
' _ "$STEAM_LOG" "$LOG_DIR" "${STEAM_CMD[@]}" </dev/null >/dev/null 2>&1 &

BG_PID=$!
disown "$BG_PID" 2>/dev/null || true

echo "[Launch] Steam started in detached background (PID: $BG_PID)."
echo "[Launch] Logs: $STEAM_LOG"
# ================================= END =================================
```

---

## 3. Recommended `~/.box64rc` Profiles for Steam / 推荐 `~/.box64rc` 配置

```ini
[*]
BOX64_NOBANNER=1
BOX64_LOG=0
BOX64_MAXCPU=8
BOX64_DYNACACHE=1

[steam]
BOX64_LIBCEF=1
BOX64_NOGTK=1
BOX64_EMULATED_LIBS=libpcre.so.3:libselinux.so.1
BOX64_DYNAREC_STRONGMEM=2

[steamwebhelper]
BOX64_LIBCEF=1
BOX64_NOGTK=1
BOX64_DYNAREC_STRONGMEM=2
BOX64_DYNAREC_BIGBLOCK=0

[srt-logger]
BOX64_DYNAREC=0
```
