# Prusa CORE One INDX — Pressure Advance Calibration Generator

A standalone, browser-based G-code generator for calibrating **Pressure Advance (`M572`)** on each toolhead of a **Prusa CORE One with the INDX toolchanger upgrade** (both **4-toolhead** and **8-toolhead** configurations).

Runs completely offline as a single self-contained HTML file (`core-one-pa-calibrator.html`) with zero dependencies.

---

## Features

- **4T & 8T INDX Support**: Switch between `COREONE_INDX4T` (Extruders 1–4 / `T0`–`T3`) and `COREONE_INDX8T` (Extruders 1–8 / `T0`–`T7`). Generates full Prusa Buddy per-tool metadata so tool mapping, `G427` calibration, and the INDX cleaning station stay strictly on your chosen toolhead.
- **7 Filament Presets**: One-click defaults for **PLA**, **PETG**, **PCTG**, **ABS**, **ASA**, **TPU**, and **PC** following PrusaSlicer CORE One profiles (nozzle temp, bed temp, chamber target, fast speed, retraction/wipe, and PA sweep range). Every value remains freely editable.
- **Native Prusa Pressure Advance (`M572`)**: Steps `M572 S<value>` across a configurable range (`Start PA` → `Finish PA` by `Step`) with slow → fast → slow speed transitions (default 20 mm @ 30 mm/s → 40 mm @ 220 mm/s → 20 mm @ 30 mm/s).
- **Clean Printing & Easy Sheet Removal**:
  - 2-loop priming skirt to stabilize nozzle pressure before the pattern starts.
  - Left and right anchor bars to keep line ends stuck to the build sheet.
  - PrusaSlicer-style **wipe-while-retracting** (`;WIPE_START` / `;WIPE_END`) and low travel Z-lift to minimize stringing.
  - Configurable **Printed PA Labels**: choose **None**, **First & Last** only, or **All Values**.
- **Interactive 2D Build Plate Preview**: Live visualization of the `248 × 205 mm` CORE One bed, color-coded slow/fast segments, transition reference ticks, printed labels, and the `M555` Mesh Bed Leveling probe area.

---

## Quick Start

1. Download or clone this repository and open **`core-one-pa-calibrator.html`** in any modern web browser.
2. Select a **Filament Preset** (PLA, PETG, PCTG, ABS, ASA, TPU, or PC) or enter your own temperatures.
3. Choose your **INDX Configuration** (**4-Toolhead** or **8-Toolhead**) and select the **Extruder / Toolhead** you want to calibrate.
4. Set your **Start PA**, **Finish PA**, and **Step** values, and choose your preferred **Printed PA Labels** mode (`None`, `First & Last`, or `All Values`).
5. *(Optional)* Expand **Advanced Print & Pattern Settings** to adjust nozzle diameter, high-flow flag, layer height, line width, segment lengths/speeds, test acceleration, retraction/wipe, or chamber temperature.
6. Click **Download .gcode** (or **Copy G-code**) and send the file to your CORE One via Prusa Connect, PrusaLink, or USB.

---

## Default Filament Presets

| Filament | Print Temp | Bed Temp | Chamber Target | Fast Speed | Retract / Pre-Wipe | Default PA Sweep (Step) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **PLA** | 215 °C | 60 °C | 20 °C | 220 mm/s | 0.8 mm / 70% | 0.000 → 0.060 (0.005) |
| **PETG** | 250 °C | 85 °C | 35 °C | 220 mm/s | 1.6 mm / 20% | 0.000 → 0.080 (0.005) |
| **PCTG** | 255 °C | 90 °C | 40 °C | 220 mm/s | 1.6 mm / 20% | 0.000 → 0.080 (0.005) |
| **ABS** | 255 °C | 100 °C | 55 °C | 220 mm/s | 0.8 mm / 70% | 0.000 → 0.060 (0.005) |
| **ASA** | 260 °C | 105 °C | 55 °C | 220 mm/s | 0.8 mm / 70% | 0.000 → 0.060 (0.005) |
| **TPU** | 220 °C | 50 °C | 20 °C | 80 mm/s | 1.2 mm / 20% | 0.000 → 0.160 (0.010) |
| **PC** | 275 °C | 115 °C | 55 °C | 200 mm/s | 0.8 mm / 70% | 0.000 → 0.060 (0.005) |

---

## How to Read Your Calibration Print

1. **Locate the transition lines**: Use the two vertical reference tick marks above the top line to sight straight down the **Slow → Fast** (left) and **Fast → Slow** (right) transitions across every line.
2. **Compare line uniformity**:
   - **PA too low**: Thinning/under-extrusion right after accelerating (left transition) and bulging/blobbing when decelerating (right transition).
   - **PA too high**: Gaps, breaks, or pinched spots at the speed transitions.
   - **Optimal PA**: The line with the most consistent, uniform width straight through both transitions.
3. **Fine-tune (optional)**: Run a second narrow sweep around your best value with a smaller step (e.g., `0.002`) to dial it in precisely.
4. **Apply in PrusaSlicer**:
   - Switch PrusaSlicer to **Expert** mode.
   - Open **Filament Settings → Custom G-code → Start G-code**.
   - Set or update `M572 S<value>` (for example, `M572 S0.045`).

---

## Notes & Safety

- Always verify the selected **extruder**, **nozzle diameter / High-Flow setting**, and **temperatures** match the hardware and filament loaded on your printer before starting a print.
- Keep an eye on the first layer as the priming skirt prints, especially when testing a new material or temperature.
