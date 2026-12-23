# 64-Bit Steam Launcher for LoongArch64 (Box64 + Vulkan + X11)

A production-ready Bash launcher for running the **64-bit Linux Steam client (`steamrt64/steam`)** on **LoongArch64** (e.g., Loongson 3A6000 on AOSC OS) using **Box64**, **pure X11**, and **hardware-accelerated Vulkan (Mesa RADV)** with a clean fallback chain (`Vulkan -> D3D11 / D3D9 via DXVK -> OpenGL`).

---

## Verified System & Runtime Environment

Tested and verified on real LoongArch64 hardware:

| Component | Details |
| :--- | :--- |
| **CPU** | Loongson-3A6000 @ 2.50 GHz (emulated via Box64 `v0.4.5` with SSE2/SSE3/SSSE3/SSE4.1/SSE4.2/AES/AVX/AVX2) |
| **Board / OS** | `XA61200_v1.0` — AOSC OS (`7.1.13-aosc-main-4k`) |
| **GPU** | AMD Radeon RX 580 2048SP (`1002:6fdf`, Polaris 10, 8192 MB VRAM) |
| **Graphics Driver** | Mesa `26.2.6` (`RADV POLARIS10` Vulkan 1.4.354 / `radeonsi` OpenGL 4.6 with ACO) |
| **Steam Client** | 64-bit ELF (`~/.local/share/Steam/steamrt64/steam`) with Proton 9.0 |

### Verification Screenshots

#### 1. Browser Vulkan, Hardware Video Decode & GPU Detection
![Steam GPU and Vulkan Verification](screenshots/steam-gpu-vulkan-info.png)

* `Browser Vulkan: Enabled`
* `Browser Video Decode: Enabled`
* `Driver: AMD AMD Radeon RX 580 2048SP (radeonsi, polaris10, ACO, DRM 3.64, 7.1.13-aosc-main-4k)`

#### 2. Box64 v0.4.5 on Loongson-3A6000 & 64-Bit Library View
![Steam CPU and Box64 System Information](screenshots/steam-cpu-box64-info.png)

* `CPU Brand: Box64 v0.4.5 on Loongson-3A6000 @2.50 GHz`
* `Proton 9.0` active for Windows titles

*(Save your two screenshots as `screenshots/steam-gpu-vulkan-info.png` and `screenshots/steam-cpu-box64-info.png` in your repository alongside this `README.md`.)*

---

## Key Features

* **Direct 64-Bit Steam Launch:** Detects and executes `~/.local/share/Steam/steamrt64/steam` (falling back to `ubuntu12_64/steam` or `steam.sh` if needed) with `steamrt64` and `ubuntu12_64` library paths wired into `LD_LIBRARY_PATH` and `BOX64_LD_LIBRARY_PATH`.
* **Strict X11 Enforcement:** Unsets `WAYLAND_DISPLAY` and `XDG_SESSION_TYPE` and forces `x11`/`xcb` across GTK, SDL, Qt, and Electron/CEF so `steamwebhelper` never stalls on Wayland probes.
* **Vulkan-First Graphics Chain (`Vulkan -> D3D11/D3D9 -> OpenGL`):**
  * Pins `VK_DRIVER_FILES` directly to `/usr/share/vulkan/icd.d/radeon_icd.loongarch64.json` (`1002:6fdf`) and enables `BOX64_STEAM_VULKAN=1`.
  * Keeps DXVK (`D3D11` and `D3D9`) active while disabling heavy `D3D12` (`PROTON_NO_D3D12=1`) for optimal Polaris 10 performance.
  * Leaves Mesa OpenGL (`WineD3D`) available as the final fallback (or forced on demand via `--force-opengl`).
* **Zero-Overhead Quiet Mode by Default (`DEBUG_LIBS=0`):** Runs cleanly in the background with no disk log spam, while keeping a `--debug-libs` CLI flag ready whenever you need to audit missing `.so` files or `dlsym` lookups.

---

## Repository Layout

```text
.
├── README.md
├── steam-launcher.sh
└── screenshots/
    ├── steam-gpu-vulkan-info.png
    └── steam-cpu-box64-info.png
```

---

## Installation & Usage

1. Save `steam-launcher.sh` and make it executable:
   ```bash
   chmod +x steam-launcher.sh
   ```

2. **Normal launch (quiet mode, 64-bit Steam + Vulkan on X11):**
   ```bash
   ./steam-launcher.sh
   ```

3. **Optional CLI flags:**
   * `./steam-launcher.sh --debug-libs` — Enables `BOX64_LOG=1`, `BOX64_DLSYM_ERROR=1`, and writes deduplicated missing library entries to `~/games/steam-log/missing-libs.log` upon exit.
   * `./steam-launcher.sh --quiet` — Explicitly disables all logging (`DEBUG_LIBS=0`).
   * `./steam-launcher.sh --force-opengl` — Disables Steam/DXVK Vulkan and forces OpenGL (`PROTON_USE_WINED3D=1`) as a fallback test.

---

## `steam-launcher.sh` (Production 64-Bit Version)

```bash
#!/usr/bin/env bash
# ================================ BEGIN ================================
set -euo pipefail

# ==============================================================================
# 0. TOGGLE LOGGING HERE (OR VIA CLI FLAGS)
#    DEBUG_LIBS=0 runs silently with zero log overhead (default).
#    Pass --debug-libs to trace missing libraries or symbols.
# ==============================================================================
DEBUG_LIBS=0
FORCE_OPENGL=0

PASS_ARGS=()
for arg in "$@"; do
    case "$arg" in
        --debug-libs)   DEBUG_LIBS=1 ;;
        --quiet)        DEBUG_LIBS=0 ;;
        --force-opengl) FORCE_OPENGL=1 ;;
        *)              PASS_ARGS+=("$arg") ;;
    esac
done

# ==============================================================================
# 1. PATHS & EXECUTABLE CHECKS
# ==============================================================================
LOG_DIR="${LOG_DIR:-$HOME/games/steam-log}"
mkdir -p "$LOG_DIR"
STEAM_LOG="$LOG_DIR/steam.log"
MISSING_LOG="$LOG_DIR/missing-libs.log"

BOX64_BIN="${BOX64_BIN:-$(command -v box64 || echo "/bin/box64")}"
if [ ! -x "$BOX64_BIN" ]; then
    echo "Error: box64 executable not found."
    exit 1
fi

STEAM_ROOT="${STEAM_ROOT:-$HOME/.local/share/Steam}"
STEAM_RT64_BIN="$STEAM_ROOT/steamrt64/steam"
STEAM_U12_64_BIN="$STEAM_ROOT/ubuntu12_64/steam"
STEAM_SH="$(command -v steam || echo "$HOME/steam/bin/steam")"

if [ ! -x "$STEAM_RT64_BIN" ] && [ ! -x "$STEAM_U12_64_BIN" ] && [ ! -x "$STEAM_SH" ]; then
    echo "Error: no Steam binary found in steamrt64/, ubuntu12_64/, or PATH."
    exit 1
fi

# ==============================================================================
# 2. DISPLAY (STRICTLY X11 ONLY — WAYLAND DISABLED GLOBALLY)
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
# 3. GRAPHICS PRIORITY: VULKAN -> D3D11 / D3D9 (DXVK) -> OPENGL (LAST)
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

# Proton / DXVK fallback chain:
#   1. Native Vulkan / DXVK (D3D11 -> D3D9)
#   2. Disable D3D12 (VKD3D) so games prefer D3D11/D3D9 on RX 580 Polaris
#   3. OpenGL (WineD3D) remains enabled as the final fallback if Vulkan/DXVK fails
export PROTON_NO_D3D12=1
export PROTON_NO_D3D11=0
export PROTON_NO_D3D9=0
export PROTON_USE_WOW64=1
export DXVK_LOG_LEVEL="none"

if [ "$FORCE_OPENGL" -eq 1 ]; then
    export PROTON_USE_WINED3D=1
    export BOX64_STEAM_VULKAN=0
else
    export PROTON_USE_WINED3D=0
    export BOX64_STEAM_VULKAN=1
    export BOX64_NOVULKAN=0
fi

# ==============================================================================
# 4. STEAM & BOX64 (64-BIT CLIENT + OPTIONAL MISSING LIB DIAGNOSTICS)
# ==============================================================================
unset STEAMOS
export STEAM_RUNTIME=1
export STEAM_CLIENT_64=1

export BOX64_DYNAREC=1
export BOX64_DYNACACHE=1
export BOX64_NOGTK=1
export BOX64_EMULATED_LIBS="libudev.so.0"

if [ "$DEBUG_LIBS" -eq 1 ]; then
    export BOX64_ALLOWMISSINGLIBS=0
    export BOX64_LOG=1
    export BOX64_DLSYM_ERROR=1
    export BOX64_SHOWSEGV=1
    export BOX64_NOBANNER=0
else
    export BOX64_ALLOWMISSINGLIBS=1
    export BOX64_LOG=0
    export BOX64_DLSYM_ERROR=0
    export BOX64_SHOWSEGV=0
    export BOX64_NOBANNER=1
fi

# ==============================================================================
# 5. BUILD LAUNCH COMMAND (PREFER steamrt64/steam ON X11)
# ==============================================================================
STEAM_FLAGS=(-no-cef-sandbox -cef-disable-sandbox "${PASS_ARGS[@]}")

STEAM_LIB_DIRS=""
for d in     "$STEAM_ROOT/steamrt64"     "$STEAM_ROOT/steamrt64/panorama"     "$STEAM_ROOT/ubuntu12_64"     "$STEAM_ROOT/ubuntu12_64/panorama"; do
    [ -d "$d" ] && STEAM_LIB_DIRS="${STEAM_LIB_DIRS:+$STEAM_LIB_DIRS:}$d"
done

if [ -n "$STEAM_LIB_DIRS" ]; then
    export LD_LIBRARY_PATH="$STEAM_LIB_DIRS${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
    export BOX64_LD_LIBRARY_PATH="$STEAM_LIB_DIRS${BOX64_LD_LIBRARY_PATH:+:$BOX64_LD_LIBRARY_PATH}"
fi

if [ -x "$STEAM_RT64_BIN" ]; then
    FINAL_CMD=("$BOX64_BIN" "$STEAM_RT64_BIN" "${STEAM_FLAGS[@]}")
    LAUNCH_MODE="64-bit ELF direct ($STEAM_RT64_BIN) on X11"
elif [ -x "$STEAM_U12_64_BIN" ]; then
    FINAL_CMD=("$BOX64_BIN" "$STEAM_U12_64_BIN" "${STEAM_FLAGS[@]}")
    LAUNCH_MODE="64-bit ELF direct ($STEAM_U12_64_BIN) on X11"
else
    FINAL_CMD=("$STEAM_SH" "${STEAM_FLAGS[@]}")
    LAUNCH_MODE="steam.sh bootstrapper on X11"
fi

# ==============================================================================
# 6. DETACH FROM SHELL & OPTIONAL DIAGNOSTIC LOGGING
# ==============================================================================
if [ "$DEBUG_LIBS" -eq 1 ]; then
    : > "$STEAM_LOG"
    : > "$MISSING_LOG"
fi

nohup bash -c '
    set +e
    STEAM_LOG="$1"
    MISSING_LOG="$2"
    LOG_DIR="$3"
    DEBUG_LIBS="$4"
    shift 4

    if [ "$DEBUG_LIBS" -eq 1 ]; then
        "$@" >>"$STEAM_LOG" 2>&1
    else
        "$@" >/dev/null 2>&1
    fi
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

    if [ "$DEBUG_LIBS" -eq 1 ]; then
        grep -iE "cannot dlopen|not found|error initializing|failed to load|symbol .* not found|no such file|error loading needed lib" "$STEAM_LOG" | sort -u > "$MISSING_LOG" || true

        {
            echo ""
            echo "=============================================================================="
            echo "[EXIT REPORT] Timestamp:       $TIMESTAMP"
            echo "[EXIT REPORT] Steam Exit Code: $STEAM_EXIT$STEAM_SIG"
            echo "[EXIT REPORT] Missing Entries: $(wc -l < "$MISSING_LOG") (see $MISSING_LOG)"
            echo "=============================================================================="
        } >> "$STEAM_LOG"

        if [ "$STEAM_EXIT" -ne 0 ]; then
            cp -f "$STEAM_LOG" "$LOG_DIR/steam-crash-$(date "+%Y%m%d-%H%M%S").log"
        fi
    fi
' _ "$STEAM_LOG" "$MISSING_LOG" "$LOG_DIR" "$DEBUG_LIBS" "${FINAL_CMD[@]}" </dev/null >/dev/null 2>&1 &

BG_PID=$!
disown "$BG_PID" 2>/dev/null || true

echo "[Launch] Mode: $LAUNCH_MODE"
echo "[Launch] Graphics: Vulkan -> D3D11/D3D9 (DXVK) -> OpenGL fallback"
echo "[Launch] Steam started in detached background (PID: $BG_PID)."
if [ "$DEBUG_LIBS" -eq 1 ]; then
    echo "[Launch] Debug logging ON -> $STEAM_LOG & $MISSING_LOG"
else
    echo "[Launch] Quiet mode ON -> logging disabled"
fi
# ================================= END =================================
```

---

## Troubleshooting & FAQ

### 1. Do I need 32-bit (`i386`) Vulkan ICD files in `/usr/share/vulkan/icd.d/`?
**No.** Box64 and Box32 wrap native `loongarch64` Vulkan (`libvulkan.so.1` and `radeon_icd.loongarch64.json`) directly. Only native `.loongarch64.json` ICD manifests are required. If you see `BInit - Unable to initialize Vulkan!` from a legacy 32-bit helper, it is non-fatal as long as `Browser Vulkan: Enabled` appears under **Help > System Information**.

### 2. Why is `missing-libs.log` empty after running `./steam-launcher.sh --debug-libs`?
`missing-libs.log` is generated **after Steam completely exits** (**Steam > Exit**) by filtering `steam.log` for missing `.so` or `dlsym` failures. If it is `0` bytes after closing Steam, every library loaded cleanly and you can leave `DEBUG_LIBS=0`.

### 3. `steamrt64/steam` does not exist on my system yet
If you just installed Steam for the first time, only `steam.sh` or `ubuntu12_32/steam` may be present until Steam updates itself:
1. Run `./steam-launcher.sh` once—it will automatically fall back to `steam.sh` to download the runtime.
2. Open **Steam > Settings > Interface**, opt into **Steam Beta Update** (or let the client self-update), and restart Steam so `~/.local/share/Steam/steamrt64/steam` is populated.

### 4. How do I adapt the GPU settings if I don't have an RX 580?
Update the three GPU lines in **Section 3** of `steam-launcher.sh` to match your `lspci` and `/usr/share/vulkan/icd.d/` files:
* `DRI_PRIME`: Check `lspci -nn | grep -i vga` (e.g., `07:00.0` becomes `pci-0000_07_00_0!`).
* `MESA_VK_DEVICE_SELECT`: Replace `1002:6fdf` with your GPU's `vendorID:deviceID` from `vulkaninfo --summary`.
* `VK_DRIVER_FILES`: Point to your matching native ICD JSON in `/usr/share/vulkan/icd.d/` (e.g., `radeon_icd.loongarch64.json`, `nouveau_icd.loongarch64.json`, or `intel_icd.loongarch64.json`).

### 5. A specific game crashes or renders a black screen under Vulkan/DXVK
1. Test the OpenGL fallback globally with `./steam-launcher.sh --force-opengl`, or per-game in Steam via **Properties > General > Launch Options**:
   ```bash
   PROTON_USE_WINED3D=1 %command%
   ```
2. To verify whether DXVK/Vulkan is active in-game, add the DXVK HUD to a game's launch options:
   ```bash
   DXVK_HUD=devinfo,fps,api %command%
   ```

### 6. `steamwebhelper` (Store / Library UI) is blank or shows GTK warnings
* Harmless messages like `Failed to load module "canberra-gtk-module"` or `Add STEAM_GAME to kAtomsToCache` can be ignored.
* If the Store/Library web view fails to render, check `~/.local/share/Steam/logs/webhelper.txt` and ensure `WAYLAND_DISPLAY` is unset (`echo $WAYLAND_DISPLAY` should be empty) and `-no-cef-sandbox` remains in `STEAM_FLAGS`.

### 7. Why does System Information show `Monitor Refresh Rate: 0 Hz`?
On X11 under Box64 translation, Steam's XRandR query often reports `0 Hz` and `Number of Monitors: 0` alongside the real desktop resolution (`3600 x 1080`). This is purely cosmetic and does not cap frame rates in games.
