---
layout: post
permalink: /tef6686-bt-speaker-mod.html
title: "Adding a Bluetooth speaker to the 6686 radio: wiring, 3D-printed case and free registration"
subtitle: "One 2.4G IPX antenna, two 10k resistors and a few jumper wires turn the TEF6686-MINI-V3 into a phone-to-speaker Bluetooth receiver"
author: jumbo5566
categories: [pro, radio]
tags: [tef6686, bluetooth, radio, 3d-print, mod]
banner:
  video: ""
  loop: true
  volume: 0.8
  start_at: 8.5
  image: "/assets/images/tef6686bt/hw-mod.jpg"
  opacity: 0.618
  background: "#000"
---

![Wiring diagram for the TEF6686 Bluetooth speaker mod](/assets/images/tef6686bt/hw-mod.jpg)

This mod adds a Bluetooth speaker function to the 6686 (TEF6686-MINI-V3) mini radio: pair your phone and the audio comes straight out of the built-in speaker. Hardware-wise it is **one 2.4G IPX antenna, two 10k resistors and a few jumper wires**, plus a Bluetooth-enabled firmware and a one-time registration.

## What you need

- **One 2.4G IPX antenna** — screws onto the SMA marked **BT** on the board (the one on the right in the diagram, next to BOOT; the left AM/FM SMA stays with the radio)
- **Two 10kΩ resistors** — wired in parallel on the USB side (the `2x10k+ jumper` spot, lower left of the diagram)
- **Jumper wires**: red (from the 10k group to the solder point at the bottom middle of the board) and yellow (the speaker mute control, to the solder point on the SPK side)
- A printable case (below)

## Wiring

Follow the annotations on the diagram above:

- **Red line:** the 10k resistor group → the solder point at the bottom middle of the board
- **Yellow line:** that same bottom point → a solder point on the big chip (RF/audio side) — this is the speaker mute control
- **BT SMA:** screw on the 2.4G IPX antenna

The board after wiring, opened up:

![Wired board: the two upright 10k resistors, the BT antenna socket and the jumper wires](/assets/images/tef6686bt/inside1.jpg)

## Case: break the old one, print the new one

The stock case cannot hold the antenna and the new speaker position, so **it has to be destroyed** — do not worry about it while prying. The replacement case is two 3D-printed parts:

- **6686A.stl = top cover** — screen window plus the antenna/button cutouts on the left
- **6686B.stl = bottom cover** — a cluster of round holes at the lower right for the speaker

[6686A.stl (top cover)](/assets/downloads/6686A.stl) (119,884 bytes) · [6686B.stl (bottom cover)](/assets/downloads/6686B.stl) (116,684 bytes)

![Render of the two case parts, 6686A (top) and 6686B (bottom)](/assets/images/tef6686bt/tef6686A-B-stl.jpg)

After printing and reassembly: the battery sits on the board, the speaker rests in the round holes of the bottom cover, and the top cover closes everything:

![Assembled in the new case, half open: the speaker in the bottom cover's holes](/assets/images/tef6686bt/inside2.jpg)

## Flash the firmware

The Bluetooth firmware (ESP-IDF build, 2026-12-01, `74ca6e1`):

[TEF6686_ESP_IDF-flash-20261201-74ca6e1.rar](/assets/downloads/TEF6686_ESP_IDF-flash-20261201-74ca6e1.rar) (7,919,727 bytes, MD5 `8d0ebfacdfd994531751165bd174f021`)

Extract it and flash it the same way as in the [6686 firmware flash article](/tef6686-flash-v221.html): CH341 driver installed, radio powered on, run the flash bat from the package.

## Activation: Bluetooth registration (free)

After flashing, the home screen shows **Software v2.21.1** — and the sign that the Bluetooth build is running, a small **Bluetooth icon in the bottom-right corner**:

![Home screen: Software v2.21.1 with the Bluetooth icon in the bottom-right corner](/assets/images/tef6686bt/bt-startup.jpg)

1. Go to **Settings → About** and find **Bluetooth registration**
2. Email the **machine code** shown on the radio to **jumbo888@me.com** — the registration code is free
3. Enter the registration code and Bluetooth is unlocked

Then **tap the Bluetooth icon** to open the **Bluetooth Audio** screen: **SCAN** lists nearby devices, **CONNECT** pairs the selected one, **VOL** sets the speaker level (−/+), **WIPE** clears the saved device list, and the **BT ON** pill in the top-right shows the state:

![The Bluetooth Audio screen: scanning, volume and SCAN / CONNECT / WIPE / HELP / BACK](/assets/images/tef6686bt/bt-function.jpg)

Once paired, your phone's audio goes straight into the built-in speaker.

## The yellow wire trick: auto-mute the speaker with the screensaver

The yellow jumper is wired to the speaker mute control: set the **screensaver** to **3 seconds, 1% backlight** (the diagram's older annotation says 10s — the current setting is 3s), and the speaker mutes as soon as the screen sleeps. Music stops by itself after a few seconds of inactivity, no need to touch the radio.
