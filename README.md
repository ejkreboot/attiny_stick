# KorTech USB-C ATtiny Programmer
cole67/attiny_stick
**NOTE:** This is version 0.1, and DOES NOT WORK due to some misunderstandings on my part about the reset pin. Version 0.2 coming in a few days.

A compact, USB-C–powered programming tool for ATtiny microcontrollers. Designed to be tiny, reliable, and easy to assemble (via JLCPCB), this board hosts an ATmega32U4 running ArduinoISP firmware and provides a zero-fuss way to flash ATtiny chips.

KorTech: boldly going wherever my DIY whims take me.

## ✨ Features

* **USB-C interface**
  Native USB thanks to the ATmega32U4 — no external USB-serial chip required.
* **ATtiny programming socket**
  Drop-in footprint for ATtiny85 (or other 8-pin ATtiny chips) using standard ISP pins.
* **Standard 2×3 ISP header**
  Allows programming of off-board ATtiny/AVR devices as well.
* **Status LEDs**
  * **White:** Heartbeat (programmer running)
  * **Red:** Error
  * **Blue:** Data / activity
* **Open hardware** Free and open source under the MIT license.

## 📦 What’s On the Board

* **MCU:** ATmega32U4-MU
  To run the ArduinoISP sketch — USB native, so no CH340/FT232 needed.
* **Clock:** 16 MHz crystal + loading caps
* **Decoupling:** 100 nF + bulk caps at each VCC region
* **Reset circuit:** diode + pull-up consistent with Arduino Leonardo design
* **Programming socket:** 8-pin ZIF-style or standard DIP-8 footprint
* **JLCPCB-friendly footprinting:**
  * Encroached, untented vias under QFN (per Microchip guidelines)
  * Components only from JLC’s Basic/Extended parts library (basic parts wherever possible)

## 🔧 How It Works

1. The ATmega32U4 is flashed once (via external ISP) with **ArduinoISP**.
2. After that, the board enumerates as a USB device.
3. Close the ISP jumper with solder to prevent premature reset during serial programming activities.
4. Insert an ATtiny into the socket, or connect an external target via the 2×3 ISP header.
5. Upload sketches through the Arduino IDE using “Programmer: Arduino as ISP”.

## 🛠 Getting Started

### 1. Flash the 32U4

Use an external programmer (any AVR ISP, or another Arduino running ArduinoISP).

Burn:

* Bootloader (optional)
* ArduinoISP sketch

Recommended fuses for programmer mode:

* 16 MHz external crystal
* Brown-out detection on
* SPIEN enabled

### 2. Connect via USB-C

The board will enumerate similarly to an Arduino Leonardo.

### 3. Insert an ATtiny

Supported by default:

* ATtiny25/45/85
* ATtiny13A (with adjusted clock settings)

### 4. Upload sketches

In Arduino IDE:

* **Tools → Board:** select your ATtiny target
* **Tools → Programmer:** Arduino as ISP
* **Tools → Clock:** Select the ATtiny clock speed/frequency you want (e.g., 8 MHz internal).
* **Tools → Burn Bootloader**: This writes the fuse bits according to the selected clock. 
  (ATtiny has no bootloader; this step just programs the fuses.) 
  Do this once per ATtiny chip after choosing the clock.
* **Sketch → Upload Using Programmer**

## 📝 Board Revisions

* **Rev 1.0 — 2025-11-26**
  Initial release.

## 📂 Repository Structure

```
/hardware
  /schematics
  /pcb
  /gerbers
/firmware
  arduinoisp_32u4/
docs/
LICENSE
README.md
```

## 📜 License

This project is **Open Source Hardware**, released under the **MIT License**.

Silkscreen notation used:

```
[OSHW] MIT
```

## 🙌 Credits

Designed by **KorTech** — where childhood branding dreams never die. Inspired by the broader open hardware community.
