# Q-Farming Node ESP — Board Documentation

| | |
|---|---|
| **Board** | Node ESP V1.2 |
| **Company** | Qareeb (Algeria) |
| **Project** | Q-Farming |
| **Document revision** | 1.0 — initial release, 9 December 2026 |
| **Design files** | `Node ESP V1.2.kicad_sch`, `Node ESP V1.2.kicad_pcb` (KiCad 10.0.1) |
| **Audience** | Firmware engineers, hardware designers, integration and test |

---

## Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Power System](#3-power-system)
4. [Power Control and Sleep](#4-power-control-and-sleep)
5. [Connectors and External Interfaces](#5-connectors-and-external-interfaces)
6. [GPIO Map](#6-gpio-map)
7. [Buses, Addresses and Signals](#7-buses-addresses-and-signals)
8. [Radio Interfaces](#8-radio-interfaces)
9. [Indicators, Test Points and Switches](#9-indicators-test-points-and-switches)
10. [Electrical Characteristics](#10-electrical-characteristics)
11. [Mechanical and Layout](#11-mechanical-and-layout)
12. [References](#12-references)

---

# 1. Overview

The Node ESP is a battery-powered field node for agricultural soil monitoring. It is installed at
the measurement point, collects readings from the soil sensors over a wired RS-485 bus, determines
its own position by GNSS, and reports the data upstream.

A position fix is mandatory, not optional. Every sample is recorded against the coordinates of the
spot it was taken from, so a node without a fix cannot produce a usable measurement.

The board carries three radio interfaces and one wired interface:

| Interface | Device | Role |
|---|---|---|
| GNSS | u-blox NEO-M9N | Position and time reference for every report |
| 2.4 GHz LoRa | Ebyte E28-2G4M27SX | Primary link — direct to the gateway or the weather station; also operates as part of a mesh |
| LTE Cat 1 bis | Quectel EG915U | Backup link, used when LoRa is out of range |
| RS-485 | MAX3485 | Wired soil-sensor bus |

LoRa is the normal reporting path. A node can reach the gateway directly, reach the weather station
directly, or forward through neighbouring nodes in a mesh, depending on where it is installed. LTE
is the fallback for sites where the 2.4 GHz path cannot close.

## 1.1 What Changed in This Version

V1.2 replaces the timer-based wake of the earlier board.

The previous revision used a **TPL5110** nano-power system timer to switch the board on at a fixed
hourly interval. In service the interval proved unreliable — the timer did not hold an accurate
period — so it could not be used as the sampling clock. V1.2 removes the timer entirely and gives
control of both the peripheral power rail and the wake schedule to the ESP32-S3.

The consequence is that interval timing now comes from the ESP32-S3's internal RC oscillator, which
is adequate for scheduling a measurement cycle but is not a time reference. A further board
revision that adds an external RTC is planned and will be documented separately; this document
covers V1.2 only.

## 1.2 The Peripheral Power Domain

Most ESP32 nodes keep every peripheral regulator powered and rely on each peripheral's own sleep
mode. That leaks: GNSS backup domains, LoRa oscillators, RS-485 bias networks and level shifters
each draw milliamps.

The Node ESP instead removes power from the entire peripheral domain. The board has two independent
3.3 V rails:

- `+3.3V_ESP` — present whenever input power is present. Supplies the ESP32-S3 and nothing else of consequence.
- `+3.3V` — supplies every peripheral and is switched off by the ESP32 itself through a single GPIO.

The result is a deep-sleep current of approximately **330 µA** for the whole board. This is the
defining property of the design and every firmware decision should preserve it.

## 1.3 Board at a Glance

| Parameter | Value |
|---|---|
| Battery | 3S 18650 Li-ion, 11.1 V nominal / 12.6 V full |
| Battery protection | 3S BMS module on-board |
| Regulated rails | `+3.3V`, `+3.3V_ESP`, `+3V8`, `VCC_SENSOR1` |
| Bench power | USB-C 5 V and/or FTDI 5 V header |
| On-board charger | None — the pack is charged externally |
| Cellular | LTE Cat 1 bis, nano-SIM |
| GNSS | GPS / GLONASS / Galileo / BeiDou, active antenna |
| Local radio | 2.4 GHz LoRa, up to +27 dBm conducted |
| Wired sensor | RS-485 half-duplex, 120 Ω terminated, with switched 12 V sensor supply |
| Programming | Native USB-Serial-JTAG via USB-C, or UART0 via the FTDI header |
| Deep-sleep current | ≈ 330 µA |
| Board size | 145.57 mm × 138.71 mm, 4 copper layers |
| Mounting | Four M3 holes, 64.00 mm × 128.69 mm pattern |

---

# 2. Architecture

## 2.1 Functional Block Diagram

```text
┌─────────────────────────────────────────────────────────┐
│   ESP32-S3-WROOM-1  (U13)                               │
│   Wi-Fi / BLE  ·  native USB-Serial-JTAG                │
└────┬───────────┬───────────┬───────────┬───────────┬────┘
   UART1        I²C        SPI2        UART0       ADC1
     │           │           │           │           │
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│ EG915U  │ │ NEO-M9N │ │   E28   │ │   J12   │ │ divider │
│   LTE   │ │  GNSS   │ │ 2.4 GHz │ │  FTDI   │ │ battery │
│  IO14   │ │  IO18   │ │  IO40   │ │   5 V   │ │   IO2   │
└─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘
```

## 2.2 Control Ownership

The ESP32-S3 owns every power domain and every radio's reset line. There is no supervisory
controller and no hardware watchdog: the board's behaviour is determined entirely by firmware.

| Function | Controlled by | Component affected |
|---|---|---|
| Peripheral 3.3 V rail | IO7, through switch S2 | U10 TPS629210 buck — enable pin |
| LTE 3.8 V rail | IO14 (`EN_LTE`) | U20 TPS54540B buck — enable pin |
| LTE reset | IO6 | Q3 BC847 driving U19 EG915U `RESET_N` |
| GNSS rail | IO18 | U16 TPS22810 load switch — enable pin |
| GNSS reset | IO17 | U4 NEO-M9N `RESET_N` |
| LoRa rail | IO40 | U15 TPS22810 load switch — enable pin |
| LoRa reset | IO41 | U1 E28 module `RESET` |
| LoRa RX / TX enable | IO39 / IO42 | U1 E28 module `RXEN` / `TXEN` |
| RS-485 rail | IO21 | U6 TPS22810 load switch — enable pin |
| Sensor boost input | IO47 | U11 TPS22810 load switch — enable pin |
| Wake / arm state | IO1 (input) | S1 slide switch |

## 2.3 Reading Paths

| Data | Path into the ESP32 |
|---|---|
| Sensor measurements | RS-485 transceiver U9 MAX3485 on J4 (IO3 / IO15 / IO16) |
| Battery voltage | Resistor divider R21 / R26 → IO2 (ADC1) |
| Position and time | GNSS module U4 NEO-M9N over I²C, address `0x42` |
| Cellular registration state | `NET_STATUS` LED D13 on the board; authoritative state from the AT interface over UART1 |
| LoRa packets | E28 module over SPI2, interrupt on IO48 |
| LoRa busy flag | E28 module `BUSY` → IO38 |
| User wake request | Slide switch S1 → IO1 |

---

# 3. Power System

## 3.1 Power Path

```text
  3S pack (U14) ──► BMS (U8) ──► SW2 ──► +12V_BAT ──► D2 ─┐
                                                          │
  USB-C VBUS (J1) ───────────────────────► D12 ───────────┤
  FTDI 5 V (J12)  ───────────────────────► D5 ────────────┴──► TPS_PWR

  TPS_PWR ──┬──► U12 TPS629210 ──► +3.3V_ESP ──► ESP32-S3 (U13)   always on
            ├──► U10 TPS629210 ──► +3.3V
            └──► U20 TPS54540B ──► +3V8

  +3.3V ──┬──► U6  TPS22810 ──► VCC_MAX_SW ──► U9 MAX3485
          ├──► U15 TPS22810 ──► VCC_LORA   ──► U1 E28
          └──► U16 TPS22810 ──► VCC_GPS_SW ──► U4 NEO-M9N

  +12V_BAT ──► U11 TPS22810 ──► VCC_MT3608 ──► U7 MT3608 ──► VCC_SENSOR1
```

## 3.2 Input Sources and Priority

Three sources are diode-OR'd into `TPS_PWR`:

| Source | Diode | Behaviour |
|---|---|---|
| `+12V_BAT` | D2 (SS34) | Dominant — supplies the board whenever SW2 is on and the pack is charged |
| USB-C `VBUS` (J1) | D12 | Takes over when the battery is switched off, flat or absent |
| FTDI 5 V (J12 pin 4) | D5 | Bench and flashing power |

The battery always wins while it is present, so nothing reverse-charges the cells. There is no
on-board charger: the pack must be charged with an external 3S charger.

USB-C delivers roughly 4.6–4.7 V at `TPS_PWR` after D12. That is adequate for the 3.3 V rails and
for GNSS and LoRa, but it leaves little margin for the 2 A LTE transmit pulse. Bench-test LTE on
battery or on a current-limited bench supply.

## 3.3 Regulators

| Rail | Component | Device | Topology | Output | Enabled by |
|---|---|---|---|---|---|
| `+3.3V_ESP` | U12 | TPS629210 | Synchronous buck, 1 A | 3.31 V | Tied to `TPS_PWR` — always on |
| `+3.3V` | U10 | TPS629210 | Synchronous buck, 1 A | 3.31 V | `/EN_TPS` (IO7 via S2) |
| `+3V8` | U20 | TPS54540B | Asynchronous buck, 5 A | 3.80 V | IO14 (`EN_LTE`) |
| `VCC_SENSOR1` | U7 | MT3608 module | Boost | Set by trim pot | IO47 (through U11) |

Both 3.3 V converters run in automatic PFM/PWM mode, so efficiency stays high at light load.
The LTE converter switches at a fixed frequency set by R59 and is compensated for a 5 A ceramic
output bank.

**U7 MT3608 output voltage.** `VCC_SENSOR1` is produced by an MT3608 boost module whose setpoint is
set by an on-module trim pot. Because a boost converter cannot regulate below its input, the
setpoint must sit above the highest battery voltage (12.6 V). The value is marked on the module and
should be recorded on the assembly drawing; confirm it against the connected sensor's input range
before first use.

## 3.4 Switched Peripheral Rails

Four TPS22810 load switches gate the peripheral supplies. Each has a 10 kΩ pulldown on EN, a 1 kΩ
output quick-discharge resistor, and a 10 nF soft-start capacitor, so every rail is off at reset
and collapses quickly when released.

| Component | Device | Input | Output | Enable | Load |
|---|---|---|---|---|---|
| U6 | TPS22810 | `+3.3V` | `VCC_MAX_SW` | IO21 | U9 MAX3485 and its bias network |
| U11 | TPS22810 | `+12V_BAT` | `VCC_MT3608` | IO47 | U7 MT3608 boost input |
| U15 | TPS22810 | `+3.3V` | `VCC_LORA` | IO40 | U1 E28 module |
| U16 | TPS22810 | `+3.3V` | `VCC_GPS_SW` | IO18 | U4 NEO-M9N and its I²C pull-ups |

U6, U15 and U16 are fed from `+3.3V`, so they are doubly gated: their own enable must be high
*and* the peripheral rail must be on. U11 is fed directly from `+12V_BAT` and is gated only by
IO47.

## 3.5 Rail Summary

| Rail | Nominal | Source | State in deep sleep |
|---|---|---|---|
| `+12V_BAT_main` | 9.0–12.6 V | BMS output | Present |
| `+12V_BAT` | 9.0–12.6 V | SW2 | Present |
| `TPS_PWR` | 9.0–12.4 V | Diode-OR | Present |
| `+3.3V_ESP` | 3.31 V | U12 TPS629210 | **Present** |
| `+3.3V` | 3.31 V | U10 TPS629210 | Off |
| `+3V8` | 3.80 V | U20 TPS54540B | Off |
| `VCC_LORA` | 3.3 V | U15 TPS22810 | Off |
| `VCC_GPS_SW` | 3.3 V | U16 TPS22810 | Off |
| `VCC_MAX_SW` | 3.3 V | U6 TPS22810 | Off |
| `VCC_MT3608` | 9.0–12.6 V | U11 TPS22810 | Off |
| `VCC_SENSOR1` | Setpoint | U7 MT3608 | Off |
| `VDD_EXT` | 1.8 V | U19 EG915U pin 29 | Off |
| `VCC_RF` | ≈ 3.3 V | U4 NEO-M9N pin 9 | Off |
| `V_BCKP` | 3.3 V or cell | D6 diode-OR | Cell |
| `USIM1_VDD` | 1.8 / 3.0 V | U19 EG915U pin 43 | Off |

## 3.6 Battery Monitoring

```text
   +12V_BAT ──[ R21 30 kΩ ]──┬──► Battery_Level ──► IO2 (ADC1_CH1)
                             │
                       [ R26 10 kΩ ]
                             │
                            GND
```

| Property | Value |
|---|---|
| Divider ratio | 10 / (30 + 10) = 0.25 |
| 12.6 V full pack | 3.15 V at the tap |
| 9.0 V pack | 2.25 V at the tap |
| Scale factor in firmware | Battery volts = ADC volts × 4.0 |
| Divider current | 315 µA continuous |
| Tap source impedance | 7.5 kΩ |

The tap lands on **IO2**, which is ADC1 channel 1. ADC1 is independent of the radio, so a
measurement is valid even while Wi-Fi or LoRa is active. At 12 dB attenuation the input range is
approximately 0–3.1 V, so a fully charged pack sits at the very top of the range and may clip;
treat any reading near full scale as "pack full".

Because the source impedance is 7.5 kΩ, the ADC sample window must be long enough for the
sample-and-hold capacitor to settle — one to a few microseconds, not the minimum setting.

## 3.7 Power Budget

| State | Typical current at 12.6 V |
|---|---|
| Deep sleep | ≈ 330 µA |
| Idle, peripherals on, radios idle | ≈ 2–3 mA + BMS quiescent |
| GNSS tracking | ≈ 30 mA |
| LoRa receive | ≈ 40 mA |
| LoRa transmit at +27 dBm | ≈ 800 mA peak |
| LTE registered, idle | ≈ 90 mA |
| LTE transmit, Cat 1 bis | ≈ 1.8 A peak, ~500 mA average |

The converters are sized well beyond these figures. The dominant design constraint is the sleep
budget, not the peak load.

## 3.8 Battery Pack and Protection

The pack is held in a 3-cell 18650 holder (U14) with intermediate taps at 4.2 V, 8.4 V and 12.6 V.
A 6-pin 3S BMS module (U8) provides over-charge, over-discharge, over-current and short-circuit
protection. SW2 is the master disconnect between the BMS and the board.

**S3 and S4 are service switches, not operating controls.** Closing S3 bypasses the BMS positive
FET path and closing S4 bypasses the negative path, connecting the cells directly to the board.
They exist to recover a board whose BMS has latched off. Both must stay open in the field, and
the silkscreen and assembly notes mark them accordingly.

---

# 4. Power Control and Sleep

This is the board's defining feature.

## 4.1 The Peripheral Rail Gate

U10's enable pin is pulled down by a 10 kΩ resistor, and the ESP32's IO7 is high-impedance from
reset until firmware configures it. Therefore **the peripheral rail is off at cold boot**, and
the firmware must explicitly turn it on. Inserting a battery does not power any peripheral.

The gate is routed through slide switch **S2** (`TEST | ESP`):

| S2 position | `/EN_TPS` driven by | Effect |
|---|---|---|
| **TEST** | `+3.3V_ESP` (hard high) | Peripheral rail permanently on — bench work only |
| **ESP** | IO7 | Rail on only while firmware holds IO7 high |

In TEST the ESP32 has no control over the peripheral rail and cannot reach the sleep current in
§4.4. **Boards are shipped and deployed with S2 in the ESP position.**

## 4.2 State Table

| # | S2 | IO7 | `+3.3V` | `+3.3V_ESP` | Description |
|---|---|---|---|---|---|
| 1 | TEST | any | ON | ON | Bench mode |
| 2 | ESP | high | ON | ON | Normal run |
| 3 | ESP | low | OFF | ON | Firmware-initiated sleep |
| 4 | ESP | high-Z | OFF | ON | Cold boot, before firmware runs |
| 5 | ESP | high-Z | OFF | ON | Wake on switch or timer |
| 6 | — | — | OFF | OFF | No pack and no USB |

State 4 is the default power-on state, which gives a controlled, firmware-sequenced start-up.

## 4.3 Power Sequencing

The order in which the rails and peripheral enables are raised at wake-up, and released before
sleep, is a firmware decision. It will depend on the final application behaviour and on the
start-up requirements of each module.

**To be documented by the firmware engineer** once the sequence is implemented and verified on
hardware. Until then, the hardware guarantees only the following:

- Every load-switch enable and the LTE converter enable carry pulldown resistors, so all
  peripheral rails fall if the ESP32 stops driving them.
- The LTE level shifter (U18 TXS0102) takes its output-enable from the module's own 1.8 V
  `VDD_EXT`, so it disables itself whenever the LTE module is unpowered.
- The peripheral rail needs roughly 10 ms to settle after IO7 is driven high, set by the 3.3 V
  converter soft-start and the 220 µF bulk capacitor on `+3.3V`.

## 4.4 Sleep Current

| Contributor | Current |
|---|---|
| Battery divider R21/R26 | 315 µA |
| U12 TPS629210 quiescent current | ≈ 4 µA |
| U12 feedback divider | 4.4 µA |
| ESP32-S3 deep sleep | ≈ 7 µA |
| **Total** | **≈ 330 µA** |

This is an approximation for an ideal board: it assumes every peripheral rail is genuinely at 0 V,
no GPIO is left driving or pulled against a dead rail, and the BMS module's own quiescent draw is
excluded. Real sleep current will be somewhat higher and should be measured on the assembled board.

Battery life is therefore not stated here. It depends on pack capacity and age, temperature, the
BMS quiescent current, the measurement interval and the time spent transmitting, and it should be
measured rather than calculated.

---

# 5. Connectors and External Interfaces

| Ref | Type | Pins | Function |
|---|---|---|---|
| J1 | USB-C receptacle, 16 pin | 16 | 5 V board power, programming and debug over native USB-Serial-JTAG |
| J4 | WAGO 233-504 terminal block | 2×4 | RS-485 bus and switched sensor supply |
| J12 | 2.54 mm header, 6 pin | 6 | UART0 flashing, auto-reset, bench power |
| J3 | SMA | 1 | GNSS antenna, with bias |
| J5 | SMA | 1 | LTE main antenna |
| J6 | SMA | 1 | LTE GNSS / auxiliary antenna, with bias |
| U17 | Nano-SIM socket | 6 | SIM |
| SW2 | Slide switch | 2 | Master battery disconnect, silk `ON/OFF` |
| S1 | Slide switch | 3 | Arm/wake level, silk `+ \| G` |
| S2 | Slide switch | 3 | Peripheral rail source, silk `TEST \| ESP` |
| S3, S4 | Slide switch | 2 | BMS bypass — service only |
| EN1, BOOT1 | Momentary pushbutton | 2 | Reset, download mode |

## 5.1 J4 — Sensor Connector

Four of the eight terminals are used:

| J4 pin | Net | Silk | Function |
|---|---|---|---|
| 1 | `VCC_SENSOR1` | `VCC_SENSOR` | Switched sensor supply from the boost converter |
| 2 | `B1` | `B` | RS-485 inverting line |
| 3 | `A1` | `A` | RS-485 non-inverting line |
| 4 | GND | `G` | Ground |

The sensor supply is enabled by IO47 and is independent of the RS-485 transceiver's rail, so a
sensor can be power-cycled without disturbing the bus.

## 5.2 J1 — USB-C

| Pin(s) | Net | Function |
|---|---|---|
| A4, A9, B4, B9 | `VBUS` | 5 V input → D12 → `TPS_PWR` |
| A5, B5 | CC1, CC2 | 5.5 kΩ sink resistors to GND |
| A6, B6 | `USB_D+` | → ESD array U2 → IO20 |
| A7, B7 | `USB_D−` | → ESD array U2 → IO19 |
| A8, B8 | SBU1, SBU2 | Not connected |

The port is USB 2.0 only: no Power Delivery, no SuperSpeed, no DTR/RTS. It supplies board power,
and it is also the **programming and debug port** — the ESP32-S3's native USB-Serial-JTAG interface
appears on D+/D− (IO20/IO19), so the board can be flashed and debugged over USB-C with no UART
adapter. Because the JTAG interface controls the chip directly, it can also reset the ESP32 into
download mode without pressing any button.

## 5.3 J12 — Flashing and Debug Header

| J12 pin | Net | Silk | Function |
|---|---|---|---|
| 1 | `CH_DTR` | | DTR from the USB-UART adapter |
| 2 | `TX0` | `TX` | ESP32 TXD0 → adapter RX |
| 3 | `RX0` | `RX` | ESP32 RXD0 ← adapter TX |
| 4 | `FTDI_PWR` | | 5 V input → D5 → `TPS_PWR` |
| 5 | `CH_RTS` | | RTS from the adapter |
| 6 | GND | `GND` | Ground |

DTR and RTS drive a two-transistor network that controls EN and IO0, so esptool can reset and
enter download mode automatically. EN has a 10 kΩ pull-up and 20 nF of capacitance; IO0 has a
10 kΩ pull-up and 10 nF.

Pin 4 is a 5 V input. A 3.3 V adapter will not power the board, because the diode drop leaves
`TPS_PWR` below the converters' minimum input.

## 5.4 Antenna Connectors

| Connector | Silk | Radio | Series element | Bias |
|---|---|---|---|---|
| J3 | `VCC_GPS` | GNSS | 47 pF DC block | `VCC_RF` → 10 Ω → 27 nH choke |
| J5 | `VBATT_RF` | LTE main | 0 Ω link | None — passive antenna |
| J6 | — | LTE GNSS | 100 pF DC block | `+3.3V` → 10 Ω → 47 nH choke |

J3 supplies bias for an active GNSS antenna through the coax, with the DC blocked from the module
input by a 47 pF capacitor. The bias is derived from the module's `VCC_RF` pin, so it is only
present while the GNSS rail is on.

J6 follows the same pattern: the bias is injected on the connector side of a 100 pF DC block and
is fed from the peripheral 3.3 V rail, so it disappears with the rest of the peripheral domain.

The LoRa module has no antenna connector on the PCB — the 2.4 GHz port is the module's own
U.FL/IPEX connector, and there is no RF trace or SMA for it on the board.

---

# 6. GPIO Map

All 41 pins of U13 (ESP32-S3-WROOM-1).

| Pin | Signal | Net | Function | Notes |
|---|---|---|---|---|
| 1 | GND | GND | Ground | |
| 2 | 3V3 | `+3.3V_ESP` | Supply | Always-on rail |
| 3 | EN | `EN_PIN_ESP32` | Chip enable | 10 kΩ pull-up, 20 nF RC, Q1, EN1 |
| 4 | IO4 | `LTE_TX` | UART1 TX → LTE RX | Through level shifter U18 |
| 5 | IO5 | `LTE_RX` | UART1 RX ← LTE TX | Through level shifter U18 |
| 6 | IO6 | `LTE_RESET` | LTE reset drive | High → Q3 → `RESET_N` low |
| 7 | IO7 | `ESP_EN_MAIN` | Peripheral rail enable | To S2, then U10 EN |
| 8 | IO15 | `DE1` | RS-485 DE / RE | High = transmit |
| 9 | IO16 | `RO1` | RS-485 receiver output | |
| 10 | IO17 | `RESET_GPS` | GNSS reset | Active low |
| 11 | IO18 | `ESP_to_GPS` | GNSS rail enable | U16 EN |
| 12 | IO8 | `SDA_GPS` | I²C data | 10 kΩ pull-up to `VCC_GPS_SW` |
| 13 | IO19 | `N` | USB D− | Native USB-Serial-JTAG |
| 14 | IO20 | `P` | USB D+ | Native USB-Serial-JTAG |
| 15 | IO3 | `DI1` | RS-485 driver input | JTAG-select strapping pin |
| 16 | IO46 | — | Unused | Boot strapping pin; not connected |
| 17 | IO9 | `SCL_GPS` | I²C clock | 10 kΩ pull-up to `VCC_GPS_SW` |
| 18 | IO10 | `NSS_LORA` | LoRa SPI chip select | |
| 19 | IO11 | `MOSI_LORA` | LoRa SPI data out | SPI2 default MOSI |
| 20 | IO12 | `SCK_LORA` | LoRa SPI clock | |
| 21 | IO13 | `MISO_LORA` | LoRa SPI data in | SPI2 default MISO |
| 22 | IO14 | `EN_LTE` | LTE 3.8 V enable | 100 kΩ pulldown |
| 23 | IO21 | `ESP_to_MAX` | RS-485 rail enable | U6 EN |
| 24 | IO47 | `ESP_to_SENSOR1` | Sensor boost enable | Controls U11; not a strapping pin |
| 25 | IO48 | `DIO1` | LoRa interrupt | |
| 26 | IO45 | — | Unused | `VDD_SPI` strapping pin; not connected |
| 27 | IO0 | `IO0` | Boot mode | 10 kΩ pull-up, 10 nF, Q2, BOOT1 |
| 28 | IO35 | — | Unused | Not available on octal-PSRAM variants |
| 29 | IO36 | — | Unused | Not available on octal-PSRAM variants |
| 30 | IO37 | — | Unused | Not connected |
| 31 | IO38 | `BUSY_LORA` | LoRa busy input | |
| 32 | IO39 | `RXEN` | LoRa RX enable | |
| 33 | IO40 | `ESP_to_LORA` | LoRa rail enable | U15 EN |
| 34 | IO41 | `RESET_LORA` | LoRa reset | 10 kΩ pull-up, 100 nF |
| 35 | IO42 | `TXEN` | LoRa TX enable | |
| 36 | RXD0 | `RX0` | UART0 RX | From J12 |
| 37 | TXD0 | `TX0` | UART0 TX | To J12 |
| 38 | IO2 | `Battery_Level` | Battery sense | ADC1 channel 1 |
| 39 | IO1 | `EXT_BUTTON` | Arm/wake switch | RTC GPIO, EXT1 wake source |
| 40 | GND | GND | Ground | |
| 41 | GND | GND | Ground | Exposed thermal pad |

## 6.1 Boot Strapping Pins

| Pin | Strap | Effect | On this board |
|---|---|---|---|
| IO0 | Boot mode | Low at reset = download mode | 10 kΩ pull-up, BOOT1 button |
| IO3 | JTAG source | Selects JTAG signal source | Driven by the RS-485 driver input |
| IO45 | `VDD_SPI` select | Flash voltage selection | Not connected; internal pull applies |
| IO46 | Boot mode | ROM messaging / boot selection | Not connected |

IO46 and IO45 must not be driven high during reset. Neither carries a signal in this design, so
the constraint is satisfied by leaving them unconnected.

IO47, which carries the sensor-boost enable, is **not** a strapping pin — the enable can be driven
freely at any time, and a 10 kΩ pulldown holds the boost off through reset.

---

# 7. Buses, Addresses and Signals

## 7.1 Bus Map

| Bus | Pins | Device | Address / rate | Notes |
|---|---|---|---|---|
| I²C | IO8 SDA, IO9 SCL | NEO-M9N | **`0x42`** | 100–400 kHz |
| SPI2 | IO10 CS, IO11 MOSI, IO12 SCK, IO13 MISO | E28-2G4M27SX | Up to 18 MHz | 10 MHz recommended initially |
| UART1 | IO4 TX, IO5 RX | EG915U | 115200 8N1 | No hardware flow control |
| UART0 | TXD0, RXD0 | J12 header | Any | Flashing and console |
| RS-485 | IO3, IO15, IO16 | MAX3485 | Application-defined | Half-duplex |

## 7.2 I²C

The bus has exactly one device: the GNSS receiver at **address `0x42`** (the u-blox default for
I²C). Both lines are pulled up by 10 kΩ resistors that terminate on the **switched** GNSS rail
`VCC_GPS_SW`, not on `+3.3V`.

Practical consequences:

- The bus is only reachable while the GNSS rail is on. Enable IO18 before any transaction.
- Do not leave internal pull-ups enabled on IO8/IO9 in sleep: they would hold the lines at 3.3 V
  and leak current through the external resistors into the dead rail.
- The module's interface-select pin is pulled up, which selects I²C rather than SPI or UART.

## 7.3 SPI — LoRa

The E28 module uses SPI2. The board wiring matches the ESP32-S3's default SPI2 IO_MUX assignment,
so the bus is configured with the ordinary pin numbers and no GPIO-matrix remapping is needed.

| Signal | ESP32 pin | Direction | Module pin | Module name |
|---|---|---|---|---|
| `NSS_LORA` | IO10 | out | 6 | `NSS` |
| `MOSI_LORA` | IO11 | out | 4 | `MOSI_RX` |
| `SCK_LORA` | IO12 | out | 5 | `SCK` |
| `MISO_LORA` | IO13 | in | 3 | `MISO_TX` |

The module's pin names are written from the module's own perspective: `MOSI_RX` is an input and
`MISO_TX` is an output. On the board, U1 pin 4 (module input) is driven by IO11 and U1 pin 3
(module output) drives IO13.

Beyond the four SPI lines, the module has a reset (IO41), a busy output (IO38), an interrupt
(IO48), and separate RX/TX enable inputs (IO39, IO42).

## 7.4 UARTs

| Port | Pins | Peer | Purpose |
|---|---|---|---|
| UART0 | TXD0 / RXD0 | J12 | Flashing, console, auto-reset |
| UART1 | IO4 / IO5 | EG915U | AT command and data channel |
| LTE debug | TP13 / TP24 | EG915U debug UART | Module firmware traces |

UART1 crosses a TXS0102 level shifter (U18): the ESP32-side reference is `+3.3V`, the module-side
reference is the module's 1.8 V `VDD_EXT`. The shifter's output enable is derived from `VDD_EXT`,
so the translator disables itself when the LTE module is unpowered.

Only TX and RX are connected. **Hardware flow control is not available** — the UART must be run
without RTS/CTS.

## 7.5 RS-485

| MAX3485 pin | Net | ESP32 pin | Function |
|---|---|---|---|
| `RO` | `RO1` | IO16 | Receiver output |
| `RE` | `DE1` | IO15 | Receiver enable, active low |
| `DE` | `DE1` | IO15 | Driver enable, active high |
| `DI` | `DI1` | IO3 | Driver input |
| `A` | `A1` | — | Non-inverting bus line |
| `B` | `B1` | — | Inverting bus line |
| `VCC` | `VCC_MAX_SW` | — | Switched 3.3 V |

`RE` and `DE` are tied together, so a single GPIO selects direction: high transmits, low receives.

The bus is terminated with 120 Ω across A–B and has a failsafe bias network of 47 kΩ to the rail
and 47 kΩ to ground, which yields roughly 4 mV of differential bias — appropriate for a short bus
with few nodes. Series 51 Ω resistors and TVS diodes protect the connector side.

Because the transceiver is powered from `VCC_MAX_SW`, the bus is unbiased while the node sleeps.
If another node depends on this bias, that node must supply its own.

---

# 8. Radio Interfaces

## 8.1 LTE — Quectel EG915U

| Property | Value |
|---|---|
| Part | `EG915NEUAP-N06-SGNSA`, LTE Cat 1 bis |
| Supply | `+3V8`, 3.80 V, up to 2 A peak |
| Rail enable | IO14, active high |
| Reset | IO6, active high into the driver transistor |
| Network LED | `NET_STATUS` → Q4 → D13 |
| SIM | Nano-SIM in U17 |
| UART | 115200 8N1, TX/RX only |

The module's `PWRKEY` is tied low through a 220 Ω resistor, so the module powers up
automatically whenever `+3V8` appears. It cannot be shut down through `PWRKEY`; use the module's
own power-down command and then drop IO14.

The module's `STATUS` output is **not connected** on this board. Cellular registration state is
reported two ways: the `NET_STATUS` LED D13 on the board, and the module's own AT interface over
UART1, which is the authoritative source.

`RESET_N` relies on the module's internal pull-up; by design there is no external pull-up on this
net, and none is required. The driver transistor's collector is left open.

The SIM interface carries `USIM1_VDD`, `USIM1_RST`, `USIM1_CLK` and `USIM1_DATA`, with a
four-channel ESD array and 33 pF load capacitors on the clock and data lines. SIM presence
detection is not wired, so the card cannot be detected in firmware.

## 8.2 GNSS — u-blox NEO-M9N

| Property | Value |
|---|---|
| Part | NEO-M9N |
| Constellations | GPS, GLONASS, Galileo, BeiDou |
| Interface | I²C, address `0x42` |
| Supply | `VCC_GPS_SW`, switched 3.3 V |
| Rail enable | IO18 |
| Reset | IO17, active low |
| Backup domain | `V_BCKP`, from `+3.3V` or coin cell B4 |
| Antenna | Active, biased through J3 |

The module's interface-select pin is pulled up, which selects I²C. `SDA`/`SCL` are IO8/IO9 with
10 kΩ pull-ups to the switched rail.

**Backup domain.** `V_BCKP` is diode-OR'd from the peripheral 3.3 V rail and from a coin cell.
While the board is awake the main rail supplies the backup domain; during sleep, when the
peripheral rail is off, the coin cell takes over and preserves the ephemeris and RTC. At the
module's 15–30 µA backup current the cell is a service item with roughly a one-year life. If the
cell is absent, the module performs a cold start on the next wake, which costs tens of seconds of
time-to-first-fix.

**Not connected on this board:** the module's UART, `TIMEPULSE` (PPS), `EXTINT`, `SAFEBOOT`,
`LNA_EN` and USB pins.

## 8.3 LoRa — Ebyte E28-2G4M27SX

| Property | Value |
|---|---|
| Module | E28-2G4M27SX |
| Band | 2.4 GHz ISM |
| Output power | Up to +27 dBm conducted, firmware-selectable |
| Interface | SPI2 (see §7.3) |
| Supply | `VCC_LORA`, switched 3.3 V, 220 µF local bulk |
| Rail enable | IO40 |
| Reset | IO41, active low, 10 kΩ pull-up |
| Antenna | Module's own U.FL/IPEX connector |

| Module pin | Name | Direction | Net |
|---|---|---|---|
| 1 | `VCC` | power | `VCC_LORA` |
| 3 | `MISO_TX` | output | `MISO_LORA` → IO13 |
| 4 | `MOSI_RX` | input | `MOSI_LORA` → IO11 |
| 5 | `SCK` | input | `SCK_LORA` → IO12 |
| 6 | `NSS` | input | `NSS_LORA` → IO10 |
| 8 | `RXEN` | input | `RXEN` → IO39 |
| 9 | `TXEN` | input | `TXEN` → IO42 |
| 11 | `RESET` | input | `RESET_LORA` → IO41 |
| 12 | `BUSY` | output | `BUSY_LORA` → IO38 |
| 13 | `DIO1` | output | `DIO1` → IO48 |

DIO2 and DIO3 are unconnected, and the SPI2 lines are the only data path.

**Output power.** The PA is capable of +27 dBm conducted. The transmitter must be configured to
the level permitted in the deployment region; the 2.4 GHz EIRP limit applicable in Algeria and
under ETSI EN 300 328 is +20 dBm, so a conducted setting of about +18 dBm leaves headroom for
antenna gain. Lower settings also reduce peak current substantially.

---

# 9. Indicators, Test Points and Switches

## 9.1 LEDs

| Ref | Silk | Meaning |
|---|---|---|
| D1 | `Power LED` | Peripheral rail is on. Extinguishes in deep sleep, so it doubles as a sleep indicator. |
| D13 | `Net LED` | LTE network status, driven by the module's `NET_STATUS` output |

## 9.2 Switches and Buttons

| Ref | Silk | Type | Function |
|---|---|---|---|
| SW2 | `ON/OFF` | Slide | Master battery disconnect |
| S1 | `+ \| G` | Slide | Arm/wake level on IO1 |
| S2 | `TEST \| ESP` | Slide | Peripheral rail source select |
| S3 | — | Slide | BMS positive bypass — service only |
| S4 | — | Slide | BMS negative bypass — service only |
| EN1 | — | Pushbutton | ESP32 reset |
| BOOT1 | — | Pushbutton | Download mode |

S1 is a level selector, not a momentary button: its position persists, so firmware can read IO1
after wake and know which state was requested. IO1 is an RTC GPIO and is a valid deep-sleep wake
source. The 10 kΩ resistors in series with the switch are current limiting, not pull resistors,
and carry no DC current into a high-impedance input.

## 9.3 Test Points

| TP | Net | Silk | Use |
|---|---|---|---|
| TP1 | `ESP_to_MAX` | | RS-485 rail enable |
| TP2, TP8 | `TPS_PWR` | `TPS_PWR` | Pre-regulator bus |
| TP3 | `+12V_BAT` | `+12V` | Post-switch battery |
| TP4, TP5, TP6 | GND | `GND` | Ground |
| TP7 | `VBUS` | `VBUS` | USB 5 V |
| TP9 | `VCC_MAX_SW` | `VCC_MAX_SW` | RS-485 rail |
| TP12 | `D_SEL` | `D_SEL` | GNSS interface select |
| TP13 | `DBG_TXD` | `TXD` | LTE debug UART |
| TP14 | `/EN_TPS` | `EN_TPS` | Peripheral rail enable |
| TP15 | `+3.3V_ESP` | `+3.3V_ESP` | ESP rail |
| TP16 | `ESP_to_GPS` | `ESP_to_GPS` | GNSS rail enable |
| TP17 | `VCC_MT3608` | `VCC_MT3608` | Boost input |
| TP18 | `VCC_SENSOR1` | `VCC_SENSOR` | Boost output |
| TP19, TP22 | `VCC_GPS_SW` | `+3.3V_GPS` | GNSS rail |
| TP20 | `+3.3V` | `+3.3V` | Peripheral rail |
| TP21 | `ESP_to_SENSOR1` | `ESP_TO_SENSOR` | Boost enable |
| TP23 | `ESP_to_LORA` | `ESP_to_LORA` | LoRa rail enable |
| TP24 | `DBG_RXD` | `RXD` | LTE debug UART |
| TP25 | `VDD_EXT` | `VDD_EXT` | 1.8 V from the LTE module |
| TP26 | `+3V8` | `VBATT_RF` | LTE RF supply |
| TP27 | `+3V8` | `VBATT_BB` | LTE baseband supply |
| TP28 | `+3V8` | `3.8V` | LTE supply |
| TP29 | `RESET_N` | `RST` | LTE reset |
| TP30 | `VCC_LORA` | `VCC_LORA` | LoRa rail |
| TP31 | `PWRKEY` | `PWRKEY` | LTE power key |
| TP32 | `V_BCKP` | `V_BCKP` | GNSS backup domain |

TP14 and TP20 are the two most useful probes for power-state work: together they show whether the
ESP32 has actually released the peripheral rail.

---

# 10. Electrical Characteristics

## 10.1 Supply

| Parameter | Min | Typ | Max | Notes |
|---|---|---|---|---|
| `+12V_BAT` | 9.0 V | 11.1 V | 12.6 V | 3S pack |
| `TPS_PWR` (battery) | 9.0 V | — | 12.4 V | After D2 |
| `TPS_PWR` (USB) | 4.6 V | 4.7 V | — | After D12 |
| `+3.3V_ESP` | 3.24 V | 3.31 V | 3.38 V | ±2 % |
| `+3.3V` | 3.24 V | 3.31 V | 3.38 V | ±2 % |
| `+3V8` | 3.69 V | 3.80 V | 3.91 V | ±3 % |
| `VDD_EXT` | — | 1.8 V | — | From the LTE module |

## 10.2 Current

| State | Typical | Peak |
|---|---|---|
| Deep sleep | 330 µA | — |
| Idle, peripherals on | 2–3 mA | — |
| GNSS tracking | 30 mA | — |
| LoRa receive | 40 mA | — |
| LoRa transmit, +27 dBm | — | 800 mA |
| LTE idle | 90 mA | — |
| LTE transmit | 500 mA | 1.8 A |

At 12.6 V and 500 mA average, the LTE converter and its catch diode dissipate approximately
1.2 W combined. The diode's copper zone is the only heatsink, so the board runs warm during long
transmit sessions.

## 10.3 Operating Environment

The node is installed outdoors at the measurement point, so it is exposed to the site's weather
for the whole season. The design files do not specify a formal temperature, humidity or ingress
rating — those are set by the enclosure and by the installation method, not by the PCB.

Two practical limits follow from the build: the 18650 cells should not be charged below 0 °C, and
the LTE converter dissipates about 1.2 W during sustained transmit, so the enclosure must allow
some airflow around the board.

---

# 11. Mechanical and Layout

## 11.1 Outline and Mounting

| Item | Value |
|---|---|
| Board outline | 145.57 mm × 138.71 mm |
| Mounting holes | H1–H4, 3.2 mm, M3 |
| Hole pattern | 64.00 mm × 128.69 mm |
| Hole centres | (174.82, 58.65), (238.82, 58.65), (174.82, 187.34), (238.82, 187.34) mm |

The mounting holes carry plated pads and vias and can optionally be bonded to chassis or ground.

## 11.2 Stackup

| Layer | Function | Thickness |
|---|---|---|
| F.Cu | Signal and local pours | 0.035 mm |
| Prepreg | FR4, εr 4.5 | 0.2104 mm |
| In1.Cu | Solid ground plane | 0.0152 mm |
| Core | FR4 | 1.065 mm |
| In2.Cu | `+3.3V` and `TPS_PWR` pours | 0.0152 mm |
| Prepreg | FR4 | 0.2104 mm |
| B.Cu | Signal | 0.035 mm |
| **Total** | **1.6 mm nominal** | **1.5862 mm copper + dielectric** |

On this stack a 50 Ω microstrip on F.Cu over the In1 plane is approximately 0.40 mm wide.

## 11.3 Layout Structure

- In1 is a continuous ground plane under every signal layer, and In2 carries the two main power
  pours. This is the correct arrangement for a board that mixes switching converters with radios.
- The three switching converters and their inductors sit together in a compact power block, with a
  dedicated copper zone for the LTE catch diode.
- Antenna nets are short point-to-point traces of about 4–10 mm with small copper zones at the SMA
  launches, so there is no long controlled-impedance line to manage.
- The battery holder, BMS and bulk electrolytic are grouped in the lower half of the board, away
  from the GNSS and LTE antenna launches on the left edge.
- Sixteen copper zones provide local decoupling and current return.

## 11.4 Board Statistics

| Metric | Value |
|---|---|
| Footprints | 229 (226 components + 3 logo/drawing items) |
| Nets | 229 |
| Tracks | 1,829 plus 46 arcs |
| Vias | 399 |
| Copper zones | 16 |
| Silkscreen | `Qfarm - Node Board V2.` / `Designed in Algeria` |

---

# 12. References

| Component | Datasheet |
|---|---|
| ESP32-S3-WROOM-1 | https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf |
| ESP32-S3 Technical Reference Manual | https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf |
| EG915U | https://www.quectel.com/product/lte-cat-1-bis-eg915u-series |
| NEO-M9N | https://www.u-blox.com/en/product/neo-m9n-module |
| E28-2G4M27SX | https://www.ebyte.com/en/product-view-news.html?id=1319 |
| TPS629210 | https://www.ti.com/lit/ds/symlink/tps629210.pdf |
| TPS54540B | https://www.ti.com/lit/ds/symlink/tps54540b.pdf |
| TPS22810 | https://www.ti.com/lit/ds/symlink/tps22810.pdf |
| TXS0102 | https://www.ti.com/lit/ds/symlink/txs0102.pdf |
| MAX3485 | https://www.analog.com/media/en/technical-documentation/data-sheets/MAX3483-MAX3488.pdf |
| MT3608 | https://www.olimex.com/Products/Breadboarding/BB-PWR-3608/resources/MT3608.pdf |

---

*End of document.*
