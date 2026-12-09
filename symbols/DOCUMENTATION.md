# Q-Farming Node ESP — Board Documentation

| | |
|---|---|
| **Board** | Node ESP V1.2 |
| **Company** | Qareeb (Algeria) |
| **Project** | Q-Farming |
| **Document revision** | 2.0 |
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
12. [Firmware Integration Notes](#12-firmware-integration-notes)
13. [Revision History](#13-revision-history)
14. [References](#14-references)

---

# 1. Overview

The Node ESP is a battery-powered agricultural telemetry node. It collects data from a wired
sensor over RS-485, optionally determines its position from GNSS, and reports upstream over LTE.
A 2.4 GHz LoRa radio provides a local link for peer nodes or a short-range concentrator.

The board carries four radios/interfaces:

| Interface | Device | Role |
|---|---|---|
| LTE Cat 1 bis | Quectel EG915U (`EG915NEUAP-N06-SGNSA`) | Primary long-range backhaul |
| GNSS | u-blox NEO-M9N | Position, and time reference over I²C |
| 2.4 GHz LoRa | Ebyte E28-2G4M27SX (Semtech SX1281) | Local radio link |
| RS-485 | MAX3485 | Wired sensor bus |

The ESP32-S3-WROOM-1 is the only processing element. Everything else on the board is either a
radio, a power converter, or a support component.

## 1.1 What Makes This Board Different

Most ESP32 nodes keep every peripheral regulator powered and rely on each peripheral's own sleep
mode. That leaks: GNSS backup domains, LoRa oscillators, RS-485 bias networks and level shifters
each draw milliamps.

The Node ESP instead **removes power from the entire peripheral domain**. The board has two
independent 3.3 V rails:

- `+3.3V_ESP` — always on whenever any input power is present. Supplies the ESP32-S3 and nothing else of consequence.
- `+3.3V` — supplies every peripheral and is **switched off by the ESP32 itself** through a single GPIO.

The result is a deep-sleep current of approximately **330 µA** for the whole board, roughly
one thousandth of an always-powered equivalent. This is the defining property of the design and
every firmware decision should preserve it.

## 1.2 Board at a Glance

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
| Programming | UART0 via FTDI header, or native USB-Serial-JTAG via USB-C |
| Deep-sleep current | ≈ 330 µA |
| Board size | 145.57 mm × 138.71 mm, 4 copper layers |
| Mounting | Four M3 holes, 64.00 mm × 128.69 mm pattern |

---

# 2. Architecture

## 2.1 Functional Block Diagram

```text
                       ┌──────────────────────────────────────────┐
                       │        ESP32-S3-WROOM-1   (U13)          │
                       │  Wi-Fi / BLE · native USB-Serial-JTAG    │
                       └──┬───────┬───────┬───────┬───────┬───────┘
                          │       │       │       │       │
                        UART1    I²C     SPI2    UART0   ADC1
                          │       │       │       │       │
                    ┌─────┴──┐ ┌──┴────┐ ┌┴─────┐ ┌┴─────┐ ┌┴────────┐
                    │EG915U  │ │NEO-M9N│ │E28   │ │J12 / │ │divider  │
                    │  LTE   │ │ GNSS  │ │2.4GHz│ │ USB  │ │battery  │
                    └────────┘ └───────┘ └──────┘ └──────┘ └─────────┘
                          │       │       │
                     +3V8 rail  switched  VCC_LORA
                     (IO14)     3.3 V     (IO40)
```

## 2.2 Control Ownership

The ESP32 owns every power domain and every radio's reset line. There is no supervisory
controller and no hardware watchdog: the board's behaviour is entirely determined by firmware.

| Function | Controlled by |
|---|---|
| Peripheral 3.3 V rail | IO7 (through switch S2) |
| LTE 3.8 V rail | IO14 |
| LTE reset | IO6 |
| GNSS rail | IO18 |
| GNSS reset | IO17 |
| LoRa rail | IO40 |
| LoRa reset | IO41 |
| LoRa RX / TX enable | IO39 / IO42 |
| RS-485 rail | IO21 |
| Sensor boost input | IO47 |
| Wake / arm state | IO1 (input) |

## 2.3 Reading Paths

| Data | Path into the ESP32 |
|---|---|
| Sensor measurements | RS-485 on J4 (IO3 / IO15 / IO16) |
| Battery voltage | Resistor divider → IO2 (ADC1) |
| Position / time | NEO-M9N over I²C, address `0x42` |
| Cellular link state | `STATUS` → IO37; `NET_STATUS` → LED D13 |
| LoRa packets | SX1281 over SPI2, interrupt on IO48 |
| LoRa busy flag | `BUSY` → IO38 (polled or interrupt) |
| User wake request | S1 slide switch → IO1 |

---

# 3. Power System

## 3.1 Power Path

```text
   3S pack (U14) ──► BMS (U8) ──► SW2 ──► +12V_BAT ──► D2 ──┐
                                                             ├──► TPS_PWR
   USB-C VBUS (J1) ─────────────────────────► D12 ───────────┤
   FTDI 5 V (J12)  ─────────────────────────► D5 ────────────┘
                                                             │
                            ┌────────────────────────────────┤
                            │                                │
                          U12 (always on)                U10 (gated by IO7)
                            │                                │
                        +3.3V_ESP                          +3.3V
                            │                                │
                    ESP32-S3, reset RC        ┌────────┬────┴───┬────────┐
                                              │        │        │        │
                                            U6       U15      U16      U11
                                              │        │        │        │
                                        VCC_MAX_SW VCC_LORA VCC_GPS_SW VCC_MT3608
                                              │        │        │        │
                                          MAX3485    E28     NEO-M9N   MT3608
                                                                        │
                                                                  VCC_SENSOR1
```

`TPS_PWR` is also the input to **U20**, which generates the LTE rail `+3V8` (switched by IO14).

## 3.2 Input Sources and Priority

Three sources are diode-OR'd into `TPS_PWR`:

| Source | Diode | Behaviour |
|---|---|---|
| `+12V_BAT` | D2 (SS34) | Dominant — supplies the board whenever SW2 is on and the pack is charged |
| USB-C `VBUS` (J1) | D12 | Takes over when the battery is switched off, flat or absent |
| FTDI 5 V (J12 pin 4) | D5 | Bench and flashing power |

The battery always wins while it is present, so nothing reverse-charges the cells. There is no
on-board charger: the pack must be charged with an external 3S charger.

**Source suitability**

| Use case | Recommended source |
|---|---|
| Normal operation | 3S battery |
| LTE transmit testing | Battery or current-limited bench supply (≥ 3 A) |
| Flashing and debug | USB-C or FTDI 5 V |
| GNSS and LoRa only | USB-C is sufficient |

USB-C delivers roughly 4.6–4.7 V at `TPS_PWR` after D12. That is adequate for the 3.3 V rails and
for GNSS and LoRa, but it leaves little margin for the 2 A LTE transmit pulse. Bench-test LTE on
battery or a bench supply.

## 3.3 Regulators

| Rail | Device | Topology | Output | Enabled by |
|---|---|---|---|---|
| `+3.3V_ESP` | U12 TPS629210 | Synchronous buck, 1 A | 3.31 V | Tied to `TPS_PWR` — always on |
| `+3.3V` | U10 TPS629210 | Synchronous buck, 1 A | 3.31 V | `/EN_TPS` (IO7 via S2) |
| `+3V8` | U20 TPS54540B | Asynchronous buck, 5 A | 3.80 V | IO14 (`EN_LTE`) |
| `VCC_SENSOR1` | U7 MT3608 | Boost module | Set by trim pot | IO47 (through U11) |

Both 3.3 V converters run in automatic PFM/PWM mode, so efficiency stays high at light load.
The LTE converter switches at a fixed frequency set by R59 and is compensated for a 5 A ceramic
output bank.

**U7 output voltage.** `VCC_SENSOR1` is produced by a boost module whose setpoint is set by an
on-module trim pot. Because a boost converter cannot regulate below its input, the setpoint must
sit above the highest battery voltage (12.6 V). The value is marked on the module and should be
recorded on the assembly drawing; confirm it against the connected sensor's input range before
first use.

## 3.4 Switched Peripheral Rails

Four TPS22810 load switches gate the peripheral supplies. Each has a 10 kΩ pulldown on EN, a
1 kΩ output quick-discharge resistor, and a 10 nF soft-start capacitor, so every rail is off at
reset and collapses quickly when released.

| Switch | Input | Output | Enable | Load |
|---|---|---|---|---|
| U6 | `+3.3V` | `VCC_MAX_SW` | IO21 | MAX3485 and RS-485 bias network |
| U11 | `+12V_BAT` | `VCC_MT3608` | IO47 | MT3608 boost input |
| U15 | `+3.3V` | `VCC_LORA` | IO40 | E28 2.4 GHz module |
| U16 | `+3.3V` | `VCC_GPS_SW` | IO18 | NEO-M9N and its I²C pull-ups |

U6, U15 and U16 are fed from `+3.3V`, so they are doubly gated: their own enable must be high
*and* the peripheral rail must be on. U11 is fed directly from `+12V_BAT` and is gated only by
IO47.

## 3.5 Rail Summary

| Rail | Nominal | Source | State in deep sleep |
|---|---|---|---|
| `+12V_BAT_main` | 9.0–12.6 V | BMS output | Present |
| `+12V_BAT` | 9.0–12.6 V | SW2 | Present |
| `TPS_PWR` | 9.0–12.4 V | Diode-OR | Present |
| `+3.3V_ESP` | 3.31 V | U12 | **Present** |
| `+3.3V` | 3.31 V | U10 | Off |
| `+3V8` | 3.80 V | U20 | Off |
| `VCC_LORA` | 3.3 V | U15 | Off |
| `VCC_GPS_SW` | 3.3 V | U16 | Off |
| `VCC_MAX_SW` | 3.3 V | U6 | Off |
| `VCC_MT3608` | 9.0–12.6 V | U11 | Off |
| `VCC_SENSOR1` | Setpoint | U7 | Off |
| `VDD_EXT` | 1.8 V | EG915U pin 29 | Off |
| `VCC_RF` | ≈ 3.3 V | NEO-M9N pin 9 | Off |
| `V_BCKP` | 3.3 V or cell | D6 diode-OR | Cell |
| `USIM1_VDD` | 1.8 / 3.0 V | EG915U pin 43 | Off |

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

Because the source impedance is 7.5 kΩ, the ADC sample window in firmware must be long enough for
the sample-and-hold capacitor to settle — one to a few microseconds, not the minimum setting.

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

The pack is held in a 3-cell 18650 holder with intermediate taps at 4.2 V, 8.4 V and 12.6 V.
A 6-pin 3S BMS module provides over-charge, over-discharge, over-current and short-circuit
protection. SW2 is the master disconnect between the BMS and the board.

**S3 and S4 are service switches, not operating controls.** Closing S3 bypasses the BMS positive
FET path and closing S4 bypasses the negative path, connecting the cells directly to the board.
They exist to recover a board whose BMS has latched off. Both must stay open in the field, and
the silkscreen and assembly notes mark them accordingly.

---

# 4. Power Control and Sleep

This is the board's defining feature. The behaviour below is what firmware must implement.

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
§4.5. **Boards are shipped and deployed with S2 in the ESP position.**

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

## 4.3 Entering Sleep

Firmware removes power in a fixed order. The rule behind the order is simple: **never leave an
ESP output driving a peripheral whose rail is about to disappear**, and **never leave an ESP
input pulled up against a rail that is already dead**.

Sequence:

1. **GNSS.** Put the NEO-M9N into backup mode, then drop IO18. Any internal pull-up on IO8/IO9
   must be disabled first, because the external I²C pull-ups terminate on the switched GNSS rail
   and would otherwise leak into it.
2. **LoRa.** Put the SX1281 to sleep, then drop IO40.
3. **LTE.** Send the module's power-down command, allow it to complete, then drop IO14.
4. **RS-485.** Drive DE/RE low so the driver is in receive, reconfigure the driver input as a
   floating input, then drop IO21.
5. **Park remaining outputs.** Drive IO47, IO6, IO17, IO41, IO39 and IO42 low.
6. **Release the LTE UART TX pad.** A UART TX pin idles high; the pad must be reconfigured as an
   input after the driver is deleted, otherwise it back-feeds the level shifter once the
   peripheral rail falls.
7. **Drop IO7.** The peripheral rail and the level shifter's 3.3 V side collapse.
8. **Latch the pin levels** with the deep-sleep hold so the pads keep their state through sleep.
9. **Arm the wake source** and start deep sleep.

Two design details support this. Every load-switch enable and the LTE converter enable are pulled
low by resistors, so if firmware crashes before running the sequence, all peripheral rails still
fall when the pads go high-impedance. And the LTE level shifter's output enable is derived from
the module's own 1.8 V `VDD_EXT`, so it disables itself whenever the LTE module is unpowered,
with no firmware involvement.

## 4.4 Waking

On wake the ESP32 restarts with only `+3.3V_ESP` present. IO7 is high-impedance, so the peripheral
rail is still off. Firmware performs a mirror-image sequence:

1. Read the wake cause and, if it woke on the switch, read IO1 to learn the requested state.
2. Drive IO7 low, then high, to enable the peripheral rail.
3. Wait for the rail to settle — the 3.3 V converter soft-start plus the 220 µF bulk capacitor on
   `+3.3V` need about 10 ms. Allow 50 ms if a module misbehaves at first contact.
4. Enable individual peripherals in the order they are needed, not all at once.
5. When an active GNSS antenna is fitted to J6, enable the peripheral rail before the LTE rail.

## 4.5 Sleep Current

| Contributor | Current |
|---|---|
| Battery divider R21/R26 | 315 µA |
| U12 quiescent current | ≈ 4 µA |
| U12 feedback divider | 4.4 µA |
| ESP32-S3 deep sleep | ≈ 7 µA |
| **Total** | **≈ 330 µA** |

Every switched rail is genuinely at 0 V in this state, including the boost converter input and
the RS-485 bias network. The battery divider dominates the budget; a 3S1P 3000 mAh pack gives
roughly 380 days of theoretical sleep at 330 µA, before the BMS module's own quiescent draw is
taken into account.

## 4.6 Wake Sources

| Source | Pin | Notes |
|---|---|---|
| Arm/wake switch S1 | IO1 (RTC GPIO) | Level-triggered; the level is readable after wake |
| RTC timer | internal | Wake interval is approximate; see §4.7 |
| Reset button EN1 | — | Manual reset, always available |
| USB insertion | — | Not a wake source |

## 4.7 Timekeeping

The board has no 32.768 kHz crystal. The ESP32-S3's RTC runs from the internal RC32K oscillator,
which drifts by several percent over temperature, so a timer wake interval is approximate rather
than a time reference.

The GNSS module's time-pulse output is not connected to the MCU, so time cannot be disciplined
from the satellites on this board. Absolute time must come from the LTE network or from the GNSS
module's own date/time output over I²C.

---

# 5. Connectors and External Interfaces

| Ref | Type | Pins | Function |
|---|---|---|---|
| J1 | USB-C receptacle, 16 pin | 16 | 5 V board power, native USB-Serial-JTAG |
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

The port is USB 2.0 only: no Power Delivery, no SuperSpeed, no DTR/RTS. It provides board power
and the ESP32-S3's native USB-Serial-JTAG interface, which can reset the chip into download mode
without pressing any button.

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
| 16 | IO46 | — | Unused | Boot strapping pin; no-connect |
| 17 | IO9 | `SCL_GPS` | I²C clock | 10 kΩ pull-up to `VCC_GPS_SW` |
| 18 | IO10 | `NSS_LORA` | LoRa SPI chip select | |
| 19 | IO11 | `MOSI_LORA` | LoRa SPI data out | SPI2 default MOSI |
| 20 | IO12 | `SCK_LORA` | LoRa SPI clock | |
| 21 | IO13 | `MISO_LORA` | LoRa SPI data in | SPI2 default MISO |
| 22 | IO14 | `EN_LTE` | LTE 3.8 V enable | 100 kΩ pulldown |
| 23 | IO21 | `ESP_to_MAX` | RS-485 rail enable | U6 EN |
| 24 | IO47 | `ESP_to_SENSOR1` | Sensor boost enable | Controls U11; not a strapping pin |
| 25 | IO48 | `DIO1` | LoRa interrupt | |
| 26 | IO45 | — | Unused | `VDD_SPI` strapping pin |
| 27 | IO0 | `IO0` | Boot mode | 10 kΩ pull-up, 10 nF, Q2, BOOT1 |
| 28 | IO35 | — | Unused | Not available on octal-PSRAM variants |
| 29 | IO36 | — | Unused | Not available on octal-PSRAM variants |
| 30 | IO37 | `STATUS` | LTE status input | 1.8 V logic; see §8.1 |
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

## 6.1 Pin Budget

| Category | Count |
|---|---|
| GPIO in use | 32 |
| Free GPIO | 4 — IO35, IO36, IO45, IO46 (all digital only) |
| RTC GPIO used | 22 of 22 — none spare |
| ADC-capable GPIO | All 20 in use |
| Free ADC-capable GPIO | 0 |

There is no spare analog pin. Any additional analog sensor needs an external ADC on the I²C bus
or must displace a digital signal.

IO35 and IO36 are usable only on quad-PSRAM module variants; they are internally used on
octal-PSRAM parts.

## 6.2 Boot Strapping Pins

| Pin | Strap | Effect | On this board |
|---|---|---|---|
| IO0 | Boot mode | Low at reset = download mode | 10 kΩ pull-up, BOOT1 button |
| IO3 | JTAG source | Selects JTAG signal source | Driven by the RS-485 driver input |
| IO45 | `VDD_SPI` select | Flash voltage selection | Unconnected; internal pull applies |
| IO46 | Boot mode | ROM messaging / boot selection | Unconnected; no-connect |

IO46 and IO45 must not be driven high during reset. Neither carries a signal in this design, so
the constraint is satisfied by leaving them unconnected.

IO47, which carries the sensor-boost enable, is **not** a strapping pin — the enable can be driven
freely at any time, and a 10 kΩ pulldown holds the boost off through reset.

## 6.3 Board Variant Note

On the single hand-reworked prototype, the sensor-boost enable wire runs to **IO46** instead of
IO47. Every other signal is identical. Firmware for that one board must drive IO46; boards built
from the V1.2 files drive IO47.

---

# 7. Buses, Addresses and Signals

## 7.1 Bus Map

| Bus | Pins | Device | Address / rate | Notes |
|---|---|---|---|---|
| I²C | IO8 SDA, IO9 SCL | NEO-M9N | **`0x42`** | 100–400 kHz |
| SPI2 | IO10 CS, IO11 MOSI, IO12 SCK, IO13 MISO | SX1281 | Up to 18 MHz | 10 MHz recommended initially |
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

The SX1281 uses SPI2. The board wiring matches the ESP32-S3's default SPI2 IO_MUX assignment, so
the bus is configured with the ordinary pin numbers and no GPIO-matrix remapping is needed.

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

UART1 crosses a TXS0102 level shifter: the ESP32-side reference is `+3.3V`, the module-side
reference is the module's 1.8 V `VDD_EXT`. The shifter's output enable is derived from
`VDD_EXT`, so the translator disables itself when the LTE module is unpowered.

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
| Status output | `STATUS` → IO37, 1.8 V logic |
| Network LED | `NET_STATUS` → Q4 → D13 |
| SIM | Nano-SIM in U17 |
| UART | 115200 8N1, TX/RX only |

The module's `PWRKEY` is tied low through a 220 Ω resistor, so the module powers up
automatically whenever `+3V8` appears. It cannot be shut down through `PWRKEY`; use the module's
own power-down command and then drop IO14.

The `STATUS` output is referenced to the module's 1.8 V `VDD_EXT` domain, while IO37 is a 3.3 V
input whose high threshold is approximately 2.48 V. A 1.8 V high level therefore sits in the
indeterminate band. Treat IO37 as an advisory input only and take the authoritative link state
from the AT interface; the `NET_STATUS` LED gives a second visual indication.

`RESET_N` relies on the module's internal pull-up, with the driver transistor's collector left
open.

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
| Chipset | Semtech SX1281 |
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

## 10.3 Environment

The design files do not specify an operating temperature range. The practical limit is set by the
18650 cells and the enclosure rather than by the electronics, and the battery should not be
charged below 0 °C.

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

# 12. Firmware Integration Notes

Rules that follow directly from the hardware. Each one exists for a reason that is visible in the
schematic, and breaking it has a specific consequence.

## 12.1 Power

1. **IO7 gates the entire peripheral domain.** It is high-impedance at reset and the rail is off.
   Configure it as an output and drive it high before touching any peripheral.
2. **Wait ~10 ms after enabling the rail.** The 3.3 V converter soft-start plus the 220 µF bulk
   capacitor need that long; allow 50 ms if a module fails to respond at first contact.
3. **Do not assume S2 is in the ESP position.** In TEST the peripheral rail is hard-wired on and
   sleep current cannot be achieved. Read TP14 during bring-up to confirm.
4. **Shut down in reverse order of start-up.** Release each peripheral's enable before its rail
   falls, and park every ESP output that drives a peripheral.
5. **Disable IO8/IO9 internal pull-ups before dropping the GNSS rail.** The external pull-ups
   terminate on that rail.
6. **Reconfigure IO4 as an input after deleting the UART driver.** A UART TX pad idles high and
   would back-feed the level shifter.
7. **Use the module's own power-down command before dropping the LTE rail.** `PWRKEY` is tied low
   and cannot be used to power the module down.

## 12.2 Clocks and Timing

8. **Timer wakes are approximate.** There is no 32.768 kHz crystal; the RTC runs from the internal
   RC oscillator, which drifts by several percent over temperature.
9. **Time of day comes from the network or the GNSS module's I²C time output.** There is no PPS
   connection to the MCU.

## 12.3 Analog

10. **Battery sense is ADC1 channel 1 on IO2**, 12 dB attenuation, scale factor 4.0.
11. **Use a sample window of at least a few microseconds.** The divider's source impedance is
    7.5 kΩ, which is high for the ADC's sample-and-hold.
12. **Readings near full scale mean "full".** A charged pack puts the tap at the top of the 12 dB
    range.

## 12.4 Buses

13. **The I²C bus has one device, at `0x42`.** It is only reachable while the GNSS rail is on.
14. **Configure SPI2 with the default pins.** IO11 is MOSI, IO12 is SCK, IO13 is MISO, IO10 is CS;
    no GPIO-matrix remapping is required. Start at 10 MHz and raise the clock only after the
    SX1281 responds correctly.
15. **LTE UART is TX/RX only.** Run it without hardware flow control.
16. **RS-485 direction is IO15: high transmits, low receives.** Drive it low before dropping the
    transceiver's rail.
17. **Status inputs are advisory.** `STATUS` on IO37 swings 1.8 V, below the 3.3 V input
    threshold; use the AT interface or the `NET_STATUS` LED as the authoritative link indicator.

## 12.5 Radio

18. **Enable `RXEN` and `TXEN` explicitly.** The SX1281 has separate receive and transmit enable
    inputs on IO39 and IO42 in addition to the SPI control interface.
19. **Set the transmitter power for the deployment region.** The PA can deliver +27 dBm; the
    2.4 GHz regulatory limit is +20 dBm EIRP.
20. **Poll or interrupt on `BUSY` before each SPI transaction.** The module asserts it while
    internal operations are in progress.

## 12.6 Pin Discipline

21. **Never drive IO45 or IO46 at reset.** Both are strapping pins; leave them unconnected or low.
22. **IO47 is unrestricted.** It is the sensor-boost enable and is not a strapping pin.
23. **IO1 is an input with no pulls.** Enable neither the internal pull-up nor the pull-down;
    either would draw current through the switch's series resistor.

---

# 13. Revision History

## 13.1 Board Revisions

| Rev | Description |
|---|---|
| V1.0 | First board. |
| V1.1 | Earlier build, not covered by this document. |
| **V1.2** | **Current design.** 4-layer board with ESP32-S3, EG915U LTE, NEO-M9N GNSS, E28 2.4 GHz LoRa and MAX3485 RS-485, with an ESP-gated 3.3 V peripheral rail. |

## 13.2 V1.2 Signal Assignments (9 December 2026)

The V1.2 schematic and layout carry these assignments:

| Signal | Net | Destination |
|---|---|---|
| `Battery_Level` | Battery divider tap | IO2 (ADC1 channel 1) |
| `ESP_to_SENSOR1` | Boost enable | IO47 |
| LoRa SPI data pair | `MISO_LORA` / `MOSI_LORA` | U1 pin 3 → IO13, U1 pin 4 → IO11 |

The layout was routed to match, so every pad on these nets has copper terminating on it
(1,829 tracks, 46 arcs, 399 vias). IO46 is left unconnected.

## 13.3 Document Revisions

| Rev | Date | Change |
|---|---|---|
| 1.0 | Dec 2026 | Initial analysis of the board and its signals. |
| 1.1 | Dec 2026 | Prototype build recorded. |
| 1.2 | Dec 2026 | Prototype wiring reflected in the artwork. |
| **2.0** | Dec 2026 | Restructured as board documentation — a descriptive reference for firmware and hardware engineers, with the integration notes replacing code samples. |

---

# 14. References

| Component | Datasheet |
|---|---|
| ESP32-S3-WROOM-1 | https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf |
| ESP32-S3 Technical Reference Manual | https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf |
| EG915U | https://www.quectel.com/product/lte-cat-1-bis-eg915u-series |
| NEO-M9N | https://www.u-blox.com/en/product/neo-m9n-module |
| E28-2G4M27SX | https://www.ebyte.com/en/product-view-news.html?id=1319 |
| SX1281 | https://www.semtech.com/products/wireless-rf/lora-connect/sx1281 |
| TPS629210 | https://www.ti.com/lit/ds/symlink/tps629210.pdf |
| TPS54540B | https://www.ti.com/lit/ds/symlink/tps54540b.pdf |
| TPS22810 | https://www.ti.com/lit/ds/symlink/tps22810.pdf |
| TXS0102 | https://www.ti.com/lit/ds/symlink/txs0102.pdf |
| MAX3485 | https://www.analog.com/media/en/technical-documentation/data-sheets/MAX3483-MAX3488.pdf |
| ESP-IDF SPI Master API | https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/spi_master.html |
| ESP-IDF GPIO and RTC GPIO | https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/gpio.html |
| ESP-IDF ADC oneshot API | https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/adc/adc_oneshot.html |

---

*End of document.*
