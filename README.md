# WS-UC06 — ESP32-C6 Universal Sensor Controller

> **⚠️ Important:**
> **WS-UC06 is a hardware reference platform, not a finished product.**

**Status:** Test batch · Hardware under active development · Not production ready

WS-UC06 is a compact ESP32-C6 based controller board designed as a general-purpose hardware platform for sensor acquisition, relay control and protected low‑voltage I/O.
It is intended for ESPHome projects, rapid prototyping and small‑series custom controllers.

This repository is **hardware‑first**. It contains the complete KiCad design, power architecture, enclosure models and reference configuration files.

---

## Documentation

All authoritative technical documentation is located in the `docs/` directory:

* Pin mapping: [`docs/PINOUT.md`](docs/PINOUT.md)
* Quick start: [`docs/QUICKSTART.md`](docs/QUICKSTART.md)
* Flashing & programming: [`docs/FLASHING.md`](docs/FLASHING.md)
* Hardware errata: [`docs/ERRATA.md`](docs/ERRATA.md)
* Manufacturing & test procedure: [`docs/MANUFACTURING.md`](docs/MANUFACTURING.md)

All firmware development and ESPHome configuration **must use the pin mapping defined in `PINOUT.md`.**

---

## Repository Structure

```
ws-uc06/
├── README.md
├── LICENSE
├── docs/
│   ├── PINOUT.md
│   ├── QUICKSTART.md
│   ├── FLASHING.md
│   ├── ERRATA.md
│   └── MANUFACTURING.md
├── esphome/
└── hardware/
```

---

## Design Philosophy

WS‑UC06 is intended as a reusable controller core:

* Transparent power architecture
* Electrically protected low‑voltage I/O
* Modular usage
* Clean separation between hardware and firmware

It is a controller base, not a finished product.
