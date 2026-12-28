<p align="center">
  <img src="screenshots/icon.png" width="96" alt="SigModdER icon">
</p>

<h1 align="center">SigModdER — SDM3055X-E 16R1 mod</h1>

<p align="center">
  Themes, 7-digit readout, 50-segment bar graph, configurable diode and continuity buzzers,<br>
  per-mode limits and a standalone web panel — packaged in a Windows deployment tool.<br>
  Темы, 7 разрядов, 50-сегментный барграф, настраиваемые пищалки, лимиты по режимам и веб-панель — в комплекте с утилитой установки для Windows.
</p>

<p align="center">
  <a href="#english">English</a> · <a href="#русский">Русский</a>
</p>

<p align="center">
  <b>Download / Скачать:</b>
  <a href="https://github.com/diesel336/SigModdER/releases/latest">latest release / последний релиз</a>
</p>

---

## English

> **Short version.** The release archive contains a Windows utility (`SigModdER_<version>.exe`),
> the mod build for the instrument (`mods/`) and the web-panel daemon (`web/`). The utility
> prepares a USB drive, guides the 15R1 → 16R1 firmware update if needed, opens protected telnet, enables DHCP,
> makes a backup, installs the mod, installs/removes the web panel, edits the mod settings and
> returns the instrument to stock without reflashing. Calibration is **never** modified.

---

## Contents

1. [What is inside the archive](#1-what-is-inside-the-archive)
2. [Screenshots: stock vs mod](#2-screenshots-stock-vs-mod)
3. [What was changed in the mod](#3-what-was-changed-in-the-mod)
   - [3.1 Themes and UI](#31-themes-and-ui)
   - [3.2 Seven-digit display and 50-segment bar graph](#32-seven-digit-display-and-50-segment-bar-graph)
   - [3.3 Limits: per-mode storage and correct units](#33-limits-per-mode-storage-and-correct-units)
   - [3.4 Diode and continuity buzzers](#34-diode-and-continuity-buzzers)
   - [3.5 Dual window and milliohm](#35-dual-window-and-milliohm)
   - [3.6 Reliability and stock bug fixes](#36-reliability-and-stock-bug-fixes)
   - [3.7 Mod settings (sdm_mod.xml)](#37-mod-settings-sdm_modxml)
4. [SigModWeb: web panel](#4-sigmodweb-web-panel)
5. [SigModdER: deployment tool](#5-sigmodder-deployment-tool)
6. [Installation](#6-installation)
7. [Verification and checksums](#7-verification-and-checksums)
8. [Rollback and recovery](#8-rollback-and-recovery)
9. [Limitations and notes](#9-limitations-and-notes)
10. [Credits and disclaimer](#10-credits-and-disclaimer)

---

## 1. What is inside the archive

The release is a single ZIP archive. The mod build and the web panel are **two separate folders**:
they are shipped next to the EXE, not embedded into it, so either of them can be updated
independently.

The ZIP is attached to the repository's **Releases** (see the download link at the top); it is
not stored in the Git tree because GitHub does not accept files larger than 100 MB. This
repository contains the README and the screenshots.

```text
SigModdER_<version>.zip
├─ SigModdER_<version>.exe                   Windows deployment tool (one EXE, no Python needed)
├─ README.txt                              tool manual (English + Russian)
├─ mods/
│  └─ <YYYYMMDD-HHMM>_<md5-8>_<name>.app   instrument mod build (current)
└─ web/
   └─ SigModWeb_<version>                  web panel daemon (ARM ELF, sdmwebd)
```

Here `<version>` is the actual suffix of the release (for example `beta03`); the real names
are always shown on the Releases page and inside the archive.

| Component | File | What it is |
|---|---|---|
| **Deployment tool** | `SigModdER_<version>.exe` | Windows GUI wizard and manager: USB drive, firmware update instructions, telnet, DHCP, backup, mod installation, web panel, `sdm_mod.xml` editor, rollback. |
| **Mod** | `mods/<YYYYMMDD-HHMM>_<md5-8>_<name>.app` | Patched `sdm_mod.app` for the instrument. Replaces the running application; stock `sdm.app` stays on the instrument as a rollback copy. |
| **Web panel** | `web/SigModWeb_<version>` | Static ARM binary `sdmwebd` (~209 KB): HTTP + SSE + SCPI bridge. Installed to the instrument separately from the mod. |

**How it fits together**

```text
  Windows PC (LAN only)                         SDM3055X-E (16R1)
  ┌────────────────────────────┐   LAN: telnet 23   ┌────────────────────────────┐
  │ SigModdER_<version>.exe    │   SCPI 5025        │ sdm_mod.app  ◀ mod         │
  │ wizard · backup · mods     │   HTTP 80          │ sdmwebd      ◀ web panel   │
  │ web · XML settings         │ ─────────────────▶ │ sdm_mod.xml  ◀ settings    │
  └────────────────────────────┘                    │ DMM_calibration.xml        │
                                                    │ (never touched)            │
  USB flash drive (FAT32) ── ADS files ──▶ Firmware Update on the instrument
```

PC ↔ instrument communication is **LAN only**; a USB cable between the PC and the instrument
is not used. The USB flash drive is only needed to pass the firmware ADS files to the
instrument's *Firmware Update* (see [Requirements](#requirements) below).

**Key properties**

- **LAN only between PC and instrument:** the PC connects to the instrument over the local
  network — telnet (port 23), SCPI (port 5025) and HTTP (port 80, when the web panel is
  installed). No USB cable between the PC and the instrument is used.
- **USB flash drive (FAT32)** is only needed to carry the firmware ADS files to the
  instrument's *Firmware Update*; the wizard prepares it on the PC.
- **Full update path: 15R1 → 16R1.** For this flow the instrument must be on **15R1** first:
  the wizard prepares the USB drive with `16R1_15TO16.ADS` (the official 16R1 with
  `product_id` changed 11501 → 11500) and explains how to flash it to 16R1 via *Firmware
  Update*; the wizard itself does **not** flash the firmware — the update is started on the
  instrument by the user. The mod is built for **2.02.01.16R1**; if the instrument is already
  on 16R1, the 15R1 → 16R1 step is skipped.
- The mod is a single `.app` file with patches only; the measurement algorithms, ADC, SPI,
  calibration data and serial number are not rewritten.
- The web panel does not patch `sdm.app` / `sdm_mod.app`: it reads telemetry passively from
  `/proc/<pid>/mem` and sends SCPI commands only when a button is clicked.
- Calibration status is shown by the tool (file, MD5, segments, SCPI reading) and is never
  overwritten. On the reference unit the calibration file MD5 is
  `a308404dab413150cdaa734804e8900c`.

---

## 2. Screenshots: stock vs mod

### Stock 16R1

| Stock Number screen | Stock Bar display |
|---|---|
| <img src="screenshots/stock_number.png" width="480" alt="Stock 16R1 Number screen"> | <img src="screenshots/stock_bar.png" width="480" alt="Stock 16R1 Bar display"> |
| Stock layout in stock colours: yellow-on-black header, no bar graph in Number mode. | Stock bar screen: a separate display mode with a boxed bar and range labels. |

### Mod build

| Stock colours theme (7 digits + bar) | Dark theme |
|---|---|
| <img src="screenshots/mod_stock_theme.png" width="480" alt="Mod: stock colours, 7 digits and 50-segment bar"> | <img src="screenshots/mod_dark_theme.png" width="480" alt="Mod: dark theme, 7 digits and white bar graph"> |
| Stock colours, same layout as stock — but with 7 digits and the 50-segment bar in the Number screen. | Dark theme: cyan header, white digits, white 50-segment bar, rounded softkeys. |

| Light theme | Limits in light theme |
|---|---|
| <img src="screenshots/mod_light_theme.png" width="480" alt="Mod: light theme"> | <img src="screenshots/mod_limits_light.png" width="480" alt="Mod: light theme with Limits enabled"> |
| White background, black digits, rounded dark softkeys; the same reading layout and bar. | Light theme with Limits enabled: the status line and limits are readable; the black status bar is on the white background. |

| Stock Dual window (2W) | Mod Dual window (2W, mΩ) |
|---|---|
| <img src="screenshots/stock_dual_2w.png" width="480" alt="Stock 16R1: Dual window, 2W resistance"> | <img src="screenshots/mod_mohm_dual.png" width="480" alt="Mod: Dual window with milliohm reading"> |
| Stock: the second reading is `000.537 Ω` — no milliohm formatting. | Mod: below 1 Ω in the 200 Ω range the second reading is `538.5883 mΩ`. |

### Continuity, diode and temperature (single screens)

| Continuity | Diode | Temperature |
|---|---|---|
| <img src="screenshots/mod_cont.png" width="320" alt="Mod: continuity"> | <img src="screenshots/mod_diode.png" width="320" alt="Mod: diode"> | <img src="screenshots/mod_temp.png" width="320" alt="Mod: temperature"> |
| Continuity (open): bar, threshold and softkeys. | Diode (open): bar and threshold. | Temperature: 7 digits. |

<p align="center">
  <img src="screenshots/mod_trend_light.png" width="480" alt="Mod: trend chart in light theme"><br>
  <em>Trend chart in the light theme.</em>
</p>

### SigModWeb: web panel (current page)

| Desktop, English | Settings dialog, English |
|---|---|
| <img src="screenshots/web_main_en.png" width="520" alt="SigModWeb main page, English"><br><em>Main page</em> | <img src="screenshots/web_settings_en.png" width="520" alt="SigModWeb mod settings, English"><br><em>Mod settings</em> |
| <img src="screenshots/web_graph_en.png" width="520" alt="SigModWeb graph"><br><em>Graph</em> | <img src="screenshots/web_stats_en.png" width="520" alt="SigModWeb statistics"><br><em>Statistics</em> |
| <img src="screenshots/web_diode_buffer_en.png" width="520" alt="SigModWeb DIODE measurement buffer"><br><em>DIODE buffer</em> | <img src="screenshots/web_diode_open_en.png" width="520" alt="SigModWeb DIODE open"><br><em>DIODE open</em> |

<p align="center">
  <img src="screenshots/web_hold_en.png" width="520" alt="SigModWeb Hold"><br>
  <em>Hold: freezes the reading on the page and on the instrument.</em>
</p>

<p align="center">
  <img src="screenshots/web_mobile_en.png" width="300" alt="SigModWeb on a phone"><br>
  <em>Adaptive layout on a phone.</em>
</p>

| Real device captures (Russian UI) | |
|---|---|
| <img src="screenshots/web_real_dcv_ru.png" width="520" alt="Real SigModWeb DCV page"> | <img src="screenshots/web_real_diode_open_ru.png" width="520" alt="Real SigModWeb DIODE open"> |
| Real DCV page with a negative reading. | Real DIODE page: `open` is detected from the `dv` flag. |

<p align="center">
  <img src="screenshots/web_diode_buffer_export.png" width="860" alt="SigModWeb DIODE buffer exported as PNG"><br>
  <em>DIODE measurement buffer exported to PNG directly from the web page (CSV export is also available).</em>
</p>

More web views: [main page in Russian](screenshots/web_main_ru.png) ·
[settings dialog in Russian](screenshots/web_settings_ru.png) ·
[range menu](screenshots/web_range_menu_ru.png).

---

## 3. What was changed in the mod

The build in the archive is the 16R1 mod build: the unified base, the UI extension
(`ui_ext`) and the plus-sign option (`plus_sign`). The exact file name and MD5 are shown in
the tool and in the `mods/` list.

| | Stock 16R1 | Mod build |
|---|---|---|
| Number screen | stock digit layout (speed-dependent) | **7 digits** (5/6/7 selectable per speed); sign does not move digits |
| Positive sign | positive values have a blank leading position | **explicit `+`** in the main DCV/DCI/TEMP readout; `+` and `−` share the same fixed slot, digits do not move; can be disabled (`<plus>0</plus>`) |
| Bar graph | separate “Bar” display mode only | **50-segment bar in the Number screen** (DCV bipolar and 9 functions unipolar) |
| Colours | stock yellow/black | **stock / dark / light** themes; language key toggles the theme |
| Limits | common, units lost after reboot | **per-mode slots**; 600 mV / 0.7 V survive reboot |
| Diode buzzer | one sound | **4 zones by \|V\|**, 4 sounds, zone 4 can be off; open/OL silent |
| Continuity | threshold beep | optional **short-search beeper** (accelerating pulses → rising tone → 1 kHz confirmation) |
| Dual | two readings | **mΩ** for 200 Ω, 2W/4W, \|R\| < 1 Ω; bar hidden in Dual |
| EasyDMM-X 2W | flickers with “no data” dots | fixed |
| Config auto-save | ~60 s | **~5 s** |
| DIODE open | last reading / full bar | **`open`** with a full bar on the instrument; the web page also shows `open` |

### 3.1 Themes and UI

- **Three themes** in runtime, no reboot needed:
  - `stock` — stock colours and stock language switching (EN/CN);
  - `dark` — black background, cyan header/lines, white digits, orange softkey labels;
  - `light` — white background, black digits, cyan header, rounded dark softkeys.
- **Theme switching:** the language key on the instrument now toggles the theme when
  themes are enabled (`<theme>0|1|2</theme>`), or use the web panel / SigModdER settings.
- **Rounded softkeys** in both themes: top corners 4/2/1/1 px, body down to the screen bottom,
  subtle 2 px border (dark: `0x505050`, light: `0x202020`); geometry of stock buttons is kept.
- **Readability:** the value is right-aligned; the sign (`+` or `−`) occupies its own fixed
  slot and never shifts the digits. In DCV, DCI and TEMP positive values (including zero)
  show an explicit `+` in the same slot as the minus (compact glyph matched to the minus
  width); other modes keep the stock blank/`−` style. The plus sign can be turned off in
  the settings (`<plus>0</plus>`). (Grey leading zeros were an intermediate colour
  experiment and are not part of the current build.)
- **Accents:** header, separators and bar use the cyan/white palette; the Fail state stays red.
  LCD R/B channel order is corrected for the themed modes, so the panel shows the intended
  cyan header, orange labels and white digits.
- **Menu/input safety:** Limits input fields stay dark with white text in the light theme;
  Dual windows and fields remain readable.

### 3.2 Seven-digit display and 50-segment bar graph

- **Bar graph directly in the Number screen** — no need to switch the instrument to the
  separate stock “Bar” display mode.
  - 50 columns, 5 px wide, 9 px pitch; tall ticks every 10, medium every 5.
  - **DCV is bipolar** (±1.2 × range, 25 columns per half, centre between columns 24/25).
  - ACV, DCI, ACI, 2W/4W RES, CAP, CONT, DIODE are **unipolar** 0 → 1.2 × range
    (`abs(value)`); DIODE full scale 4.0 V, CONT 2000 Ω.
  - Overload/open → full bar (50 columns; for DCV bipolar, 25 columns on the sign side);
    DIODE open is detected by the `cfg_diode_t` valid flag (`dv`), not by a stale reading.
  - The bar is hidden automatically in **Dual** mode and in menus/pop-ups; after closing them it
    comes back. In the stock “Bar” display mode the native bar screen is still available.
- **Digit count per speed** (DCV, ACV, DCI, ACI, Ω 2W/4W):
  - default **7 / 7 / 7** (Slow / Middle / Fast); selectable **5 / 6 / 7** in the web panel or
    in `sdm_mod.xml` (`<display><slow>7</slow><mid>7</mid><fast>7</fast></display>`);
  - the “stock” precision column in the settings dialog shows 6/5/5 for reference.
- **Explicit plus sign** in DCV, DCI and TEMP: non-negative values (including zero) show
  `+`, negative values show `−`; the sign sits in the fixed slot left of the digits and is
  implemented with a compact plus glyph whose width/advance match the minus. Digits stay
  right-aligned and do not move when the sign changes. Switchable via `<plus>0</plus>`.
- **Bar overlay is draw-only:** it is rendered into the GUI back buffer before the stock
  `lcd_paint` copies the frame to the framebuffer; ADC, SPI, timings, calibration and the
  measurement buffer are untouched. No flicker, no extra SCPI traffic.

### 3.3 Limits: per-mode storage and correct units

- **Per-mode limits:** switch, beeper and low/high values are stored separately for each mode
  in `/usr/bin/siglent/usr/config/sdm_limits.bin` (slot `mode × 0x30`, magic `SDML`).
  Switching DIODE 0.6 / 0.7 V → CAP → DIODE keeps the diode values in volts, not in
  millifarads.
- **Units fix:** limits are saved in a normalised unit and restored correctly — 600 mV /
  700 mV no longer become 0 / 700 V after a reboot.
- **Buzzer policy:** Pass → double beep; Fail → continuous tone; open/OL → silent. The stock
  `alarm_short` in the measure path is disabled so there is no extra chirp when probes are
  removed, and the sound is produced by a separate `sdm_bpr` task so CONT/DIODE stay responsive.
- **Stability:** the per-mode limits code no longer corrupts the return address on mode
  change (the SIGSEGV in `set_current_measure_mode` is fixed); the limits file is kept in sync
  with the XML on reload.

### 3.4 Diode and continuity buzzers

**Diode buzzer — 4 zones by |V|** (defaults, in mV):

| Zone | Range | Default sound | Notes |
|---|---|---|---|
| 1 | 0 … `cont_max` (100 mV) | continuous | stock behaviour |
| 2 | `cont_max` … `double_max` (1000 mV) | double beep | |
| 3 | `double_max` … `single_max` (3000 mV) | single beep | |
| 4 | `single_max` … `triple_max` (4000 mV) | triple beep | can be disabled (`zone4_en = 0`); above zone 3 is then silent |

- Any of the four zones can use any sound: `1` continuous, `2` double, `3` single, `4` triple
  (e.g. `1 2 4 3` is valid); the fields set the **upper** boundary in mV and must increase:
  `0 < z1 < z2 < z3 < z4 ≤ 4000`.
- Open / OL is always silent; with Limits on, the limits sound has priority.
- Beeper and volume settings of the instrument apply.
- All thresholds are read from `sdm_mod.xml` and can be changed live from the web panel or
  SigModdER — the application picks up the file in about 0.5 s.

**Continuity short-search beeper** (optional, `<cont_search>1</cont_search>`):

- In CONTINUITY, `Threshold` becomes the **upper search limit**:
  - above threshold → silent;
  - threshold … 1 Ω → accelerating pulses (the closer to 1 Ω, the shorter the interval);
  - 1 Ω … 0.1 Ω → continuous tone with rising pitch as resistance drops to 0.1 Ω;
  - below 0.1 Ω → the stock 1 kHz confirmation tone.
- Beeper and volume settings apply; while **Limits** is on the search beeper is muted
  (limits controls the sound). Off by default in a clean XML; enable it in Settings.

### 3.5 Dual window and milliohm

- **Dual** (second measurement in the right-hand box): the bar graph is hidden so it does not
  overlap the second reading; after leaving Dual the bar returns.
- **mΩ formatting:** for 2W/4W resistance in the 200 Ω range with `|R| < 1 Ω`, the Dual reading
  is shown in **mΩ** (`× 1000`, real `mΩ` symbol); all other modes/ranges use stock formatting.
- Fixed the old freeze when choosing the second measurement in Dual (the limits cave was
  overwriting the mΩ code); mΩ was restored and verified in both themes.

### 3.6 Reliability and stock bug fixes

- **EasyDMM-X 2W flicker:** in 2-wire resistance, `SENS:RES:RANG?` triggered an extra UI
  refresh; combined with `R?` emptying the measurement buffer it produced “no data” dots.
  The extra call is removed (4-byte NOP) — same as the 4W handler; measurement/ADC/calibration
  are untouched. Verified with a live EasyDMM-X.
- **False full bar at `status = -102`:** “no data” is no longer treated as overload/open; the
  last displayed value is kept, so the bar no longer fills to 100 % while measuring a resistor.
- **DIODE open:** a dedicated valid flag (`cfg_diode_t + 0x180` = `0x7ac108`) is exposed; the
  display shows `open` and the bar is full; the web panel receives the same flag as `dv`.
- **Faster config auto-save:** the config write tick was reduced from 706 to 59 main-loop
  cycles (≈60 s → ≈5 s at 85 ms); FUNC, limits, REL/NULL and other settings survive a quick
  power cycle (worst case ≈5 s of changes can be lost).
- **Per-mode limits crash fix** and the **units fix** described in 3.3.
- **No calibration writes:** `firmdata0/DMM_calibration.xml` is verified before/after; the
  reference MD5 is `a308404dab413150cdaa734804e8900c`.

### 3.7 Mod settings (sdm_mod.xml)

The shared settings file on the instrument is
`/usr/bin/siglent/usr/config/sdm_mod.xml`. It is written atomically by SigModdER or `sdmwebd`
and read by the app in the `sdm_bpr` task every ~0.5 s.

```xml
<?xml version="1.0" encoding="utf-8"?>
<mod>
  <theme>2</theme>                     <!-- 0 stock, 1 dark, 2 light -->
  <ui><lang>en</lang><stats>0</stats></ui>
  <display><slow>7</slow><mid>7</mid><fast>7</fast></display>
  <cont_search>0</cont_search>         <!-- 1 = continuity short-search beeper -->
  <plus>1</plus>                       <!-- 1 = explicit + in DCV/DCI/TEMP, 0 = off -->
  <buzzer>
    <cont_max>100</cont_max>           <!-- zone 1 upper limit, mV -->
    <double_max>1000</double_max>      <!-- zone 2 upper limit, mV -->
    <single_max>3000</single_max>      <!-- zone 3 upper limit, mV -->
    <triple_en>1</triple_en>           <!-- legacy zone-4 enable; zone4_en has priority -->
    <triple_max>4000</triple_max>      <!-- zone 4 upper limit, mV -->
    <sound1>1</sound1>                 <!-- 1 continuous, 2 double, 3 single, 4 triple -->
    <sound2>2</sound2>
    <sound3>3</sound3>
    <sound4>4</sound4>
    <zone4_en>1</zone4_en>             <!-- 0 = zone 4 disabled -->
  </buzzer>
</mod>
```

The old single-byte `usr/config/sdm_theme` file is still read as a fallback if the XML is
missing. `lang` and `stats` are web-panel preferences; `slow/mid/fast`, `cont_search` and
`plus` are read by the UI extension; `buzzer` is read by the mod. The file must stay ≤ 511 bytes.

---

## 4. SigModWeb: web panel

A standalone web interface served by the instrument itself. It is installed by SigModdER from
the `web/` folder as `/usr/bin/siglent/usr/webui/sdmwebd` (autostart in `product_start.sh`,
mDNS host `sdm.local`).

```text
http://<instrument-ip>/        or        http://sdm.local/
```

**Design**

- **Vector screen:** the SVG instrument screen is drawn from telemetry; it stays sharp on a
  phone, a 4K monitor and any zoom level — it is not a mirrored framebuffer image.
- **Passive telemetry:** `sdmwebd` reads the same fields the app uses from
  `/proc/<pid>/mem` every 80 ms (read-only). It does not poll SCPI for display and does not
  drain the measurement buffer.
- **Commands only on click:** buttons send short text commands to `POST /cmd`; the daemon
  forwards them as SCPI to `127.0.0.1:5025`. After each command it restores continuous
  triggering (`TRIG:SOUR IMM`, `TRIG:COUN INF`, `INIT`), so the instrument does not freeze in
  “single trigger”. The SCPI socket closes after 8 s of inactivity so EasyDMM/SCPI can be used
  again.
- **Lightweight:** one static ARM binary (~212 KB), single-threaded, RSS ≈ 180 KB, ≈ 1 % CPU
  with an open browser page.
- **No authentication** — run it only on a trusted LAN.

**Features**

- **Live screen:** header, function banner, 7-digit value, unit, `overload` / `open` /
  no-data states, 50-segment bar graph (bipolar DCV, unipolar others), range label, six
  softkeys. The value is right-aligned with a fixed sign slot: in DCV, DCI and TEMP it shows
  `+` or `−` (when the plus option is on), the sign is drawn as a compact glyph matching the
  minus width, and the digits do not jump when the sign appears or changes.
- **12 functions** in one compact row: DCV, ACV, DCI, ACI, Ω 2W, Ω 4W, CAP, CONT, DIODE, FREQ,
  PERIOD, TEMP.
- **Softkeys / menus:** Range (exact range lists, Auto + manual), Speed (Slow/Middle/Fast),
  Filter, Input Z (10 MΩ / 10 GΩ in DCV 200 mV and 2 V manual ranges), REL, Freq/Period.
  For CONT/DIODE: Beeper, Threshold, Volume. Voltage/current ranges, REL/NULL and frequency
  unit are handled as on the instrument.
- **Inline Threshold editor:** click `Threshold` on the CONT/DIODE screen to turn the softkey
  itself into an input field (CONT 0…2000 Ω, DIODE 0.000…4.000 V; Enter/blur applies, Esc
  cancels, invalid values are highlighted).
- **Hold:** freezes both the web page and the instrument (`ABOR`); releasing sends
  `TRIG:SOUR IMM` + `TRIG:COUN INF` + `INIT`. A function change releases Hold automatically.
- **Graph (“Graph”):**
  - browser-side ring buffer up to 100,000 points (≈ 2 h at 12.5 Hz), plotted only in the
    browser; window `mm:ss` from 01:00 to 120:00 (default 01:00);
  - min/max decimation preserves spikes; auto or manual Y scale; independent of the data
    rate the graph scrolls in real time;
  - export the visible window to **CSV** or **PNG**; clear.
- **Statistics (“Stats”):** Min, Avg, Max, StdDev, P-P and reset. When the instrument is in
  DIODE the button becomes **Buffer** and collects one entry per diode measurement event.
- **DIODE buffer (“Buffer”):** chips with measurement index and value, colour-coded by zone;
  **CSV / PNG** export of the whole buffer; Clear. The exported PNG is a ready-to-share
  “SigModWeb · DIODE buffer” picture (see the screenshot above).
- **English / Russian** interface switch (EN/RU in the header); interface language is stored
  in `sdm_mod.xml` (`<lang>`).
- **Mod settings** (gear icon):
  - Appearance: Themes on/off, Dark / Light;
  - Digits by speed: Slow / Mid / Fast → 5 / 6 / 7 (base stock values 6/5/5 shown for
    reference; default 7/7/7);
  - Short search in CONTINUITY: on/off (Threshold is the upper search limit);
  - Plus sign in the main DCV/DCI/TEMP readout: on/off (`+` instead of the blank positive
    sign; `+` and `−` stay in the same slot and the digits do not move);
  - Diode beeper zones: 4 zones with boundaries in mV, any sound per zone
    (Continuous / Double / Single / Triple), zone 4 on/off.
  Saving writes `sdm_mod.xml` atomically; no reboot, the app applies it in ~0.5 s.
- **Stock 16R1:** the panel can be installed on stock firmware too; the page and controls
  work, while mod settings are hidden (`mod=0` in SSE).
- **Adaptive layout** for desktop and phone; touch-friendly buttons; no external resources
  required (the page is embedded in the daemon).

**What is intentionally not in the web panel:** the instrument's special screens (Limits
menu, native Statistics display, Dual, trend/histogram/bar display, scanner, probe hold,
setup menus). The web panel shows the Number screen, its own graph/stats/buffer and the main
softkeys.

**Manual operations** (if you do not use the tool; all paths on the instrument):

```sh
# remove / restart the daemon manually
killall sdmwebd 2>/dev/null
cd /usr/bin/siglent/usr/webui && setsid ./sdmwebd >/tmp/sdmwebd.log 2>&1 < /dev/null &
```

SigModdER’s “Web panel” card can check, install/reinstall, open and remove the panel. Removal
stops `sdmwebd`, removes autostart and mDNS, and restores the original avahi configuration.

---

## 5. SigModdER: deployment tool

`SigModdER_<version>.exe` is a single-file Windows application (Tkinter, Python and assets
bundled; no Python or Internet needed on the target PC). UI language: English / Russian
(selected on first start, switchable in the header).

<p align="center">
  <img src="screenshots/tool_main.png" width="680" alt="SigModdER main window"><br>
  <em>SigModdER main window (English UI): calibration status, web panel, mod folder and actions.</em>
</p>

<p align="center">
  <img src="screenshots/tool_language.png" width="360" alt="SigModdER language chooser"><br>
  <em>First launch: English or Русский.</em>
</p>

**5-step wizard**

1. **USB drive** — detects removable USB drives, checks FAT32 + MBR and offers to format an
   unsuitable drive (UAC; all data erased). Copies three files (MD5-checked):
   - `16R1_ORIG.ADS` — original 16R1 (`product_id` 11501), for an instrument already on 16R1
     or for returning to clean stock;
   - `16R1_15TO16.ADS` — the same 16R1 with `product_id` 11500, for updating 15R1 → 16R1
     (the user flashes it on the instrument via *Firmware Update*);
   - `16R1_TELNET.ADS` — temporary protected telnet activator (900 s, ports 23/2323,
     root / `ding123` via `/bin/login`).
   You can skip step 1 if a prepared USB drive is already connected.
2. **Clean 16R1** — flash `16R1_15TO16.ADS` (for 15R1) or `16R1_ORIG.ADS` (for 16R1) on the
   instrument via *Firmware Update*; the wizard explains the steps, then confirm the checkbox.
   (Calibration and serial number are preserved.)
3. **Network / DHCP check** — enable DHCP on the instrument (or set a static IP in the PC’s
   subnet). The wizard finds the instrument via SCPI (`*IDN?`, port 5025) or checks the
   entered IP. Telnet is still closed on clean 16R1 — that is normal.
4. **Temporary telnet** — run `16R1_TELNET.ADS` on the instrument and **do not reboot** it.
   Wait until the update progress stops at **90 %** — only then telnet opens; the wizard waits
   up to 2 minutes (the port stays closed at 10–80 %).
5. **Auto setup and mod** — the wizard first makes a **backup ZIP** to `backups\<serial>\`,
   installs BusyBox (internal component for `telnetd`/`httpd`), activates protected telnet,
   enables DHCP, reboots and checks the instrument via SCPI. After the check the panel is in
   Remote mode: press **Shift (Local)** on the instrument. Then select a build from `mods/`
   and click **Install selected mod**: the wizard uploads it, reboots and checks it; again
   press Shift (Local) when prompted.

**Main window**

- Connection card: IP, SCPI status, serial number, telnet/DHCP/BusyBox/mod chips.
- **Calibration status** line: file, MD5, segments, SCPI reading — always visible; the
  calibration file is never overwritten.
- **Web panel** card: Check, Install/Reinstall, Open in browser, Remove; status/version chip.
- **Mod settings (XML)…**: edits `sdm_mod.xml` in the same style as the web settings dialog
  (appearance, digits by speed, continuity short search, diode buzzer zones).
- Actions: **Take backup** (ZIP), **Install selected mod**, **Return to stock without
  flashing**; manual “Activate telnet” and “Enable DHCP” are hidden under *Advanced*.
- Log panel with packet MD5 checks and connection log; window is resizable and scrolls on
  small monitors.

**Folders `mods/` and `web/`**

- `mods/` — external folder, **not embedded** in the EXE. Build name format is mandatory:
  `YYYYMMDD-HHMM_<first 8 hex MD5>_<name>.app`. The tool checks the date/time and that the
  MD5 matches the filename, shows builds newest-first and installs the selected one. You can
  pick another folder with “Folder…”.
- `web/` — external folder with web panel versions: `SigModWeb_<version>` (ARM ELF only).
  The tool scans versions, shows them newest-first and installs the selected one; if the
  folder is empty it falls back to the built-in version. The version is also shown on the
  page itself.

**Requirements**

- Windows 10/11 x64; PowerShell 5.1 (built-in) for USB checking/formatting; administrator
  rights only for formatting a USB drive (UAC); the folder with the EXE must be writable
  (`backups\`, `logs\`, `data\`); on first launch allow incoming connections in Windows
  Firewall for the private network; no Internet needed on the target PC.
- The EXE is unsigned; Windows SmartScreen may ask for confirmation the first time.

---

## 6. Installation

### Requirements

**Before any action, the multimeter must be on 15R1.** The wizard handles the update to
16R1: it prepares the USB drive with `16R1_15TO16.ADS` and explains the steps; you
start *Firmware Update* on the instrument yourself (the wizard does not flash the
firmware). The mod itself is built for **2.02.01.16R1**, so after this update step the
instrument is on 16R1. If the instrument is already on 16R1, the 15R1 → 16R1 step is skipped.

Before you start, make sure:

1. **LAN:** the PC and the multimeter are connected to the same LAN (Ethernet). The PC talks
   to the instrument only over LAN — telnet (port 23), SCPI (port 5025) and HTTP (port 80,
   when the web panel is installed). No USB cable between the PC and the instrument is used.
2. **USB flash drive:** a FAT32 flash drive (MBR) for the wizard's firmware files
   (`16R1_ORIG.ADS`, `16R1_15TO16.ADS`, `16R1_TELNET.ADS`). The wizard checks FAT32 + MBR
   and can format the drive if needed (UAC, all data is erased). The flash drive is used only
   for the instrument's *Firmware Update*; it is not a PC connection.
3. Windows 10/11 x64; PowerShell 5.1 (built-in) for USB checking/formatting; administrator
   rights only for formatting the USB drive (UAC); the folder with the tool must be writable
   (`backups\`, `logs\`, `data\`); on first launch allow incoming connections in Windows
   Firewall for the private network; no Internet is needed on the target PC.

### Recommended: SigModdER

1. Download the release archive from the **Releases** link at the top and unpack it into any
   writable folder (for example `C:\SigModdER\`). Keep the tool EXE, `mods\` and `web\` next
   to each other.
2. Configure the network: connect the instrument to the LAN and set DHCP or a static IP in the
   same subnet as the PC; the IP shown on the instrument is used for the connection.
3. Run the tool EXE. If the instrument is on 15R1, the wizard prepares the USB drive with
   `16R1_15TO16.ADS` and explains how to flash it on the instrument via *Firmware Update*;
   you perform the flash yourself.
4. Click **Open wizard** and follow the 5 steps (USB → clean 16R1 → network/DHCP check →
   temporary telnet at 90 % → auto setup and mod). When the panel is in Remote mode after the
   SCPI check, press **Shift (Local)** on the instrument.
5. In the wizard, pick the build shown in `mods/` (the latest build is at the top) and click
   **Install selected mod**. Wait for the reboot and SCPI check; press **Shift (Local)**
   again if asked.
6. **Web panel:** in the main window’s “Web panel” card click **Install / Reinstall** (or
   **Check** first). The panel from `web/` is installed with autostart and mDNS; no reboot
   required. Open `http://<ip>/` or `http://sdm.local/` by **Open in browser**.
7. **Mod settings:** click **Mod settings (XML)…** in the tool, or use the gear icon in the
   web panel. Choose the theme (stock / dark / light), digits by speed (5/6/7), continuity
   short-search beeper and diode buzzer zones; **Save** — applied in about 0.5 s.
8. Take a backup first if you want a full snapshot: **Take backup** creates a ZIP in
   `backups\<serial>\`.

> **Note:** If the instrument was already modded and you only want to update the mod, open the
> main window, choose the new `.app` in `mods/` and press **Install selected mod**. The tool
> guarantees protected telnet before installing and checks calibration afterwards.

### Manual installation (experienced users)

If you prefer telnet/SSH, connect to the instrument (temporary telnet via `16R1_TELNET.ADS`),
copy the mod to `/tmp`, then:

```sh
mount -o remount,rw /usr/bin/siglent
cp /usr/bin/siglent/sdm.app /usr/bin/siglent/sdm.app.orig   # keep stock for rollback (if not kept yet)
cp /tmp/<mod-build>.app /usr/bin/siglent/sdm_mod.app
chmod 755 /usr/bin/siglent/sdm_mod.app
# there must be exactly one *.app in /usr/bin/siglent
ls /usr/bin/siglent/*.app
sync
reboot
```

`product_start.sh` starts `./*.app`; keep exactly one `*.app` in `/usr/bin/siglent`
(stock is kept as `sdm.app.orig`). Do not copy the file with mode 644 — the app will not start
without `chmod 755`.

### After installation — quick check

- Instrument: `*IDN?` → `SDM3055X-E 2.02.01.16R1`; `SYST:ERR?` → `0,"No error"`.
- The tool’s green line shows serial, telnet, DHCP, mod and calibration status.
- Open the web panel at the instrument IP or `http://sdm.local/`; the header shows the daemon
  version and live PID.
- Calibration file on the instrument must still be
  `firmdata0/DMM_calibration.xml` with MD5 `a308404dab413150cdaa734804e8900c`.

---

## 7. Verification and checksums

The tool verifies the package files itself: every item is checked against its MD5 and the
result is written to the log. The mod file name contains the first 8 hex digits of its MD5:

```text
YYYYMMDD-HHMM_<first 8 hex MD5>_<name>.app
```

The MD5 of the current release archive is published on the **Releases** page. The reference
files embedded in the tool (stock app and firmware assets) are stable:

| File | Size, bytes | MD5 | Purpose |
|---|---:|---|---|
| stock `sdm.app` 16R1 | 7,731,368 | `2f1be024e255799c84b30c444cc3f415` | rollback reference |
| `SDM3055X-E_2.02.01.16R1.ADS` | 35,127,813 | `c840d3a88b3e426f67c4b7053a0aa56c` | original 16R1 (`16R1_ORIG.ADS`) |
| `2.02.01.16R1.ADS` | 35,127,813 | `9c56df0e465bfe18f7009ee73f54f05d` | 15R1 → 16R1 (`16R1_15TO16.ADS`) |
| `NET.ADS` | 35,656,519 | `0fae8ed55c7c2133b4bf2b2ecb5eb245` | temporary telnet (`16R1_TELNET.ADS`) |

- `sdm_mod.xml` is written atomically; its size is limited to 511 bytes.
- The tool refuses to install a mod whose file name MD5 does not match the file.
- After downloading, compare the archive MD5 with the value on the Releases page:

```powershell
# Windows PowerShell / cmd
Get-FileHash -Algorithm MD5 .\SigModdER_*.zip
certutil -hashfile .\SigModdER_*.zip MD5
```

---

## 8. Rollback and recovery

**Return to stock without reflashing** (recommended)

1. Open SigModdER and connect to the instrument (the tool guarantees protected telnet before
   any operation).
2. Click **Return to stock without flashing**. The tool works even if the mod is hung:
   network and telnet start before `./*.app`; stock is taken from `sdm.app.orig` or from the
   built-in `stock_16R1_sdm.app`; the mod is removed, the filesystem is synced, the instrument
   reboots and is checked. Firmware, telnet, DHCP and calibration are not touched; the
   connection remains and a reminder about **Shift (Local)** is shown.
3. If you want a completely clean 16R1 (reset telnet/DHCP/settings), flash `16R1_ORIG.ADS`
   from the USB drive while the instrument is running. Calibration and the serial number are
   preserved.

**Rollback to a previous mod build**

- Drop any previous `.app` into `mods/` using the same naming rule
  (`YYYYMMDD-HHMM_<md5-8>_<name>.app`) and install it with **Install selected mod**.
- The release archive contains only the current build; earlier builds are not included in
  this release.

**Remove the web panel only**

- “Web panel” card → **Remove**: stops `sdmwebd`, removes autostart and mDNS, restores the
  original avahi configuration. The mod and calibration remain.

**If something goes wrong**

- The instrument remains recoverable over USB: `16R1_ORIG.ADS` (or `16R1_15TO16.ADS` from
  15R1) can be installed via *Firmware Update* without telnet; calibration is preserved.
- The wizard is safe to re-run: it uses protected telnet, takes backups and verifies MD5.

---

## 9. Limitations and notes

- **16R1 only.** The build targets firmware 2.02.01.16R1. The full update flow starts from
  15R1: the wizard prepares the USB drive with `16R1_15TO16.ADS` and explains the steps; you
  start *Firmware Update* on the instrument yourself (it does not run the firmware update
  itself).
- **No calibration or measurement algorithm changes.** The mod is a UI/control patch; the
  measured value chain, ADC and calibration are stock. The SCPI 2W fix only removes an extra
  UI refresh call.
- **Sampling speed is stock:** Slow / Middle / Fast use the stock NPLC behaviour; the mod
  adds 7-digit formatting and lets you select 5/6/7 displayed digits per speed.
- **Bar graph:** available in the Number screen for DCV, ACV, DCI, ACI, 2W/4W RES, CAP, CONT
  and DIODE. TEMP, FREQ and PERIOD stay stock (no overlay bar). The stock “Bar” display mode
  is still available.
- **Web panel telemetry** uses fixed memory addresses of the 16R1 builds. If you later build
  an app with a different memory layout, `sdmwebd` must be rebuilt/rechecked; otherwise the
  page shows “no data” while the instrument keeps working.
- **SCPI port is single-client:** `sdmwebd` keeps the local SCPI socket for up to 8 s after
  the last click, so EasyDMM/SCPI may need to wait a few seconds; after that it disconnects
  and the port is free.
- **No web authentication** — do not expose port 80 to the Internet; LAN only.
- **After each SCPI command** the app briefly restarts acquisition and shows the “no data”
  placeholder for ~1 s; this is normal.
- **Diode/continuity search** depends on the instrument’s Beeper setting; with Beeper Off
  there is no search tone. While Limits is on, the search beeper is muted.
- **The EXE is unsigned** and may trigger SmartScreen; the archive contains no source code
  for the patchers/web daemon, only the ready-to-use binaries.

---

## 10. Credits and disclaimer

- Based on the stock Siglent SDM3055X-E firmware **2.02.01.16R1** and inspired by the EEVblog
  SDM3055 modification ideas (separate 8-digit experiments, digit/colour tricks).
- Huge thanks to everyone who tested builds on real hardware, took screen captures and
  reported behaviour (themes, limits, diodes, web panel).
- **Unofficial project**, not affiliated with or endorsed by Siglent Technologies. Siglent
  and SDM3055X-E are trademarks of their respective owners. Original firmware, ADS update
  files, BusyBox and the stock application remain the property of their owners.
- Use at your own risk. The authors are not responsible for damage to the instrument or for
  incorrect measurements. Always follow electrical safety rules when measuring hazardous
  voltages, and do not expose the web panel to untrusted networks.

<p align="right"><a href="#english">↑ English</a> · <a href="#русский">Русский ↓</a></p>

---

## Русский

> **Коротко.** В архиве лежат утилита для Windows (`SigModdER_<version>.exe`), сборка мода для
> прибора (`mods/`) и демон веб-панели (`web/`). Утилита готовит флешку, при необходимости
> объясняет, как обновить 15R1 → 16R1, открывает защищённый telnet, включает DHCP, снимает
> бэкап, ставит мод, устанавливает/удаляет веб-панель, редактирует настройки мода и
> возвращает сток без перепрошивки. Калибровка при этом **никогда** не изменяется.

---

## Содержание

1. [Что лежит в архиве](#1-что-лежит-в-архиве)
2. [Скриншоты: сток и мод](#2-скриншоты-сток-и-мод)
3. [Что изменено в моде](#3-что-изменено-в-моде)
   - [3.1 Оформление и интерфейс](#31-оформление-и-интерфейс)
   - [3.2 Семь разрядов и 50-сегментный барграф](#32-семь-разрядов-и-50-сегментный-барграф)
   - [3.3 Лимиты: хранение по режимам и правильные единицы](#33-лимиты-хранение-по-режимам-и-правильные-единицы)
   - [3.4 Диодная и поисковая пищалки](#34-диодная-и-поисковая-пищалки)
   - [3.5 Окно Dual и миллиомы](#35-окно-dual-и-миллиомы)
   - [3.6 Надёжность и исправления стоковых ошибок](#36-надёжность-и-исправления-стоковых-ошибок)
   - [3.7 Настройки мода (sdm_mod.xml)](#37-настройки-мода-sdm_modxml)
4. [SigModWeb: веб-панель](#4-sigmodweb-веб-панель)
5. [SigModdER: утилита установки](#5-sigmodder-утилита-установки)
6. [Установка](#6-установка)
7. [Проверка и контрольные суммы](#7-проверка-и-контрольные-суммы)
8. [Откат и восстановление](#8-откат-и-восстановление)
9. [Ограничения и замечания](#9-ограничения-и-замечания)
10. [Благодарности и дисклеймер](#10-благодарности-и-дисклеймер)

---

## 1. Что лежит в архиве

Релиз — один ZIP-архив. Мод и веб-панель лежат в **двух отдельных папках** рядом с EXE,
они не запечатаны внутрь утилиты, поэтому обновлять их можно независимо друг от друга.

ZIP прикреплён к разделу **Releases** репозитория (ссылка для скачивания — вверху); в Git-дереве
его нет, потому что GitHub не принимает файлы больше 100 МБ. В репозитории лежат README и
скриншоты.

```text
SigModdER_<version>.zip
├─ SigModdER_<version>.exe                   утилита для Windows (один EXE, Python не нужен)
├─ README.txt                              руководство к утилите (English + Русский)
├─ mods/
│  └─ <YYYYMMDD-HHMM>_<md5-8>_<name>.app   сборка мода для прибора (текущая)
└─ web/
   └─ SigModWeb_<version>                  демон веб-панели (ARM ELF, sdmwebd)
```

Здесь `<version>` — фактический суффикс релиза (например, `beta03`); реальные имена всегда
видны на странице Releases и внутри архива.

| Компонент | Файл | Что это |
|---|---|---|
| **Утилита установки** | `SigModdER_<version>.exe` | Мастер и менеджер для Windows: подготовка флешки, инструкция по прошивке, telnet, DHCP, бэкап, установка мода, веб-панель, редактор `sdm_mod.xml`, откат. |
| **Мод** | `mods/<YYYYMMDD-HHMM>_<md5-8>_<name>.app` | Пропатченный `sdm_mod.app` для прибора. Заменяет рабочее приложение; стоковый `sdm.app` остаётся на приборе как копия для отката. |
| **Веб-панель** | `web/SigModWeb_<version>` | Статический ARM-бинарник `sdmwebd` (~209 КБ): HTTP + SSE + SCPI-мост. Ставится на прибор отдельно от мода. |

**Как всё связано**

```text
  ПК (Windows, только LAN)                      SDM3055X-E (16R1)
  ┌────────────────────────────┐   LAN: telnet 23   ┌────────────────────────────┐
  │ SigModdER_<version>.exe    │   SCPI 5025        │ sdm_mod.app  ◀ мод         │
  │ мастер · бэкап · mods      │   HTTP 80          │ sdmwebd      ◀ веб-панель  │
  │ web · XML-настройки        │ ─────────────────▶ │ sdm_mod.xml  ◀ настройки   │
  └────────────────────────────┘                    │ DMM_calibration.xml        │
                                                    │ (не трогается)             │
  USB-флешка (FAT32) ── ADS-файлы ──▶ Firmware Update на приборе
```

Связь ПК ↔ прибор — **только по LAN**; USB-кабель между ПК и прибором не используется.
USB-флешка нужна только для передачи файлов прошивки в *Firmware Update* прибора (см.
[«Требования»](#требования) ниже).

**Главное**

- **Полный сценарий обновления: 15R1 → 16R1.** Для него аппарат должен быть на **15R1**:
  мастер подготовит флешку с `16R1_15TO16.ADS` (официальный 16R1 с изменённым
  `product_id` 11501 → 11500) и объяснит шаги; саму прошивку через *Firmware Update*
  запускаете вы на приборе — мастер её не запускает. Мод рассчитан на **2.02.01.16R1**;
  если прибор уже на 16R1, шаг 15R1 → 16R1 пропускается.
- **Связь ПК и прибора — только по LAN:** ПК подключается к прибору по локальной сети —
  telnet (порт 23), SCPI (порт 5025) и HTTP (порт 80, если установлена веб-панель).
  USB-кабель между ПК и прибором не используется.
- **USB-флешка (FAT32)** нужна только для передачи ADS-файлов прошивки в *Firmware Update*
  прибора; мастер готовит её на ПК.
- Мод — это один файл `.app` с патчами; алгоритмы измерения, АЦП, SPI, калибровка и
  серийный номер не переписываются.
- Веб-панель не патчит `sdm.app` / `sdm_mod.app`: телеметрия читается пассивно из
  `/proc/<pid>/mem`, а SCPI-команды уходят только по нажатию кнопки.
- Состояние калибровки утилита показывает строкой в главном окне (файл, MD5, сегменты,
  SCPI-замер) и никогда её не перезаписывает. На эталонном приборе MD5 файла калибровки —
  `a308404dab413150cdaa734804e8900c`.

---

## 2. Скриншоты: сток и мод

### Сток 16R1

| Стоковый экран Number | Стоковый экран Bar |
|---|---|
| <img src="screenshots/stock_number.png" width="480" alt="Сток 16R1, экран Number"> | <img src="screenshots/stock_bar.png" width="480" alt="Сток 16R1, экран Bar"> |
| Стоковый экран в стоковых цветах: жёлтый заголовок, барграфа в режиме Number нет. | Стоковый режим Bar: отдельный экран с рамкой шкалы и подписями диапазона. |

### Мод

| Тема «стоковые цвета» (7 разрядов + бар) | Тёмная тема |
|---|---|
| <img src="screenshots/mod_stock_theme.png" width="480" alt="Мод: стоковые цвета, 7 разрядов и 50-сегментный барграф"> | <img src="screenshots/mod_dark_theme.png" width="480" alt="Мод: тёмная тема, 7 разрядов, белый барграф"> |
| Стоковые цвета и та же раскладка, но 7 разрядов и 50-сегментный барграф прямо в экране Number. | Тёмная тема: бирюзовый заголовок, белые цифры, белый 50-сегментный барграф, скруглённые софткеи. |

| Светлая тема | Limits в светлой теме |
|---|---|
| <img src="screenshots/mod_light_theme.png" width="480" alt="Мод: светлая тема"> | <img src="screenshots/mod_limits_light.png" width="480" alt="Мод: светлая тема с включёнными Limits"> |
| Белый фон, чёрные цифры, скруглённые тёмные софткеи; та же раскладка цифр и барграф. | Светлая тема с включёнными Limits: строка статуса и лимиты читаются; чёрная строка статуса на белом фоне. |

| Стоковое окно Dual (2W) | Окно Dual в моде (2W, mΩ) |
|---|---|
| <img src="screenshots/stock_dual_2w.png" width="480" alt="Сток 16R1: окно Dual, 2W-сопротивление"> | <img src="screenshots/mod_mohm_dual.png" width="480" alt="Мод: окно Dual с миллиомами"> |
| Сток: во втором окне `000.537 Ω` — без миллиом. | Мод: ниже 1 Ом в диапазоне 200 Ом во втором окне `538.5883 mΩ`. |

### Непрерывность, диод и температура (одиночные экраны)

| Непрерывность | Диод | Температура |
|---|---|---|
| <img src="screenshots/mod_cont.png" width="320" alt="Мод: непрерывность"> | <img src="screenshots/mod_diode.png" width="320" alt="Мод: диод"> | <img src="screenshots/mod_temp.png" width="320" alt="Мод: температура"> |
| Непрерывность (open): барграф, порог и софткеи. | Диод (open): барграф и порог. | Температура: 7 разрядов. |

<p align="center">
  <img src="screenshots/mod_trend_light.png" width="480" alt="Мод: график Trend в светлой теме"><br>
  <em>График Trend в светлой теме.</em>
</p>

### SigModWeb: веб-панель (текущая страница)

| Десктоп, English | Окно настроек, English |
|---|---|
| <img src="screenshots/web_main_en.png" width="520" alt="SigModWeb, главная страница (EN)"><br><em>Главная</em> | <img src="screenshots/web_settings_en.png" width="520" alt="SigModWeb, настройки мода (EN)"><br><em>Настройки мода</em> |
| <img src="screenshots/web_graph_en.png" width="520" alt="SigModWeb, график"><br><em>График</em> | <img src="screenshots/web_stats_en.png" width="520" alt="SigModWeb, статистика"><br><em>Статистика</em> |
| <img src="screenshots/web_diode_buffer_en.png" width="520" alt="SigModWeb, буфер измерений DIODE"><br><em>Буфер DIODE</em> | <img src="screenshots/web_diode_open_en.png" width="520" alt="SigModWeb, DIODE open"><br><em>DIODE open</em> |

<p align="center">
  <img src="screenshots/web_hold_en.png" width="520" alt="SigModWeb, Hold"><br>
  <em>Hold: удерживает показание на странице и на приборе.</em>
</p>

<p align="center">
  <img src="screenshots/web_mobile_en.png" width="300" alt="SigModWeb на телефоне"><br>
  <em>Адаптивная вёрстка на телефоне.</em>
</p>

| Реальные кадры с прибора (русский интерфейс) | |
|---|---|
| <img src="screenshots/web_real_dcv_ru.png" width="520" alt="Реальная веб-панель, DCV"> | <img src="screenshots/web_real_diode_open_ru.png" width="520" alt="Реальная веб-панель, DIODE open"> |
| Реальная страница DCV с отрицательным показанием. | Реальная страница DIODE: `open` определяется по флагу `dv`. |

<p align="center">
  <img src="screenshots/web_diode_buffer_export.png" width="860" alt="Буфер измерений DIODE, экспорт в PNG"><br>
  <em>Буфер измерений DIODE, экспортированный в PNG прямо со страницы (экспорт в CSV тоже есть).</em>
</p>

Ещё виды веб-панели: [главная по-русски](screenshots/web_main_ru.png) ·
[окно настроек по-русски](screenshots/web_settings_ru.png) ·
[меню выбора диапазона](screenshots/web_range_menu_ru.png).

---

## 3. Что изменено в моде

В архиве — сборка мода 16R1: единая база, расширение интерфейса (`ui_ext`) и опция знака
«+» (`plus_sign`). Точное имя файла и MD5 видны в утилите и в списке `mods/`.

| | Сток 16R1 | Сборка мода |
|---|---|---|
| Экран Number | стоковое поле (зависит от скорости) | **7 разрядов** (5/6/7 выбираются для каждой скорости); знак не сдвигает цифры |
| Плюс у положительных значений | ведущая позиция пустая | **явный `+`** в основном отсчёте DCV/DCI/TEMP; `+` и `−` в одном фиксированном слоте, цифры не двигаются; отключается (`<plus>0</plus>`) |
| Барграф | только отдельный режим «Bar» | **50-сегментный барграф прямо в экране Number** (DCV — двуполярный, ещё 9 функций — однополярный) |
| Цвета | стоковые жёлто-чёрные | темы **сток / тёмная / светлая**; переключение тем кнопкой языка |
| Лимиты | общие, единицы теряются после перезагрузки | **слоты по режимам**; 600 мВ / 0,7 В переживают перезагрузку |
| Диодная пищалка | один звук | **4 зоны по \|V\|**, 4 звука, 4-ю зону можно отключить; open/OL молчит |
| Непрерывность | писк по порогу | опциональная **поисковая пищалка** (ускоряющиеся импульсы → растущий тон → 1 кГц подтверждение) |
| Dual | два показания | **mΩ** для 200 Ом, 2W/4W, \|R\| < 1 Ом; барграф в Dual скрыт |
| EasyDMM-X 2W | мерцает точками «нет данных» | исправлено |
| Автосохранение конфига | ~60 с | **~5 с** |
| DIODE open | последнее показание / полный бар | **`open`** и полный бар на приборе; в веб-панели тоже `open` |

### 3.1 Оформление и интерфейс

- **Три темы** работают в рантайме, без перезагрузки:
  - `stock` — стоковые цвета и штатное переключение языка (EN/CN);
  - `dark` — чёрный фон, бирюзовый заголовок и линии, белые цифры, оранжевые подписи
    софткеев;
  - `light` — белый фон, чёрные цифры, бирюзовый заголовок, скруглённые тёмные софткеи.
- **Переключение темы:** кнопка смены языка на приборе теперь переключает тему, если темы
  включены (`<theme>0|1|2</theme>`); также тему можно менять в веб-панели или в SigModdER.
- **Скруглённые софткеи** в обеих темах: верхние углы 4/2/1/1 px, тело доходит до нижнего
  края экрана, рамка 2 px (тёмная тема `0x505050`, светлая `0x202020`); геометрия стоковых
  кнопок не меняется.
- **Читаемость:** число выровнено по правому краю; знак (`+` или `−`) занимает отдельный
  фиксированный слот и не сдвигает цифры. В DCV, DCI и TEMP положительные значения (включая
  ноль) показываются с явным `+` в том же слоте, что и минус (компактный глиф, подогнанный
  по ширине под минус); в остальных режимах остаётся стоковый стиль (пусто/`−`). Плюс можно
  отключить в настройках (`<plus>0</plus>`). Незначащие ведущие нули в текущей сборке не
  перекрашиваются (серые нули были в промежуточной цветной ветке), но раскладка и знак
  зафиксированы.
- **Акценты:** заголовок, разделители и бар — в бирюзово-белой гамме; состояние Fail
  остаётся красным. Для тем исправлен порядок каналов R/B LCD, поэтому на панели видны
  задуманные бирюзовый заголовок, оранжевые подписи и белые цифры.
- **Меню и поля ввода:** поля ввода Limits в светлой теме остаются тёмными с белым
  текстом; окна Dual и поля читаются в обеих темах.

### 3.2 Семь разрядов и 50-сегментный барграф

- **Барграф прямо в экране Number** — не нужно переключать прибор в отдельный стоковый
  режим «Bar».
  - 50 столбцов шириной 5 px, шаг 9 px; высокие деления каждые 10, средние каждые 5.
  - **DCV — двуполярный** (±1,2 × диапазон, по 25 столбцов на половину, центр между
    столбцами 24/25).
  - ACV, DCI, ACI, 2W/4W RES, CAP, CONT, DIODE — **однополярные** 0 → 1,2 × диапазон
    (`abs(value)`); для DIODE полная шкала 4,0 В, для CONT — 2000 Ом.
  - Перегрузка/open → полный бар (50 столбцов; для DCV двуполярного — 25 столбцов со стороны
    знака); DIODE open определяется по флагу валидности `cfg_diode_t` (`dv`), а не по
    устаревшему показанию.
  - В режиме **Dual** барграф скрывается, в меню/всплывающих окнах тоже; после их закрытия
    возвращается. Стоковый экран «Bar» при этом никуда не делся.
- **Число разрядов по скоростям** (DCV, ACV, DCI, ACI, Ω 2W/4W):
  - по умолчанию **7 / 7 / 7** (Slow / Middle / Fast); в веб-панели или в `sdm_mod.xml`
    выбирается **5 / 6 / 7** (`<display><slow>7</slow><mid>7</mid><fast>7</fast></display>`);
  - в окне настроек рядом показана стоковая точность 6/5/5 для справки.
- **Явный знак «+»** в DCV, DCI и TEMP: неотрицательные значения (включая ноль) показывают
  `+`, отрицательные — `−`; знак стоит в фиксированном слоте слева от цифр и реализован
  компактным глифом, совпадающим с минусом по ширине и сдвигу. Цифры остаются выровнены по
  правому краю и не двигаются при смене знака. Отключается тегом `<plus>0</plus>`.
- **Оверлей только рисует:** барграф добавляется в back buffer GUI до того, как стоковый
  `lcd_paint` скопирует кадр в framebuffer. АЦП, SPI, тайминги, калибровка и буфер
  измерений не затрагиваются. Без мерцания и без лишнего SCPI-трафика.

### 3.3 Лимиты: хранение по режимам и правильные единицы

- **Лимиты по режимам:** переключатель, пищалка и значения low/high хранятся отдельно для
  каждого режима в `/usr/bin/siglent/usr/config/sdm_limits.bin` (слот `режим × 0x30`,
  magic `SDML`). Переключение DIODE 0,6 / 0,7 В → CAP → DIODE сохраняет диодные значения в
  вольтах, а не в миллифарадах.
- **Исправление единиц:** лимиты сохраняются в нормализованных единицах и корректно
  восстанавливаются — 600 мВ / 700 мВ больше не превращаются в 0 / 700 В после перезагрузки.
- **Логика звука:** Pass → двойной писк; Fail → непрерывный тон; open/OL → тишина. Стоковый
  `alarm_short` в тракте замера отключён, поэтому при снятии щупов нет лишнего «чириканья»;
  звуком управляет отдельная задача `sdm_bpr`, так что CONT/DIODE не тормозят.
- **Стабильность:** исправлен краш при смене режима в коде лимитов по режимам (SIGSEGV в
  `set_current_measure_mode`); файл лимитов синхронизируется с XML при перезагрузке.

### 3.4 Диодная и поисковая пищалки

**Диодная пищалка — 4 зоны по |V|** (значения по умолчанию, мВ):

| Зона | Диапазон | Звук по умолчанию | Примечание |
|---|---|---|---|
| 1 | 0 … `cont_max` (100 мВ) | непрерывный | стоковое поведение |
| 2 | `cont_max` … `double_max` (1000 мВ) | двойной писк | |
| 3 | `double_max` … `single_max` (3000 мВ) | одинарный писк | |
| 4 | `single_max` … `triple_max` (4000 мВ) | тройной писк | можно отключить (`zone4_en = 0`); тогда выше 3-й зоны тишина |

- Любой из четырёх зон можно назначить любой звук: `1` непрерывный, `2` двойной, `3`
  одинарный, `4` тройной (например, `1 2 4 3` — допустимо); поля задают **верхнюю** границу
  зоны в мВ и должны возрастать: `0 < z1 < z2 < z3 < z4 ≤ 4000`.
- Open / OL всегда молчит; при включённых Limits приоритет у звука лимитов.
- Учитываются настройки Beeper и громкость прибора.
- Пороги читаются из `sdm_mod.xml` и меняются на лету из веб-панели или SigModdER —
  приложение подхватывает файл примерно за 0,5 с.

**Поисковая пищалка в CONTINUITY** (опция, `<cont_search>1</cont_search>`):

- В CONTINUITY `Threshold` становится **верхней границей поиска**:
  - выше порога → тишина;
  - порог … 1 Ом → ускоряющиеся импульсы (чем ближе к 1 Ом, тем короче интервал);
  - 1 Ом … 0,1 Ом → непрерывный тон с ростом высоты по мере приближения к 0,1 Ом;
  - ниже 0,1 Ом → стоковый тон подтверждения 1 кГц.
- Учитываются Beeper и громкость; при включённых **Limits** поисковая пищалка молчит
  (звуком управляют лимиты). В чистом XML по умолчанию выключена — включается в настройках.

### 3.5 Окно Dual и миллиомы

- **Dual** (второе измерение в правом окне): барграф скрывается, чтобы не перекрывать
  второе показание; после выхода из Dual возвращается.
- **Формат mΩ:** для 2W/4W-сопротивления в диапазоне 200 Ом при `|R| < 1 Ом` показание в
  Dual выводится в **mΩ** (`× 1000`, настоящий символ `mΩ`); в остальных режимах и
  диапазонах — штатный формат.
- Исправлено старое зависание при выборе второго измерения в Dual (кейв лимитов затирал
  код mΩ); mΩ восстановлен и проверен в обеих темах.

### 3.6 Надёжность и исправления стоковых ошибок

- **Мерцание EasyDMM-X в 2W:** в 2-проводном сопротивлении `SENS:RES:RANG?` вызывал лишнее
  обновление UI; вместе с `R?`, вычерпывающим буфер измерений, это давало точки «нет
  данных». Лишний вызов убран (4-байтовый NOP) — как в обработчике 4W; измерение/АЦП/
  калибровка не затронуты. Проверено с живым EasyDMM-X.
- **Ложный полный бар при `status = -102`:** «нет данных» больше не считается
  перегрузкой/open; остаётся последнее отображаемое значение, и бар не заливается на 100 %
  при измерении резистора.
- **DIODE open:** добавлен отдельный флаг валидности (`cfg_diode_t + 0x180` = `0x7ac108`);
  на экране показывается `open` и полный бар; в веб-панель тот же флаг приходит как `dv`.
- **Ускорено автосохранение конфига:** счётчик записи уменьшен с 706 до 59 циклов главного
  цикла (≈60 с → ≈5 с при 85 мс); FUNC, лимиты, REL/NULL и другие настройки переживают
  быстрое передёргивание питания (в худшем случае теряется ≈5 с изменений).
- **Исправление краша лимитов по режимам** и **исправление единиц** — см. 3.3.
- **Калибровка не пишется:** `firmdata0/DMM_calibration.xml` проверяется до/после;
  эталонный MD5 — `a308404dab413150cdaa734804e8900c`.

### 3.7 Настройки мода (sdm_mod.xml)

Общий файл настроек на приборе — `/usr/bin/siglent/usr/config/sdm_mod.xml`. Его атомарно
пишут SigModdER или `sdmwebd`, а приложение читает в задаче `sdm_bpr` примерно раз в 0,5 с.

```xml
<?xml version="1.0" encoding="utf-8"?>
<mod>
  <theme>2</theme>                     <!-- 0 сток, 1 тёмная, 2 светлая -->
  <ui><lang>en</lang><stats>0</stats></ui>
  <display><slow>7</slow><mid>7</mid><fast>7</fast></display>
  <cont_search>0</cont_search>         <!-- 1 = поисковая пищалка в CONTINUITY -->
  <plus>1</plus>                       <!-- 1 = явный + в DCV/DCI/TEMP, 0 = выключен -->
  <buzzer>
    <cont_max>100</cont_max>           <!-- верхняя граница зоны 1, мВ -->
    <double_max>1000</double_max>      <!-- верхняя граница зоны 2, мВ -->
    <single_max>3000</single_max>      <!-- верхняя граница зоны 3, мВ -->
    <triple_en>1</triple_en>           <!-- старая опция 4-й зоны; приоритет у zone4_en -->
    <triple_max>4000</triple_max>      <!-- верхняя граница зоны 4, мВ -->
    <sound1>1</sound1>                 <!-- 1 непрерывный, 2 двойной, 3 одинарный, 4 тройной -->
    <sound2>2</sound2>
    <sound3>3</sound3>
    <sound4>4</sound4>
    <zone4_en>1</zone4_en>             <!-- 0 = 4-я зона отключена -->
  </buzzer>
</mod>
```

Старый однобайтовый файл `usr/config/sdm_theme` читается как fallback, если XML
отсутствует. `lang` и `stats` — настройки веб-панели; `slow/mid/fast`, `cont_search` и
`plus` читает расширение интерфейса; `buzzer` — сам мод. Размер файла — не более 511 байт.

---

## 4. SigModWeb: веб-панель

Отдельный веб-интерфейс, который работает прямо на приборе. SigModdER ставит его из папки
`web/` как `/usr/bin/siglent/usr/webui/sdmwebd` (автозапуск в `product_start.sh`, mDNS-имя
`sdm.local`).

```text
http://<ip-прибора>/        или        http://sdm.local/
```

**Как устроено**

- **Векторный экран:** SVG-экран прибора рисуется по телеметрии и остаётся чётким на
  телефоне, 4K-мониторе и при любом масштабе — это не картинка-зеркало framebuffer’а.
- **Пассивная телеметрия:** `sdmwebd` раз в 80 мс читает из `/proc/<pid>/mem` те же поля,
  по которым рисует сам прибор (только чтение). Для отображения SCPI не опрашивается, буфер
  измерений не вычерпывается.
- **Команды только по нажатию:** кнопки отправляют короткие текстовые команды в `POST /cmd`;
  демон передаёт их по SCPI на `127.0.0.1:5025`. После каждой команды восстанавливается
  непрерывный запуск (`TRIG:SOUR IMM`, `TRIG:COUN INF`, `INIT`), чтобы прибор не завис в
  «одиночном запуске». При простое 8 с SCPI-сокет закрывается, чтобы освободить слот для
  EasyDMM/SCPI.
- **Лёгкий:** один статический ARM-бинарник (~212 КБ), один поток, RSS ≈ 180 КБ, ≈ 1 % CPU
  при открытой в браузере странице.
- **Без авторизации** — держите панель только в доверенной локальной сети.

**Возможности**

- **Живой экран:** шапка, баннер функции, 7-разрядное значение, единица, состояния
  `overload` / `open` / «нет данных», 50-сегментный барграф (DCV — двуполярный, остальные —
  однополярный), подпись диапазона, шесть софткеев. Значение выровнено по правому краю с
  фиксированным слотом знака: в DCV, DCI и TEMP показываются `+` или `−` (если опция плюса
  включена), знак рисуется компактным глифом по ширине минуса, цифры не прыгают при
  появлении или смене знака.
- **12 функций** в одном компактном ряду: DCV, ACV, DCI, ACI, Ω 2W, Ω 4W, CAP, CONT, DIODE,
  FREQ, PERIOD, TEMP.
- **Софткеи и меню:** Range (точные списки диапазонов, Auto + ручные), Speed
  (Slow/Middle/Fast), Filter, Input Z (10 МОм / 10 ГОм в ручных 200 мВ и 2 В DCV), REL,
  Freq/Period. Для CONT/DIODE: Beeper, Threshold, Volume. Диапазоны напряжения/тока,
  REL/NULL и единица частоты — как на приборе.
- **Редактор Threshold на месте:** нажмите `Threshold` на экране CONT/DIODE — сама кнопка
  превращается в поле ввода (CONT 0…2000 Ом, DIODE 0,000…4,000 В; Enter/blur применяют,
  Esc отменяет, неверное значение подсвечивается красным).
- **Hold:** замораживает и веб-страницу, и прибор (`ABOR`); снятие отправляет
  `TRIG:SOUR IMM` + `TRIG:COUN INF` + `INIT`. Смена функции автоматически снимает Hold.
- **График («График»):**
  - кольцевой буфер в браузере до 100 000 точек (≈2 ч при 12,5 Гц), рисуется только в
    браузере; окно `мм:сс` от 01:00 до 120:00 (по умолчанию 01:00);
  - прореживание min/max сохраняет выбросы; масштаб Y автоматический или ручной; прокрутка
    идёт в реальном времени независимо от прихода новых точек;
  - экспорт видимого окна в **CSV** или **PNG**; очистка.
- **Статистика («Статистика»):** Min, Avg, Max, StdDev, P-P и сброс. В режиме DIODE кнопка
  превращается в **«Буфер»** и собирает по одной записи на каждое событие измерения диода.
- **Буфер DIODE («Буфер»):** чипы с номером и значением, цветовое кодирование по зоне;
  экспорт всего буфера в **CSV / PNG**; очистка. Экспортированный PNG — готовая картинка
  «SigModWeb · DIODE buffer» (см. скриншот выше).
- **Русский / английский** интерфейс (EN/RU в шапке); язык хранится в `sdm_mod.xml`
  (`<lang>`).
- **Настройки мода** (шестерёнка):
  - Оформление: «Темы включены/выключены», «Тёмная» / «Светлая»;
  - «Разряды по скоростям»: Slow / Mid / Fast → 5 / 6 / 7 (для справки показаны стоковые
    6/5/5; по умолчанию 7/7/7);
  - «Поиск КЗ в CONTINUITY»: вкл/выкл (Threshold — верхняя граница поиска);
  - «Знак «+» в основном отсчёте»: вкл/выкл (`+` вместо пустой ведущей позиции; `+` и `−`
    остаются в одном слоте, цифры не двигаются);
  - «Диодная пищалка · зоны по |V|»: 4 зоны с границами в мВ, любой звук для каждой зоны
    (непрерывный / двойной / одинарный / тройной), вкл/выкл 4-й зоны.
  Сохранение атомарно пишет `sdm_mod.xml`; перезагрузка не нужна, приложение применяет
  настройки за ~0,5 с.
- **На стоке 16R1:** панель ставится и на стоковую прошивку; страница и управление
  работают, а настройки мода скрыты (`mod=0` в SSE).
- **Адаптивная вёрстка** для десктопа и телефона; крупные кнопки; внешние ресурсы не нужны
  (страница встроена в демон).

**Чего в веб-панели сознательно нет:** специальных экранов прибора (меню Limits, штатная
Statistics, Dual, экраны trend/histogram/bar, сканер, probe hold, меню настроек). Веб-панель
показывает экран Number, собственные график/статистику/буфер и основные софткеи.

**Ручные операции** (если не пользуетесь утилитой; пути на приборе):

```sh
# перезапуск демона вручную
killall sdmwebd 2>/dev/null
cd /usr/bin/siglent/usr/webui && setsid ./sdmwebd >/tmp/sdmwebd.log 2>&1 < /dev/null &
```

Карточка «Веб-панель» в SigModdER умеет проверить, установить/переустановить, открыть и
удалить панель. Удаление останавливает `sdmwebd`, убирает автозапуск и mDNS и
восстанавливает исходный конфиг avahi.

---

## 5. SigModdER: утилита установки

`SigModdER_<version>.exe` — приложение для Windows одним файлом (Tkinter, Python и ресурсы
внутри; Python и интернет на целевом ПК не нужны). Язык интерфейса: русский / английский
(выбор при первом запуске, переключается в шапке).

<p align="center">
  <img src="screenshots/tool_main.png" width="680" alt="Главное окно SigModdER"><br>
  <em>Главное окно SigModdER (английский интерфейс): калибровка, веб-панель, папка модов и действия.</em>
</p>

<p align="center">
  <img src="screenshots/tool_language.png" width="360" alt="Выбор языка SigModdER"><br>
  <em>Первый запуск: English или Русский.</em>
</p>

**Мастер из 5 шагов**

1. **Флешка** — находит съёмные USB-диски, проверяет FAT32 + MBR и предлагает
   отформатировать неподходящую флешку (UAC; все данные стираются). Копирует три файла (с
   проверкой MD5):
   - `16R1_ORIG.ADS` — оригинальный 16R1 (`product_id` 11501): для прибора уже на 16R1 или
     для возврата на чистый сток;
   - `16R1_15TO16.ADS` — тот же 16R1 с `product_id` 11500: для перехода 15R1 → 16R1
     (прошивается пользователем на приборе через *Firmware Update*);
   - `16R1_TELNET.ADS` — активатор временного защищённого telnet (900 с, порты 23/2323,
     root / `ding123` через `/bin/login`).
   Шаг 1 можно пропустить, если подготовленная флешка уже подключена.
2. **Чистый 16R1** — прошить на приборе `16R1_15TO16.ADS` (для 15R1) или `16R1_ORIG.ADS`
   (для 16R1) через *Firmware Update*; мастер объясняет шаги, затем отметить галочку.
   (Калибровка и серийный номер сохраняются.)
3. **Проверка сети/DHCP** — включить DHCP на приборе (или статический IP в подсети ПК).
   Мастер ищет прибор по SCPI (`*IDN?`, порт 5025) или проверяет введённый IP. На чистом
   16R1 telnet ещё закрыт — это нормально.
4. **Временный telnet** — запустить на приборе `16R1_TELNET.ADS` и **не перезагружать**
   его. Дождаться, пока прогресс обновления встанет на **90 %** — только тогда откроется
   telnet; мастер ждёт до 2 минут (на 10–80 % порт ещё закрыт).
5. **Автонастройка и мод** — мастер сначала снимает **бэкап в ZIP** в `backups\<серийник>\`,
   ставит BusyBox (внутренний компонент для `telnetd`/`httpd`), активирует защищённый
   telnet, включает DHCP, перезагружает и проверяет прибор по SCPI. После проверки панель
   в Remote: нажмите на приборе **Shift (Local)**. Затем выберите сборку из `mods/` и
   нажмите **«Установить выбранный мод»**: мастер зальёт мод, перезагрузит и проверит; снова
   нажмите Shift (Local), если будет напоминание.

**Главное окно**

- Карточка подключения: IP, статус SCPI, серийный номер, чипы telnet/DHCP/BusyBox/мод.
- Строка **состояния калибровки**: файл, MD5, сегменты, SCPI-замер — видна всегда;
  калибровка не перезаписывается.
- Карточка **«Веб-панель»**: «Проверить», «Установить/Переустановить», «Открыть в
  браузере», «Удалить»; чип статуса/версии.
- **«Настройки мода (XML)…»**: редактор `sdm_mod.xml` в стиле окна настроек веб-панели
  (оформление, разряды по скоростям, поиск КЗ в CONTINUITY, зоны диодной пищалки).
- Действия: **«Снять бэкап»** (ZIP), **«Установить выбранный мод»**, **«Вернуть сток без
  прошивки»**; ручные «Активировать telnet» и «Включить DHCP» спрятаны в раздел
  «Дополнительно».
- Журнал с проверкой MD5 пакетов и подключений; окно масштабируется и прокручивается на
  маленьких мониторах.

**Папки `mods/` и `web/`**

- `mods/` — внешняя папка, **не запечатана** в EXE. Обязательный формат имени:
  `YYYYMMDD-HHMM_<первые 8 hex MD5>_<название>.app`. Утилита проверяет дату/время и
  совпадение MD5 с именем, показывает сборки новыми сверху и ставит выбранную. Другую
  папку можно выбрать кнопкой «Папка…».
- `web/` — внешняя папка версий веб-панели: `SigModWeb_<version>` (только ARM ELF).
  Утилита сканирует версии, показывает новыми сверху и ставит выбранную; если папка пуста —
  использует встроенную версию из EXE. Номер версии также виден на самой странице.

**Требования**

- Windows 10/11 x64; PowerShell 5.1 (встроенный) для проверки/форматирования флешки; права
  администратора — только для форматирования флешки (UAC); папка с EXE должна быть доступна
  для записи (`backups\`, `logs\`, `data\`); при первом запуске разрешить входящие
  подключения в брандмауэре Windows для частной сети; интернет на целевом ПК не нужен.
- EXE без цифровой подписи; Windows SmartScreen при первом запуске может спросить
  подтверждение.

---

## 6. Установка

### Требования

**Перед любыми действиями мультиметр должен быть на 15R1.** Утилита обновляет его до
16R1: мастер подготовит флешку с `16R1_15TO16.ADS` и объяснит шаги; само обновление через
*Firmware Update* запускаете вы на приборе (мастер прошивку не запускает). Мод рассчитан на
**2.02.01.16R1**, поэтому после этого шага прибор оказывается на 16R1. Если прибор уже на
16R1 — шаг 15R1 → 16R1 пропускается.

Перед началом убедитесь:

1. **LAN:** ПК и мультиметр подключены к одной локальной сети (Ethernet). Связь ПК с
   прибором идёт только по LAN — telnet (порт 23), SCPI (порт 5025) и HTTP (порт 80, если
   установлена веб-панель). USB-кабель между ПК и прибором не используется.
2. **USB-флешка:** флешка, отформатированная в **FAT32** (MBR), — для файлов прошивки
   мастера (`16R1_ORIG.ADS`, `16R1_15TO16.ADS`, `16R1_TELNET.ADS`). Мастер проверяет
   FAT32 + MBR и при необходимости может отформатировать флешку (UAC, все данные стираются).
   Флешка используется только для *Firmware Update* прибора; это не подключение ПК к
   прибору.
3. Windows 10/11 x64; PowerShell 5.1 (встроенный) для проверки/форматирования флешки; права
   администратора — только для форматирования флешки (UAC); папка с утилитой должна быть
   доступна для записи (`backups\`, `logs\`, `data\`); при первом запуске разрешить
   входящие подключения в брандмауэре Windows для частной сети; интернет на целевом ПК не
   нужен.

### Рекомендуемый способ: SigModdER

1. Скачайте архив релиза по ссылке **Releases** вверху и распакуйте в любую папку с правом
   записи (например, `C:\SigModdER\`). Рядом должны лежать EXE утилиты, `mods\` и `web\`.
2. Настройте сеть: подключите прибор к LAN и включите DHCP или статический IP в подсети ПК;
   для подключения используется IP, показанный на приборе.
3. Запустите EXE утилиты. Если прибор на 15R1, мастер подготовит флешку с
   `16R1_15TO16.ADS` и объяснит, как прошить его через *Firmware Update*; прошивку
   запускаете вы сами.
4. Нажмите **«Открыть мастер»** и пройдите 5 шагов (флешка → чистый 16R1 → проверка
   сети/DHCP → временный telnet на 90 % → автонастройка и мод). Когда после SCPI-проверки
   панель в Remote, нажмите на приборе **Shift (Local)**.
5. В мастере выберите сборку из `mods/` (свежая — сверху) и нажмите
   **«Установить выбранный мод»**. Дождитесь перезагрузки и SCPI-проверки; при
   необходимости снова нажмите **Shift (Local)**.
6. **Веб-панель:** в главном окне в карточке «Веб-панель» нажмите
   **«Установить/Переустановить»** (при желании сначала «Проверить»). Панель из `web/`
   ставится с автозапуском и mDNS, без перезагрузки. Откройте `http://<ip>/` или
   `http://sdm.local/` кнопкой **«Открыть в браузере»**.
7. **Настройки мода:** нажмите **«Настройки мода (XML)…»** в утилите или шестерёнку в
   веб-панели. Выберите тему (сток / тёмная / светлая), разряды по скоростям (5/6/7),
   поисковую пищалку CONTINUITY и зоны диодной пищалки; **«Сохранить»** — применится за
   ~0,5 с.
8. Если нужно полное состояние «до»: **«Снять бэкап»** создаёт ZIP в `backups\<серийник>\`.

> **Примечание:** если прибор уже с модом и нужно только обновить мод, откройте главное
> окно, выберите новый `.app` в `mods/` и нажмите **«Установить выбранный мод»**. Перед
> установкой утилита сама гарантирует защищённый telnet и проверяет калибровку после.

### Ручная установка (для опытных)

Если удобнее через telnet/SSH: подключитесь к прибору (временный telnet через
`16R1_TELNET.ADS`), скопируйте мод в `/tmp`, затем:

```sh
mount -o remount,rw /usr/bin/siglent
cp /usr/bin/siglent/sdm.app /usr/bin/siglent/sdm.app.orig   # сток для отката (если ещё не сохранён)
cp /tmp/<mod-build>.app /usr/bin/siglent/sdm_mod.app
chmod 755 /usr/bin/siglent/sdm_mod.app
# в /usr/bin/siglent должен остаться ровно один *.app
ls /usr/bin/siglent/*.app
sync
reboot
```

`product_start.sh` запускает `./*.app`; в `/usr/bin/siglent` должен быть ровно один `*.app`
(сток лежит как `sdm.app.orig`). Не копируйте файл с правами 644 — без `chmod 755`
приложение не стартует.

### Проверка после установки

- Прибор: `*IDN?` → `SDM3055X-E 2.02.01.16R1`; `SYST:ERR?` → `0,"No error"`.
- Зелёная строка утилиты показывает серийный номер, telnet, DHCP, мод и калибровку.
- Откройте веб-панель по IP прибора или `http://sdm.local/`: в шапке версия демона
  и живой PID.
- Файл калибровки на приборе должен остаться прежним:
  `firmdata0/DMM_calibration.xml`, MD5 `a308404dab413150cdaa734804e8900c`.

---

## 7. Проверка и контрольные суммы

Утилита сама проверяет файлы пакета: каждый элемент сверяется по MD5, результат пишется в
журнал. В имени файла мода зашиты первые 8 hex-символов его MD5:

```text
YYYYMMDD-HHMM_<первые 8 hex MD5>_<название>.app
```

MD5 текущего архива релиза публикуется на странице **Releases**. Справочные файлы,
встроенные в утилиту (стоковое приложение и прошивочные ассеты), не меняются:

| Файл | Размер, байт | MD5 | Назначение |
|---|---:|---|---|
| стоковый `sdm.app` 16R1 | 7 731 368 | `2f1be024e255799c84b30c444cc3f415` | эталон для отката |
| `SDM3055X-E_2.02.01.16R1.ADS` | 35 127 813 | `c840d3a88b3e426f67c4b7053a0aa56c` | оригинальный 16R1 (`16R1_ORIG.ADS`) |
| `2.02.01.16R1.ADS` | 35 127 813 | `9c56df0e465bfe18f7009ee73f54f05d` | 15R1 → 16R1 (`16R1_15TO16.ADS`) |
| `NET.ADS` | 35 656 519 | `0fae8ed55c7c2133b4bf2b2ecb5eb245` | временный telnet (`16R1_TELNET.ADS`) |

- `sdm_mod.xml` пишется атомарно; размер ограничен 511 байтами.
- Утилита не поставит мод, если MD5 из имени файла не совпадает с содержимым.
- После скачивания сверьте MD5 архива со значением на странице Releases:

```powershell
# Windows PowerShell / cmd
Get-FileHash -Algorithm MD5 .\SigModdER_*.zip
certutil -hashfile .\SigModdER_*.zip MD5
```

---

## 8. Откат и восстановление

**Вернуть сток без прошивки** (рекомендуется)

1. Откройте SigModdER и подключитесь к прибору (утилита сама гарантирует защищённый telnet
   перед любой операцией).
2. Нажмите **«Вернуть сток без прошивки»**. Утилита работает даже при зависшем моде: сеть и
   telnet стартуют раньше `./*.app`; сток берётся из `sdm.app.orig` или из встроенного
   `stock_16R1_sdm.app`; мод удаляется, ФС синхронизируется, прибор перезагружается и
   проверяется. Прошивка, telnet, DHCP и калибровка не трогаются; подключение остаётся, в
   сообщении — напоминание про **Shift (Local)**.
3. Если нужен полностью чистый 16R1 (сброс telnet/DHCP/настроек) — прошейте
   `16R1_ORIG.ADS` с флешки при работающем приборе. Калибровка и серийный номер сохраняются.

**Откат на предыдущую сборку мода**

- Положите нужный `.app` в `mods/` по тому же правилу имени
  (`YYYYMMDD-HHMM_<md5-8>_<название>.app`) и установите кнопкой **«Установить выбранный
  мод»**.
- В архиве лежит только текущая сборка; прежние сборки в архив не входят.

**Убрать только веб-панель**

- Карточка «Веб-панель» → **«Удалить»**: останавливает `sdmwebd`, убирает автозапуск и
  mDNS, восстанавливает исходный конфиг avahi. Мод и калибровка остаются на месте.

**Если что-то пошло не так**

- Прибор восстановим через USB: `16R1_ORIG.ADS` (или `16R1_15TO16.ADS` с 15R1) ставится
  через *Firmware Update* без telnet; калибровка сохраняется.
- Мастер можно безопасно запускать повторно: он использует защищённый telnet, снимает
  бэкапы и проверяет MD5.

---

## 9. Ограничения и замечания

- **Только 16R1.** Сборка рассчитана на прошивку 2.02.01.16R1. Полный сценарий начинается с
  15R1: мастер подготовит флешку с `16R1_15TO16.ADS` и объяснит шаги; саму прошивку через
  *Firmware Update* запускаете вы на приборе (мастер её не запускает).
- **Калибровка и алгоритмы измерения не меняются.** Мод — это патч интерфейса и логики
  управления; тракт измерения, АЦП и калибровка стоковые. Исправление SCPI 2W лишь убирает
  лишний вызов обновления UI.
- **Скорость измерения стоковая:** Slow / Middle / Fast используют штатное поведение NPLC;
  мод добавляет 7-разрядный формат и позволяет выбрать 5/6/7 отображаемых разрядов для
  каждой скорости.
- **Барграф:** доступен в экране Number для DCV, ACV, DCI, ACI, 2W/4W RES, CAP, CONT и
  DIODE. TEMP, FREQ и PERIOD остаются стоковыми (без оверлея). Стоковый режим «Bar» тоже
  доступен.
- **Телеметрия веб-панели** привязана к фиксированным адресам памяти сборок 16R1. Если
  позже собрать `.app` с другой раскладкой памяти, `sdmwebd` нужно будет пересобрать/сверить;
  иначе страница покажет «нет данных», а прибор продолжит работать.
- **SCPI-порт обслуживает одного клиента:** `sdmwebd` держит локальный SCPI-сокет до 8 с
  после последнего клика, поэтому EasyDMM/SCPI может подождать несколько секунд; затем
  сокет закрывается и порт свободен.
- **В веб-панели нет авторизации** — не выставляйте порт 80 в интернет; только LAN.
- **После каждой SCPI-команды** приложение на ~1 с перезапускает сбор и показывает
  заглушку «нет данных»; это штатное поведение.
- **Диодная/поисковая пищалка** зависит от настройки Beeper прибора: при Beeper Off звука
  нет. При включённых Limits поисковая пищалка молчит.
- **EXE без цифровой подписи** — SmartScreen может предупредить; в архиве нет исходников
  патчеров и веб-демона, только готовые бинарники.

---

## 10. Благодарности и дисклеймер

- Проект основан на стоковой прошивке Siglent SDM3055X-E **2.02.01.16R1**; идеи по моду
  SDM3055 подсмотрены у сообщества EEVblog (отдельные 8-разрядные эксперименты, трюки с
  разрядами и цветами).
- Большое спасибо всем, кто тестировал сборки на живом приборе, снимал скриншоты и
  сообщал о поведении (темы, лимиты, диоды, веб-панель).
- **Неофициальный проект**, не связан с Siglent Technologies и не поддерживается ею. Siglent
  и SDM3055X-E — товарные знаки соответствующих владельцев. Оригинальная прошивка, ADS-файлы
  обновления, BusyBox и стоковое приложение остаются собственностью их владельцев.
- Использование — на свой страх и риск. Авторы не несут ответственности за повреждение
  прибора или неверные измерения. При измерении опасных напряжений соблюдайте правила
  электробезопасности и не выставляйте веб-панель в недоверенные сети.

<p align="right"><a href="#english">↑ English</a> · <a href="#русский">Русский ↑</a></p>
