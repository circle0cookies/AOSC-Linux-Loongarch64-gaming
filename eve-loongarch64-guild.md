# Running *EVE Online* Smoothly on AOSC OS (LoongArch64) with Box64, Wine, DXVK & Gamescope
# 在 AOSC OS (LoongArch64) 上使用 Box64 + Wine + DXVK + Gamescope 流畅运行《EVE Online》指南

---

## Hardware & Software Stack / 软硬件环境配置

| Component / 组件 | Details / 配置详情 |
| :--- | :--- |
| **Host / Motherboard (主机与主板)** | `Loongson-3A6000-7A2000-XA61200` |
| **CPU (处理器)** | Loongson-3A6000 (8 cores @ 2.50 GHz) |
| **Memory & Swap (内存与交换空间)** | 32 GiB RAM (`31.28 GiB` usable) + 32 GiB Swap |
| **OS / Architecture (操作系统与架构)** | AOSC OS `14.0.3` (`loongarch64`) / `bash 5.2.37` |
| **GPU (显卡)** | AMD Radeon RX 580 2048SP (Polaris 10, `1002:6fdf`, Mesa RADV + ACO) |
| **Translation & Runtime (转译与运行环境)** | `box64` (`BOX64_MAXCPU=8`) + System `wine64` + `gamescope` (`--backend sdl`, X11 only) |
| **DirectX Layers (DirectX 翻译层)** | Custom DXVK `3.2.1` DLLs (`d3d11.dll`, `dxgi.dll`, etc.) + VKD3D-Proton (`12_0` for Electron launcher) |

---

## 1. Clean Wine Prefix Setup / 纯净 Wine 容器配置

**English:**
Keep a dedicated, minimal 64-bit Wine prefix with only the required fonts, runtimes, and DirectX libraries—no extra bloat:

**中文：**
创建一个专用的、干净的 64 位 Wine 容器，仅安装必要的字体、运行库和 DirectX 组件，避免多余组件引发兼容问题：

```bash
export WINEPREFIX="$HOME/games/eve-wine"
export WINEARCH=win64

winetricks -q \
    corefonts tahoma arial liberation \
    d3dcompiler_47 d3dcompiler_43 \
    vcrun2022 \
    dxvk vkd3d \
    win10
```

* **English:** Copy your **DXVK `3.2.1` `x64`** DLLs (`d3d11.dll`, `dxgi.dll`, `d3d10core.dll`, `d3d9.dll`, `d3d8.dll`) directly into `$WINEPREFIX/drive_c/windows/system32/` (and `x32` into `syswow64/` if needed) with native DLL overrides (`=n,b`).
* **中文：** 将 **DXVK `3.2.1` `x64`** 的 DLL 文件（`d3d11.dll`、`dxgi.dll`、`d3d10core.dll`、`d3d9.dll`、`d3d8.dll`）手动复制到 `$WINEPREFIX/drive_c/windows/system32/` 目录中（如需 32 位则将 `x32` 复制到 `syswow64/`），并在 Wine 中设置为原生优先（`=n,b`）。

---

## 2. Why `gamescope` Solves Alt+Tab & Live Graphics Crashes / 为什么 `gamescope` 能解决切屏与调画质崩溃

**English:**
On bare X11 Wine under `box64`, Alt+Tabbing or changing in-game shader/anti-aliasing settings forces swapchain and render-target reallocations that trigger `SIGABRT` / `SIGSEGV` crashes.
* Wrapping Wine inside a movable **`1600x900` X11 `gamescope` window** (`gamescope --backend sdl -w 1600 -h 900 -W 1600 -H 900 -r 60`) isolates `exefile.exe` inside a fixed virtual display.
* You can drag the window across your desktop, Alt+Tab freely, and toggle graphics settings live without crashing.
* Running `wineserver -w` inside the `gamescope` wrapper prevents `gamescope` from closing early when EVE's Electron launcher forks into the background.

**中文：**
在 `box64` 下直接通过原生 X11 运行 Wine 时，切换窗口（Alt+Tab）或在游戏内修改着色器、抗锯齿等画质设置会触发交换链（Swapchain）和渲染目标重建，极易导致 `SIGABRT` / `SIGSEGV` 崩溃。
* 将 Wine 封装在可移动的 **`1600x900` X11 `gamescope` 虚拟屏幕**（`gamescope --backend sdl -w 1600 -h 900 -W 1600 -H 900 -r 60`）中，可以为 `exefile.exe` 提供一个固定的虚拟显示环境。
* 你可以自由拖动游戏窗口、随时 Alt+Tab 切屏，并在游戏内实时调整画质选项而不会闪退。
* 在 `gamescope` 包装脚本中加入 `wineserver -w`，可防止 EVE 的 Electron 启动器转入后台子进程时 `gamescope` 误判退出而提前关闭窗口。

---

## 3. Power-Saving Frame Pacing & RX 580 Tuning / 省电限帧策略与 RX 580 调优

**English:**
* **40 FPS Engine Cap + 60 Hz Gamescope Refresh (`dxvk.maxFrameRate=40` + `-r 60`):**
  * Capping DXVK at **40 FPS** cuts GPU shader and pixel workload by more than half compared to uncapped 90+ FPS station rendering, allowing the RX 580 to downclock, reduce core voltage, and run noticeably cooler and quieter while lowering Box64 Dynarec CPU translation overhead.
  * Keeping **`gamescope` at `-r 60` (60 Hz)** ensures mouse cursor movement, overview clicks, and window dragging stay snappy and responsive without wasting GPU power rendering extra 3D frames.
* **Stay on DirectX 11 (`SM_3_0_HI`):** *EVE*'s DirectX 12 renderer requires hardware Feature Level `12_1`, whereas Polaris (RX 580) supports up to `12_0`. Setting `VKD3D_FEATURE_LEVEL="12_0"` keeps the Electron launcher stable while `exefile.exe` runs fast and crash-free on DXVK D3D11.
* **Safe Pipeline Compilation under Box64:** Setting `DXVK_CONFIG="dxvk.numCompilerThreads=2;dxvk.enableGraphicsPipelineLibrary=False;dxvk.maxFrameRate=40"` prevents RADV/ACO pipeline compiler races under Box64 Dynarec.

**中文：**
* **40 FPS 游戏引擎限帧 + 60 Hz Gamescope 刷新率（`dxvk.maxFrameRate=40` + `-r 60`）：**
  * 将 DXVK 限制在 **40 FPS**，相比空间站内不限帧（90+ FPS）可减少一半以上的 GPU 着色器与像素渲染负载，使 RX 580 自动降频降压运行，显著降低功耗、温度和风扇噪音，同时减轻 Box64 动态重编译（Dynarec）的 CPU 压力。
  * 将 **`gamescope` 保持在 `-r 60`（60 Hz）**，可确保鼠标指针移动、总览点击和窗口拖动依然顺滑跟手，同时避免显卡浪费算力渲染多余的 3D 帧。
* **保持使用 DirectX 11（`SM_3_0_HI`）：** 《EVE》的 DirectX 12 模式需要硬件支持 Feature Level `12_1`，而 Polaris 架构（RX 580）硬件最高支持 `12_0`。设置 `VKD3D_FEATURE_LEVEL="12_0"` 可保障 Electron 启动器稳定运行，同时让游戏本体（`exefile.exe`）通过 DXVK D3D11 高速稳定渲染。
* **Box64 下的安全着色器编译：** 配置 `DXVK_CONFIG="dxvk.numCompilerThreads=2;dxvk.enableGraphicsPipelineLibrary=False;dxvk.maxFrameRate=40"` 可防止 RADV/ACO 着色器编译线程在 Box64 动态转译下发生竞争崩溃。

---

## 4. Recommended In-Game Display & Graphics Settings / 推荐游戏内显示与画质设置

Inside *EVE Online* (**ESC** -> **Display & Graphics** / 游戏内按 **ESC** -> **显示与图像**):

| Setting / 设置项 | Value / 推荐值 | Notes / 说明 |
| :--- | :--- | :--- |
| **Display Mode (显示模式)** | `Fullscreen` (全屏) | Fills the `1600x900` `gamescope` virtual screen cleanly / 完美填满 `1600x900` 虚拟屏幕 |
| **Adapter Resolution (分辨率)** | `1600x900` | Matches `gamescope -w 1600 -h 900` / 与 `gamescope` 分辨率一致 |
| **V-Sync (垂直同步)** | `Off` (关闭) | Lets DXVK's `40 FPS` limiter pace frames cleanly (`~27.8ms` flat frame-time) / 由 DXVK 控制 40 帧上限，帧时间曲线平直无双重延迟 |
| **Anti-Aliasing (抗锯齿)** | `Medium` (中) | Smooths ship & station edges with low overhead / 消除舰船与空间站边缘锯齿，开销低 |
| **Post Processing (后期处理)** | `Medium` (中) | Clean lighting & bloom without swapchain crashes / 保留光影氛围且稳定不崩溃 |
| **Shader Quality (着色器质量)** | `Medium` (中) | Great hull detail on DX11 `SM_3_0_HI` / 在 DX11 下呈现良好舰体细节 |
| **Texture Quality (贴图质量)** | `Medium` (中) | Crisp textures within RX 580 VRAM / 贴图清晰且显存占用合理 |
| **LOD Quality (细节层次)** | `Medium` (中) | Balanced model detail in busy grids / 兼顾舰船模型细节与流畅度 |
| **Shadow Quality (阴影质量)** | `Low` (低) | Reduces GPU & CPU draw-call load / 降低 GPU 与 CPU 绘制调用负载 |
| **Ambient Occlusion (环境光遮蔽)** | `Disabled` (禁用) | Saves GPU power & keeps temps low / 节省显卡功耗并降低温度 |
| **Volumetric Effects (体积效果)** | `Low` (低) | Prevents heavy fog/cloud frame drops / 避免星云与烟雾场景掉帧 |
| **Reflections & Heavy Post-Effects (反射等重负载特效)** | `Disabled` (禁用) | Keeps frame times completely flat at 40 FPS / 保持 40 FPS 帧时间绝对平稳 |

---

## 5. Complete Detached Launch Script (`eve-online`) / 完整后台独立启动脚本

**English:**
This script launches *EVE Online* in a detached background `gamescope` window (returning your terminal prompt immediately) and logs all Wine/Box64 errors and decoded exit/signal codes to `~/games/eve-logs/eve.log`:

**中文：**
此脚本会在后台独立启动可移动的 `gamescope` 游戏窗口（立即释放当前终端命令行，关闭终端也不会中断游戏），并将所有 Wine/Box64 报错与退出状态码完整记录到 `~/games/eve-logs/eve.log`：

```bash
#!/usr/bin/env bash
# ================================ BEGIN ================================
set -euo pipefail

# 1. PATHS & BINARIES / 路径与程序检测
BOX64_BIN="${BOX64_BIN:-/bin/box64}"
[ ! -x "$BOX64_BIN" ] && BOX64_BIN="$(command -v box64 || true)"
GAMESCOPE_BIN="$(command -v gamescope || true)"
WINE_DIR="${WINE_DIR:-/bin}"
WINE64_BIN="$WINE_DIR/wine64"
WINESERVER_BIN="$WINE_DIR/wineserver"

export BOX64_DYNAREC=1
export BOX64_DYNACACHE=1
export BOX64_EMULATED_LIBS="${BOX64_EMULATED_LIBS:-libpcre.so.3:libselinux.so.1}"
export BOX64_LOG=0
export BOX64_NOBANNER=1

USE_BINFMT=0
if [ -d /proc/sys/fs/fs/binfmt_misc ] && grep -qs "box64" /proc/sys/fs/fs/binfmt_misc/* 2>/dev/null; then
    USE_BINFMT=1
fi

export PATH="$WINE_DIR:${PATH:-}"
export WINE="$WINE64_BIN"
export WINESERVER="$WINESERVER_BIN"
export WINEPREFIX="$HOME/games/eve-wine"
export WINEARCH=win64

LOG_DIR="$HOME/games/eve-logs"
mkdir -p "$WINEPREFIX" "$LOG_DIR"
EVE_LOG="$LOG_DIR/eve.log"
GAMESCOPE_LOG="$LOG_DIR/gamescope.log"
EXIT_CODE_FILE="$LOG_DIR/.last_game_exit"

# 2. STRICT X11 DISPLAY & WINE SETTINGS / 强制纯 X11 显示与 Wine 优化
unset WAYLAND_DISPLAY WAYLAND_SOCKET XDG_SESSION_TYPE WINENTSYNC STAGING_SHARED_MEMORY MANGOHUD MANGOHUD_CONFIG
export DISPLAY="${DISPLAY:-:0}"
export GDK_BACKEND="x11"
export SDL_VIDEODRIVER="x11"
export QT_QPA_PLATFORM="xcb"
export CLUTTER_BACKEND="x11"
export ELECTRON_OZONE_PLATFORM_HINT="x11"
export WINIT_UNIX_BACKEND="x11"

export WINEDLLOVERRIDES="d3d12,d3d12core,d3d11,d3d10core,dxgi,d3d9,d3d8,d3dcompiler_47,d3dcompiler_43=n,b;winewayland.drv=d"
export FREETYPE_PROPERTIES="truetype:interpreter-version=35"
export WINE_LARGE_ADDRESS_AWARE=1
export WINEESYNC=1
export WINEFSYNC=1

# 3. RX 580 RADV & DXVK / VKD3D STABILITY / 显卡驱动与 DXVK 省电稳帧配置
export MESA_VK_DEVICE_SELECT="1002:6fdf!"
export AMD_VULKAN_ICD=RADV
export ENABLE_GAMESCOPE_WSI=0
export AMD_DEBUG="useaco"
export mesa_glthread=false
unset RADV_PERFTEST RADV_DEBUG

export DXVK_FILTER_DEVICE_NAME="Radeon RX 580"
export VKD3D_FILTER_DEVICE_NAME="Radeon RX 580"
export VKD3D_FEATURE_LEVEL="12_0"
export VKD3D_CONFIG="no_upload_hvv,force_static_cbv"

# 40 FPS engine cap for RX 580 power savings & thermal headroom / 40帧上限省电降温
export DXVK_FRAME_RATE=40
export VKD3D_FRAME_RATE=40
export DXVK_CONFIG="dxvk.numCompilerThreads=2;dxvk.enableGraphicsPipelineLibrary=False;dxvk.maxFrameRate=40"

export MESA_SHADER_CACHE_DISABLE=false
export MESA_GLSL_CACHE_DISABLE=false
export MESA_SHADER_CACHE_MAX_SIZE="10G"
export MESA_SHADER_CACHE_DIR="$LOG_DIR/mesa_cache"
mkdir -p "$MESA_SHADER_CACHE_DIR"
export DXVK_STATE_CACHE_PATH="$LOG_DIR"
export VKD3D_SHADER_CACHE_PATH="$LOG_DIR"

# 4. LOGGING / 错误与警告日志设置
export WINEDEBUG="err+all,fixme-all"
export DXVK_LOG_PATH="$LOG_DIR"
export DXVK_LOG_LEVEL=warn
export VKD3D_DEBUG=warn
export VKD3D_LOG_FILE="$LOG_DIR/vkd3d.log"

# 5. DETACHED LAUNCH IN MOVABLE 1600x900 X11 GAMESCOPE WINDOW (60 Hz)
EVE_EXE="$WINEPREFIX/drive_c/users/$USER/AppData/Local/eve-online/eve-online.exe"
rm -f "$EXIT_CODE_FILE"
: > "$EVE_LOG"
: > "$GAMESCOPE_LOG"

WINE_CMD=("$WINE64_BIN" "$EVE_EXE" --product=eve-online --ozone-platform=x11 --no-sandbox --disable-gpu-sandbox --disable-gpu-compositing)
WINESERVER_WAIT_CMD=("$WINESERVER_BIN" -w)
if [ "$USE_BINFMT" -eq 0 ]; then
    WINE_CMD=("$BOX64_BIN" "${WINE_CMD[@]}")
    WINESERVER_WAIT_CMD=("$BOX64_BIN" "${WINESERVER_WAIT_CMD[@]}")
fi

nohup bash -c '
    set +e
    GAMESCOPE_BIN="$1"; EVE_LOG="$2"; GAMESCOPE_LOG="$3"; EXIT_CODE_FILE="$4"; LOG_DIR="$5"; WAIT_COUNT="$6"
    shift 6
    WAIT_CMD=("${@:1:$WAIT_COUNT}"); shift "$WAIT_COUNT"

    "$GAMESCOPE_BIN" --backend sdl -w 1600 -h 900 -W 1600 -H 900 -r 60 \
        -- bash -c '\''
            EVE_LOG="$1"; EXIT_FILE="$2"; WAIT_COUNT="$3"; shift 3
            WAIT_CMD=("${@:1:$WAIT_COUNT}"); shift "$WAIT_COUNT"
            "$@" >>"$EVE_LOG" 2>&1
            RC=$?
            "${WAIT_CMD[@]}" >>"$EVE_LOG" 2>&1
            printf "%s\n" "$RC" >"$EXIT_FILE"
            exit "$RC"
        '\'' _ "$EVE_LOG" "$EXIT_CODE_FILE" "$WAIT_COUNT" "${WAIT_CMD[@]}" "$@" >>"$GAMESCOPE_LOG" 2>&1
    GS_EXIT=$?

    if [ -f "$EXIT_CODE_FILE" ]; then
        GAME_EXIT="$(cat "$EXIT_CODE_FILE")"
    else
        GAME_EXIT="$GS_EXIT"
    fi

    decode_signal() {
        local code="$1"
        if [ "$code" -gt 128 ]; then
            local sig_num=$((code - 128))
            local sig_name
            sig_name="$(kill -l "$sig_num" 2>/dev/null || echo "UNKNOWN")"
            echo " (Signal $sig_num: SIG$sig_name)"
        fi
    }

    GAME_SIG="$(decode_signal "$GAME_EXIT")"
    GS_SIG="$(decode_signal "$GS_EXIT")"
    TIMESTAMP="$(date "+%Y-%m-%d %H:%M:%S")"

    {
        echo ""
        echo "=============================================================================="
        echo "[EXIT REPORT] Timestamp:             $TIMESTAMP"
        echo "[EXIT REPORT] EVE / Wine Exit Code:  $GAME_EXIT$GAME_SIG"
        echo "[EXIT REPORT] Gamescope Exit Code:   $GS_EXIT$GS_SIG"
        echo "=============================================================================="
    } >> "$EVE_LOG"

    if [ "$GAME_EXIT" -ne 0 ] || [ "$GS_EXIT" -ne 0 ]; then
        cp -f "$EVE_LOG" "$LOG_DIR/eve-crash-$(date "+%Y%m%d-%H%M%S").log"
    fi
' _ "$GAMESCOPE_BIN" "$EVE_LOG" "$GAMESCOPE_LOG" "$EXIT_CODE_FILE" "$LOG_DIR" "${#WINESERVER_WAIT_CMD[@]}" "${WINESERVER_WAIT_CMD[@]}" "${WINE_CMD[@]}" </dev/null >/dev/null 2>&1 &

BG_PID=$!
disown "$BG_PID" 2>/dev/null || true

echo "[Launch] EVE Online started in movable 1600x900 X11 Gamescope window (PID: $BG_PID)."
echo "[Launch] Logs: $EVE_LOG"
# ================================= END =================================
```

---

## 6. Recommended `~/.box64rc` Profiles / 推荐 `~/.box64rc` 配置

```ini
[*]
BOX64_NOBANNER=1
BOX64_LOG=0
BOX64_MAXCPU=8

[eve-online.exe]
BOX64_NOGTK=1
BOX64_DYNAREC_STRONGMEM=1
BOX64_DYNAREC_SAFEFLAGS=2
BOX64_DYNAREC_BIGBLOCK=1
BOX64_DYNAREC_DIRTY=1

[exefile.exe]
BOX64_NOGTK=1
BOX64_AVX=1
BOX64_DYNACACHE=1
BOX64_DYNAREC_STRONGMEM=0
BOX64_DYNAREC_SAFEFLAGS=0
BOX64_DYNAREC_NATIVEFLAGS=1
BOX64_DYNAREC_BIGBLOCK=3
BOX64_DYNAREC_FORWARD=1024
BOX64_DYNAREC_CALLRET=2
BOX64_DYNAREC_FASTNAN=1
BOX64_DYNAREC_FASTROUND=1
BOX64_DYNAREC_X87DOUBLE=0
BOX64_DYNAREC_DIRTY=1
BOX64_DYNAREC_PAUSE=0
```
