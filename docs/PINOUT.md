# WS-UC06 Pin Mapping

This document defines the authoritative mapping between MCU GPIOs and board functions.

Always use this file as the reference for firmware and ESPHome configuration.

---

## Main I/O

| Name            | GPIO   | Description |
|-----------------|--------|------------|
| Relay1          | GPIO18 | Relay output channel 1 |
| Relay2          | GPIO19 | Relay output channel 2 |
| Out1            | GPIO15 | PWM output via optocoupler |
| In1             | GPIO14 | Opto-isolated digital input |
| LV IN1 (FLOW)   | GPIO06 | 5 V sensor input (5V / SIG / GND), level shifted to 3.3 V |
| LV IN2          | GPIO07 | 5 V sensor input (5V / SIG / GND), level shifted to 3.3 V |

---

## Auxiliary Pin Header

| Pin Label | GPIO / Rail | Description |
|----------|-------------|------------|
| 5V       | 5 V rail    | 5 V output supply |
| 3.3V     | 3.3 V rail  | 3.3 V output supply |
| TXD0     | GPIO11      | UART0 TX |
| RXD0     | GPIO12      | UART0 RX |
| IO08     | GPIO08      | Free GPIO |
| IO09     | GPIO09      | Free GPIO |
| IO22     | GPIO22      | Free GPIO |
| GND      | GND         | Ground reference |

---

## Notes

- LV IN ports are **not isolated** and provide sensor power (5V / SIG / GND).
- In1 is an opto-isolated low-voltage digital input.
- Relays are intended for power switching.
