# Running *EVE Online* Smoothly on AOSC OS (LoongArch64) with Box64, Wine, DXVK & Gamescope
# 在 AOSC OS (LoongArch64) 上通过 Box64 + Wine + DXVK + Gamescope 流畅运行《EVE Online》指南

---

## Hardware & Software Stack / 软硬件环境
* **OS / Architecture (系统架构):** AOSC OS (`loongarch64`)
* **GPU (显卡):** AMD Radeon RX 580 2048SP (Polaris 10, `1002:6fdf`, Mesa RADV + ACO)
* **Translation & Runtime (转译与运行环境):** `box64` + System `wine64` + `gamescope` (X11 SDL backend)
* **DirectX Layers (图形接口层):** Custom DXVK `3.2.1` DLLs copied into a clean Wine prefix + VKD3D-Proton (for the Electron launcher / 用于启动器)

---

## 1. Clean Wine Prefix Setup / 纯净 Wine 容器配置

Create a clean, minimal 64-bit Wine prefix with only the required fonts, runtimes, and DirectX components—no extra bloat.
创建一个干净的 64 位 Wine 容器，仅安装必要的字体、运行库和 DirectX 组件，不安装多余软件：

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

* Copy your **DXVK `3.2.1` `x64` (`d3d11.dll`, `dxgi.dll`, `d3d10core.dll`, `d3d9.dll`, `d3d8.dll`)** files directly into `$WINEPREFIX/drive_c/windows/system32/` (and `x32` into `syswow64/` if needed) with native DLL overrides (`=n,b`).
* 将 **DXVK `3.2.1` 的 `x64` 文件（`d3d11.dll`、`dxgi.dll`、`d3d10core.dll`、`d3d9.dll`、`d3d8.dll`）** 直接复制到 `$WINEPREFIX/drive_c/windows/system32/` 目录中，并在 `WINEDLLOVERRIDES` 中启用原生覆盖（`=n,b`）。

---

## 2. Why `gamescope` Solves Alt+Tab & Live Graphics Crashes / 为什么使用 `gamescope` 解决切屏与改画质崩溃

On bare X11 Wine under `box64`, Alt+Tabbing or changing in-game shader/anti-aliasing settings forces swapchain and render-target reallocations that trigger `SIGABRT` / `SIGSEGV` crashes.
在 LoongArch64 的 `box64` + 原生 X11 Wine 环境下，Alt+Tab 切换焦点或在游戏内修改着色器/抗锯齿设置会触发交换链（Swapchain）与渲染目标重建，极易导致 `SIGABRT` / `SIGSEGV` 崩溃。

* Wrapping Wine inside a movable **`1600x900` X11 `gamescope` window** (`gamescope --backend sdl -w 1600 -h 900 -W 1600 -H 900 -r 60`) isolates `exefile.exe` inside a fixed virtual display.
* 使用可自由拖动的 **`1600x900` X11 `gamescope` 虚拟窗口** 包裹 Wine，可将游戏本体（`exefile.exe`）隔离在固定分辨率的虚拟显示环境中。
* You can drag the window across your desktop, Alt+Tab freely, and toggle graphics settings live without crashing.
* 你可以随时在桌面上拖动游戏窗口、自由切换后台窗口，并在游戏内实时调整画质选项而不会崩溃。
* Using `wineserver -w` inside the `gamescope` wrapper prevents `gamescope` from closing early when EVE's Electron launcher forks into the background.
* 在 `gamescope` 内部调用 `wineserver -w` 等待所有 Wine 进程退出，可避免 EVE 启动器（Electron）转入后台时 `gamescope` 提前关闭窗口。

---

## 3. Power-Saving Frame Pacing & RX 580 Tuning / 省电帧率控制与 RX 580 调优

* **40 FPS Engine Cap + 60 Hz Gamescope Refresh (`dxvk.maxFrameRate=40` + `-r 60`):**
  * Capping DXVK at **40 FPS** cuts GPU shader/pixel workload by more than half compared to uncapped 90+ FPS station rendering, allowing the RX 580 to downclock, reduce core voltage, and run noticeably cooler and quieter while reducing Box64 Dynarec CPU translation overhead.
  * Keeping **`gamescope` at `-r 60` (60 Hz)** ensures mouse cursor movement, overview clicks, and window dragging stay snappy and responsive without wasting GPU power rendering extra 3D frames.
  * **40 FPS 引擎限帧 + 60 Hz 虚拟屏幕刷新率：** 通过 `dxvk.maxFrameRate=40` 将游戏渲染帧率限制在 40 FPS，相比空间站内不限帧（90+ FPS）减少了一半以上的显卡负载，使 RX 580 自动降频降压、显著降低功耗与发热，同时减轻 Box64 的 CPU 转译负担；而 `gamescope` 保持 `-r 60`（60 Hz）刷新率可确保鼠标操作、UI 点击与窗口拖动依然跟手流畅。
* **Stay on DirectX 11 (`SM_3_0_HI`):**
  * *EVE*'s DirectX 12 renderer requires hardware Feature Level `12_1`, whereas Polaris (RX 580) supports up to `12_0`. Setting `VKD3D_FEATURE_LEVEL="12_0"` keeps the Electron launcher stable while `exefile.exe` runs fast and crash-free on DXVK D3D11.
  * **保持 DirectX 11 模式：** 《EVE Online》的 DX12 模式要求硬件支持 Feature Level `12_1`，而 RX 580（Polaris 架构）最高仅支持 `12_0`。设置 `VKD3D_FEATURE_LEVEL="12_0"` 可保障启动器稳定运行，同时让游戏本体在 DXVK 的 DX11 模式下高效稳定运行。
* **Safe Pipeline Compilation under Box64:**
  * Setting `DXVK_CONFIG="dxvk.numCompilerThreads=2;dxvk.enableGraphicsPipelineLibrary=False;dxvk.maxFrameRate=40"` prevents RADV/ACO pipeline compiler races under Box64 Dynarec.
  * **Box64 下的安全着色器编译：** 限制编译线程数为 2 并禁用 `GraphicsPipelineLibrary`，可防止 RADV/ACO 驱动在 Box64 动态重编译环境下发生多线程竞争崩溃。

---

## 4. Recommended In-Game Display & Graphics Settings / 推荐游戏内画质设置

Inside *EVE Online* (**ESC** -> **Display & Graphics** / **显示与图像**):

* **Display Mode (显示模式):** `Fullscreen` (fills the `1600x900` `gamescope` container cleanly / 填满 `1600x900` 虚拟窗口)
* **Adapter Resolution (分辨率):** `1600x900`
* **V-Sync (垂直同步):** `Off` (lets DXVK's `40 FPS` limiter handle frame pacing with a flat `~27.8ms` frame-time graph / 关闭垂直同步，交由 DXVK 40 FPS 限帧器控制，帧时间曲线平稳无双重延迟)
* **Core Visual Features set to Medium (核心画质全部设为 中 / Medium):**
  * **Anti-Aliasing (抗锯齿):** `Medium`
  * **Post Processing (后期处理):** `Medium`
  * **Shader Quality (着色器质量):** `Medium`
  * **Texture Quality (贴图质量):** `Medium`
  * **LOD Quality (细节层次):** `Medium`
* **Heavy Extras set to Low / Disabled for Power & Stability (高负载特效设为 低 / 禁用 以省电并保持稳定):**
  * **Shadow Quality (阴影质量):** `Low`
  * **Ambient Occlusion (环境光遮蔽):** `Disabled`
  * **Volumetric Effects Quality (体积光效):** `Low`
  * **Reflections & Heavy Post-Effects (反射等高开销特效):** `Disabled`

---

## 5. Complete Detached Launch Script (`eve-online`) / 完整后台独立启动脚本

This script detaches from your terminal immediately (`nohup` + `disown`) while capturing all Wine/Box64 errors and exit/signal codes into `~/games/eve-logs/eve.log`.
该脚本会在启动后立即释放终端（不占用当前 bash 窗口），同时在后台完整记录所有报错信息及退出状态码至 `~/games/eve-logs/eve.log`：

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1. PATHS & BINARIES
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

# 2. STRICT X11 DISPLAY & WINE SETTINGS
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

# 3. RX 580 RADV & DXVK / VKD3D STABILITY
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

# 40 FPS engine cap for RX 580 power savings & thermal headroom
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

# 4. LOGGING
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
        -- bash -c '''
            EVE_LOG="$1"; EXIT_FILE="$2"; WAIT_COUNT="$3"; shift 3
            WAIT_CMD=("${@:1:$WAIT_COUNT}"); shift "$WAIT_COUNT"
            "$@" >>"$EVE_LOG" 2>&1
            RC=$?
            "${WAIT_CMD[@]}" >>"$EVE_LOG" 2>&1
            printf "%s\n" "$RC" >"$EXIT_FILE"
            exit "$RC"
        ''' _ "$EVE_LOG" "$EXIT_CODE_FILE" "$WAIT_COUNT" "${WAIT_CMD[@]}" "$@" >>"$GAMESCOPE_LOG" 2>&1
    GS_EXIT=$?

    GAME_EXIT=$([ -f "$EXIT_CODE_FILE" ] && cat "$EXIT_CODE_FILE" || echo "$GS_EXIT")
    {
        echo ""
        echo "[EXIT REPORT] $(date "+%Y-%m-%d %H:%M:%S") | Wine Exit: $GAME_EXIT | Gamescope Exit: $GS_EXIT"
    } >> "$EVE_LOG"

    if [ "$GAME_EXIT" -ne 0 ] || [ "$GS_EXIT" -ne 0 ]; then
        cp -f "$EVE_LOG" "$LOG_DIR/eve-crash-$(date "+%Y%m%d-%H%M%S").log"
    fi
' _ "$GAMESCOPE_BIN" "$EVE_LOG" "$GAMESCOPE_LOG" "$EXIT_CODE_FILE" "$LOG_DIR" "${#WINESERVER_WAIT_CMD[@]}" "${WINESERVER_WAIT_CMD[@]}" "${WINE_CMD[@]}" </dev/null >/dev/null 2>&1 &

disown $! 2>/dev/null || true
echo "[Launch] EVE Online started in movable 1600x900 X11 Gamescope window."
```

---

## 6. Recommended `~/.box64rc` Profiles / 推荐 `~/.box64rc` 配置

```ini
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
