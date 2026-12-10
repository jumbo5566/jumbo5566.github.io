---
layout: post
permalink: /ats-mini-tutorial.html
title: "ATS Mini receiver: a practical user tutorial — screen, encoder controls, menu and settings"
subtitle: "What every press and dial gesture means on the ESP32 + SI4732 shortwave/VHF receiver — offline features only"
author: jumbo5566
categories: [pro, radio]
tags: [ats-mini, si4732, esp32, receiver, radio, tutorial]
banner:
  video: ""
  loop: true
  volume: 0.8
  start_at: 8.5
  image: "/assets/images/atsmini/banner.png"
  opacity: 0.618
  background: "#000"
---

![ATS Mini — user tutorial banner](/assets/images/atsmini/banner.png)

The ATS Mini is a compact receiver built around an ESP32 and a Si4732: AM, SSB and CW from 150 kHz to 30 MHz, VHF FM with RDS, 99 memory slots, and a whole life that runs out of one encoder knob. This tutorial walks the receiver itself — screen, gestures, menu and settings.

> **Scope note** — the remote-control, Bluetooth and Wi-Fi features are intentionally **not** covered here. They are described in the [official manual](https://esp32-si4732.github.io/ats-mini/manual.html) together with flashing, firmware backup, hardware mods and notes.

## Factory firmware (v2.5.0)

The machine ships with v2.5.0. Two packages are offered — pick the one you need and flash it yourself:

- **No-Wi-Fi version:** [ats-mini-nowifi-v2.50-dirty-ospi.tar.gz](/assets/downloads/ats-mini-nowifi-v2.50-dirty-ospi.tar.gz) (4,997,187 bytes, MD5 `f0232a3a828e3664e36eb0e67f46f965`)
- **Wi-Fi version:** [ats-mini-v2.50-dirty-ospi.tar.gz](/assets/downloads/ats-mini-v2.50-dirty-ospi.tar.gz) (4,997,368 bytes, MD5 `fbd407d972a19ce703037ee824ea617a`)

Click a package to download it, then flash it as described in the [official flashing guide](https://esp32-si4732.github.io/ats-mini/flash.html).

The factory image also has one convenience built in: the **EIBI shortwave schedule database is pre-installed**. Set the Date/Time and station names show up on the tuning scale right away — no download, no internet connection needed.

## Main screen

![ATS Mini main screen: RSSI meter, info panel, frequency, station name and tuning scale](/assets/images/atsmini/screenshot-main.png)

- **RSSI meter** (top left) — doubles as the mono/stereo indicator in FM mode (one or two rows).
- **Settings save icon** (right of the RSSI meter) — settings are written to non-volatile memory after 10 seconds of inactivity.
- **Battery status** (top right) — it does not show the voltage while charging; the only charging indication is the hardware LED on the bottom of the receiver.
- **Band name and modulation** (top center, e.g. `VHF FM`) — the rounded **A** or **B** after the mode is the active VFO slot.
- **Info panel** (left box) — also your **menu**. It can show the current time, or date and time after a synchronization; with Off Timer enabled this row alternates with the remaining time as `Zzz: hh:mm` (countdown only if the clock is unset).
- **Frequency** (center of the screen).
- **Station name / frequency name** (below the frequency) — the RDS PS name on FM, or a name for popular frequencies like FT8, SSTV, CB channels or a shortwave schedule. With the Zoom Menu setting it shows the current menu option in a bigger font instead.
- **Tuning scale** (bottom) — can be replaced by extra RDS fields (RT, PTY) when extended RDS is on, or by RSSI/SNR graphs in Scan mode.

## Alternative UI

![ATS Mini alternative UI: stereo indicator, S/N meter, RSSI and S-meter](/assets/images/atsmini/screenshot-smeter.png)

Switching the layout (Settings → UI Layout) gives you:

- **Stereo indicator** moved to the right of the VFO indicator;
- **Tuning scale** right under the station name, with the band limits printed at both ends;
- **S/N meter** in dB (range 0…127, linear);
- **RSSI & S-meter** — the number in dBµV, the meter in S-points. The RSSI range is 0…127 with no negative values, and per the usual dB tables anything below S4 on HF or below S7 on VHF is bogus: it is far from precise and depends on the antenna impedance.

Both meters can again be swapped for RDS fields or the Scan graphs.

## Controls

Everything is one encoder knob:

- **Rotate** — tune the frequency or adjust the volume in VFO mode; navigate menus; adjust parameters.
- **Click (<0.5 s)** — open the menu, select.
- **Short press (>0.5 s)** — select the other dial function in VFO mode; a context-dependent action in other modes.
- **Long press (>2 s)** — sleep on/off.
- **Press and rotate** — enter **direct frequency input** (see below).
- **Press and hold + rotate** — step through the menu items.
- **Double click** — open/close the menu.

### Direct frequency input

- After you entered direct-frequency mode, **hold the encoder down and rotate** to change the digit; **release** to confirm.
- To cancel, rotate past the first or the last digit — the entry is abandoned and the previous frequency returns.

## Menu

Short press or double click to open it, rotate to move, click to enter a row:

- **AGC** — Off (SSB only), Long or Short (default). SSB always uses the slow AGC decay, so the sideband tail survives.
- **BW** — Auto plus 1.8…6 kHz on AM/FM; 0.4…4 kHz on SSB (narrower = more hiss but less QRM). If the bandwidth is smaller than the signal you only hear the center of the carrier.
- **ASC** — Automatic Sideband Carrier: attenuates the carrier on CW and SSB (On/Off).
- **Vol** — audio volume. 45 is enough for most headphones on FM; AM usually wants ~65, SSB ~75.
- **AVC** — volume control *after* the detector: Auto (default), Manual or Off.
- **Step** — tuning step on VFO and memories, including 9/10 kHz for air-band AM.
- **I.F-NOTCH** — IF notch filter (default 0).
- **NB** — noise blanker (default 0).
- **A-B** — switch the VFO slot / edit the memory slots in memory mode.
- **Memory** — short press on an empty slot to store, short press to erase, rotate to change slot, click to exit. 99 slots.
- **Lock** — locks the keyboard (also reachable from the Settings menu).
- **RDS** — shows the RT/PTY fields on the tuning scale when extended RDS is enabled.
- **Scan** — stop type All / Good / Seek. *Good* uses the RSSI threshold; *Seek* scans AM and FM only. The tuning scale shows RSSI/SNR graphs; short press stores the frequency in the current memory slot, rotate changes slot, click exits.

## Settings menu

Rotate and short press to open; click to edit a row:

- **Brightness** — display brightness (also a gesture from the main screen).
- **Date/Time** — set the clock manually, or let RDS CT / a synchronization set it.
- **UTC Offset** — offset from UTC in hours.
- **Sleep Timer** — minutes until auto-sleep; Off, or 15…120.
- **Sleep Mode** — with the display on at default brightness the receiver draws about 100 mA; Locked and Unlocked sleep ~70 mA; CPU sleep ~40 mA. Sleep is triggered by the encoder long press and by the Sleep Timer.
- **Off Timer** — shut down after N minutes of inactivity (15…120).
- **Theme** — light, dark or auto (follows the time of day).
- **UI Layout** — main screen or alternative UI.
- **Zoom Menu** — menu rows appear in a bigger font instead of the frequency name.
- **Scroll Dir** — direction of encoder rotation.
- **Enc. Accel.** — encoder acceleration when turning fast.
- **RDS** — FM stereo blending, extended RDS fields, and CT clock synchronization.
- **FM Stereo** — auto-blend threshold for stereo.
- **FM Region** — FM broadcast band in 0.1 MHz steps; 87.5–108 MHz in most regions, 76–108 in Japan.
- **Headphone antenna** (headphone-antenna version of the menu) — ON switches the receiver to headphone-antenna mode: connect the headphone antenna to hear FM. OFF (the default) keeps the SMA connector antenna.
- **Capacitor** — capacitor in the audio path that reduces the pop when switching bands.
- **Calibration** — RX calibration; the TX variant needs a transmitter and is for factory use.
- **DSP Patches** — Si4732 patch limitations (the chip is what it is).
- **Load EiBi** — download a shortwave station schedule (needs an internet connection once; the factory v2.5.0 image already ships with it).
- **Update FW** — check the available firmware version and install it (needs an internet connection).
- **About** — version and build info.

## Schedule

The receiver can display broadcasting stations on specific frequencies. On the factory v2.5.0 firmware the EIBI database is **already installed**: set the Date/Time and the station names appear — no download and no internet needed. On other builds the schedule is downloaded once (over an internet connection) and kept in flash; the supported schedules are listed in the [official manual](https://esp32-si4732.github.io/ats-mini/manual.html#schedule). Stations without a schedule entry are not displayed.

## Reset

Hold the encoder for more than 10 seconds — a confirmation dialog appears. Confirm and the receiver returns to factory state: **all settings and saved memories are erased**.

## Bands table

| Band | Range | Modulations |
|---|---|---|
| 160 m | 1.800–2.000 MHz | AM, SSB, CW |
| 120 m | 2.300–2.495 MHz | AM, SSB, CW |
| 90 m | 3.200–3.400 MHz | AM, SSB, CW |
| 75 m | 3.500–4.000 MHz | AM, SSB, CW |
| 60 m | 4.750–5.060 MHz | AM, SSB, CW |
| 49 m | 5.900–6.200 MHz | AM, SSB, CW |
| 41 m | 7.200–7.450 MHz | AM, SSB, CW |
| 31 m | 9.400–9.995 MHz | AM, SSB, CW |
| 25 m | 11.600–12.100 MHz | AM, SSB, CW |
| 22 m | 13.570–13.870 MHz | AM, SSB, CW |
| 19 m | 15.010–15.610 MHz | AM, SSB, CW |
| 16 m | 17.350–17.900 MHz | AM, SSB, CW |
| 15 m | 18.068–18.168 MHz | AM, SSB, CW |
| 13 m | 21.350–21.850 MHz | AM, SSB, CW |
| 11 m | 25.560–26.100 MHz | AM, SSB, CW |
| Marine | 1.600–4.000 MHz | AM, SSB, CW |
| Airband | 108.000–137.000 MHz | AM |
| VHF | 137.000–180.000 MHz | AM, NFM |
| VHF FM | 76.0–108.0 MHz | FM, WFM |
| GMRS | 462.5500–462.7250 MHz | NFM |
| FRS | 462.5625–462.7125 MHz | NFM |
| MURS | 151.8200–151.9400 MHz | NFM |
| PMR446 | 446.003125–446.193750 MHz | NFM |
| LPD433 | 433.075000–434.775000 MHz | NFM |
| HAM 2m | 144.000–148.000 MHz | NFM |
| HAM 70cm | 430.000–450.000 MHz | NFM |

(Airband is AM on this receiver: the AM mode covers 108–180 MHz.)

## Where to go next

- [Official user manual](https://esp32-si4732.github.io/ats-mini/manual.html) — the complete reference, including the remote-control, Bluetooth and Wi-Fi chapters left out of this tutorial
- [Flashing the firmware](https://esp32-si4732.github.io/ats-mini/flash.html) · [Firmware backup and recovery](https://esp32-si4732.github.io/ats-mini/recovery.html)
- [Accessories](https://esp32-si4732.github.io/ats-mini/accessories.html) · [Hardware mods](https://esp32-si4732.github.io/ats-mini/mods.html) · [Hardware notes](https://esp32-si4732.github.io/ats-mini/hardware.html)
- [GitHub repository](https://github.com/esp32-si4732/ats-mini) · [Telegram community](https://t.me/+77zZ05tOJIFkYjEy)
