# WS-UC06 Flashing & Programming

This document covers programming WS-UC06 using USB-C (development/field) and pogo-pin pads (production/test fixtures).

---

## Supported Methods

1. **USB-C** — recommended for development and in-field flashing
2. **Pogo-pin pads** — recommended for production programming and automated testing

---

## Flashing via USB-C

### Prerequisites

* ESPHome installed (recommended), or `esptool.py`
* USB-C data cable

### ESPHome

1. Prepare a configuration file (example):

   * `esphome/ws-uc06.example.yaml`
2. Flash and monitor:

```bash
esphome run ws-uc06.yaml
```

### esptool

If you have a prebuilt firmware binary:

```bash
esptool.py --chip esp32c6 write_flash 0x0 firmware.bin
```

Notes:

* If the board does not enter bootloader mode automatically, use **BOOT** + **EN/RESET** as described below.

---

## Bootloader Mode (Manual)

Use this if flashing fails or the device does not enter download mode.

1. Hold **BOOT**
2. Toggle **EN/RESET** (press and release)
3. Release **BOOT**
4. Start flashing

---

## Flashing via Pogo Pins

Pogo programming is intended for fixtures. The exact pad mapping depends on your fixture design, but the typical signals are:

* **3.3V**
* **GND**
* **TX** (UART)
* **RX** (UART)
* **EN/RESET**
* **BOOT**

### Typical Production Sequence

1. Place board in fixture (pogo pins engaged)
2. Apply power (3.3 V or controlled power from fixture)
3. Assert **BOOT** and toggle **EN/RESET** to enter download mode
4. Flash firmware
5. Release **BOOT** / **EN**
6. Reset and run a smoke test (USB enumeration, basic I/O)

---

## Post-Flash Checklist

* Board boots without reboot loops
* USB enumerates (if USB is used)
* Basic I/O test:

  * Relay1 / Relay2 toggle
  * In1 changes state when driven
  * LV IN1 / LV IN2 changes state
  * Out1 PWM signal present

---

## Troubleshooting

* **No USB device appears:** try a different cable (must support data), different USB port, or power cycle.
* **Flashing times out:** use manual bootloader mode.
* **Garbage logs on UART:** check baud rate and ground reference.
* **Fixture flashing unreliable:** check pogo alignment, pad cleanliness, and fixture grounding.
