# Eye — Crimson

GPU-accelerated (**OpenGL 3.3 / ModernGL**) interactive 3D spherical gothic ink ASCII eye for Windows — runs both as a standalone window and as a **live interactive desktop wallpaper** embedded behind desktop icons.

> Looking for the twin hunter-eyes version with the 3-second hunt animation? See [**crimson-hunter-eyes**](https://github.com/pawuk321/crimson-hunter-eyes).

![Crimson Eye Overdrive](assets/preview_overdrive.png)

## Features

- **Real-time 3-pass GPU pipeline (60 FPS):**
  1. **Scene pass** — ray-traced 3D eyeball with cornea refraction, procedural radial crimson iris, scleral veins, dynamic eyelid folds, eyelashes, and wet specular highlights.
  2. **Shape-aware ASCII pass** — samples 2×3 sub-cell luminance and matches real monospace font glyph coverage, mapped onto a 3-tone Gothic Xerox ramp (black / crimson / white).
  3. **Post-FX pass** — crimson bloom glow, chromatic split, row-tear glitches, and cyan/green glitch sparks in `OVERDRIVE`.
- **Interactive Desktop Live Wallpaper (`--wallpaper`)**:
  - Embeds directly behind Windows desktop icons (supports both **Windows 10 / Win11 ≤23H2** `WorkerW` and **Windows 11 24H2/25H2** raised `Progman` architecture).
  - Tracks your mouse cursor anywhere across the desktop (`GetCursorPos`), performs saccades + micro-saccades, blinks, breathes its pupil, and enters `OVERDRIVE` when the cursor approaches the pupil.
  - System tray icon + global hotkeys (`RegisterHotKey`), single-instance lock, and clean restoration of your original wallpaper on exit.

![Crimson Eye Gaze Tracking](assets/preview_gaze.png)

## Requirements

- **Windows 10 / Windows 11** (uses Win32 APIs via `ctypes`)
- **Python 3.10+** with OpenGL 3.3 capable GPU

```bash
pip install -r requirements.txt
```

## Usage

### Live Desktop Wallpaper Mode
Double-click **`run_wallpaper.bat`** (runs silently without a console window) or run:
```bash
python crimson_eye.py --wallpaper
```

To stop cleanly and restore your static wallpaper, double-click **`stop_wallpaper.bat`**, use the system tray icon, press **`Ctrl+Alt+Q`**, or run:
```bash
python crimson_eye.py --stop
```

**Wallpaper Global Hotkeys:**
| Hotkey | Action |
|---|---|
| `Ctrl + Alt + B` | Blink |
| `Ctrl + Alt + G` | Glitch burst |
| `Ctrl + Alt + P` | Pause / Resume rendering |
| `Ctrl + Alt + Q` | Exit live wallpaper cleanly |

### Standalone Window Mode
Double-click **`run_crimson_eye.bat`** or run:
```bash
python crimson_eye.py
```

**Window Controls:**
| Input | Action |
|---|---|
| `Space` / `LMB` | Blink |
| `G` | Glitch burst |
| `F11` / `F` | Borderless fullscreen |
| `[` / `]` | Smaller / larger ASCII glyphs |
| `Q` | Scene supersampling quality (`0.75x / 1x / 1.5x / 2x`) |
| `Esc` | Exit fullscreen / Quit |

**CLI Options:**
- `--wallpaper` — attach behind desktop icons
- `--all-monitors` — span across the full virtual desktop
- `--stop` — cleanly stop a running live wallpaper
- `--fullscreen` — start in borderless fullscreen
- `--fps 60` — target frame rate cap
- `--quality 1.0` — scene supersampling (`0.75`, `1.0`, `1.5`, `2.0`)

## License

MIT License — see [LICENSE](LICENSE).
