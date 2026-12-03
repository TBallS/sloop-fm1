# SLOOP Wi-Fi Hotspot & Browser Controller

This fork adds a standalone **open Wi-Fi access point** and an **embedded web controller** directly inside SLOOP for the M-VAVE FM-1 — **no router, no Wi-Fi password, no external computer, and zero proprietary JieLi Wi-Fi binaries**.

![SLOOP Wi-Fi Browser Controller](docs/images/sloop-wifi-ui.png)

## Quick Start

1. **Download the firmware:**
   - Open the **Actions** tab of this repository, click the latest green **Build SLOOP Wi-Fi Firmware** run, and download the **`sloop-wifi-firmware`** artifact (`felucca.fwsc`).
2. **Flash to your FM-1:**
   - Flash `felucca.fwsc` using the SLOOP Web Installer (`web/install.html`), M-Flasher / M-UPGRADE, or `m-bootloader`, just like standard SLOOP firmware.
3. **Connect to the FM-1's Wi-Fi:**
   - Power on the FM-1. After the splash screen, it broadcasts an open Wi-Fi network named:
     - **SSID:** `SLOOP-FM1` *(open, no password)*
     - **Address:** `http://192.168.4.1` *(or `http://sloop.fm1`)*
   - Connect your phone, tablet, or laptop to **`SLOOP-FM1`** and open **`http://192.168.4.1`** in your browser.
4. **Toggle Wi-Fi ON / OFF on the FM-1:**
   - Hold **`HOME`** to open the menu -> on the first tab (**`SCREEN`**), turn **Knob 4 (`WI-FI AP`)** or press **`OCT+`** to switch the hotspot between `SLOOP-FM1` (`192.168.4.1`) and `OFF`.

## What You Can Control From the Browser

- **Transport & Master:** Play / Stop, Rec, Undo, Panic (All Notes Off), BPM slider / `-` / `+` / Tap Tempo, and Master Volume (turning the physical FM-1 `MASTER` knob immediately takes control back, or tap `KNOB`).
- **4-Track Mixer:** Select Tracks 1–3 (Synths) or Track 4 (Drums), Mute (`M`), Solo (`S`), live level meters, Engine & Preset/Kit steppers, plus Track Level, DJ Filter (LP/HP), Reverb, Delay, and Distortion sliders.
- **Play Deck:**
  - **Tracks 1–3:** 2-octave multitouch keyboard with Octave `-` / `+`.
  - **Track 4:** 4×4 drum pads for all 16 SLOOP drum sounds.
- **Punch-In FX Deck:** 16 beat-synced Punch-In FX pads (momentary hold or Latch mode), Reverb Throw & Echo Throw, plus Master DJ Filter, Sidechain Duck, and Vinyl Dust.
- **16-Step Sequencer & MIDI Files:** Live playhead, tap steps to toggle synth notes or per-lane drum hits, shift left/right, transpose, and clear.
  - **Save `.mid` (Download):** Export the selected track (`SAVE TRACK .MID`, up to 64 steps with chords, ties, and GM drums on Channel 10) or all 4 tracks together (`SAVE ALL .MID`, multi-track `.mid` at the current BPM).
  - **Load `.mid` (Upload):** Pick any `.mid` file from your phone or laptop (`LOAD .MID`) to import it into the selected track (automatically quantizes synth chords/ties or maps GM drums to SLOOP's 16 drum lanes, optionally sets the song BPM with `USE FILE TEMPO`, and supports **UNDO**).

## How It Works (Clean-Room Stack)

- Built on the clean-room 2.4 GHz RF + `wl30`/RT3070 Wi-Fi driver from `felucca-bsp` / `fm1-base` (GPL-3.0-only / MPL-2.0) with live per-boot RF calibration (`fm1_rf_cal.h`), an open 802.11 AP, DHCP server (`192.168.4.2–5`), local DNS responder, ARP/ICMP, and a lightweight mini-TCP + HTTP/1.0 server (`firmware/src/wifi_net.c`).
- Runs cooperatively in SLOOP's main loop with zero RTOS tasks and zero impact on SLOOP's dual-core audio DSP or flash save layout (`0x97000+`).
- To fit comfortably inside the standard `0x8DFBC` app slot while preserving all 12 engines, 32 drum kits, 8 sample sets, and the splash screen, `FELUCCA_WIFI=1` builds store the built-in ADPCM samples at `17.64 kHz` (cymbals at `24 kHz`); set `FELUCCA_WIFI=0` to build stock SLOOP without Wi-Fi.

## Credits

- **SLOOP** by [isod89](https://github.com/isod89/sloop-fm1), based on **FELUCCA** by Leo Kuroshita (`@kurogedelic`, Hügelton Instruments).
- Clean-room FM-1 Wi-Fi MAC & 2.4 GHz RF bring-up from [fm1-base](https://github.com/charlesvestal/fm1-base) / Optimist (Henri David, Charles Vestal).
