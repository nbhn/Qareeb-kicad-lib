# Q-Farming Pivot Control System — Board Documentation

| | |
|---|---|
| **Board** | Pivot Control Board V1 |
| **Company** | Qareeb (Algeria) |
| **Project** | Q-Farming |
| **Document revision** | 1.0 — initial release, 10 December 2026 |
| **Design files** | `Pivot control system.kicad_sch`, `Pivot control system.kicad_pcb` (KiCad 10.0) |
| **Audience** | Firmware engineers, hardware designers, integration and test |

---

## Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Power System](#3-power-system)
4. [Power Control and Operating States](#4-power-control-and-operating-states)
5. [Connectors and External Interfaces](#5-connectors-and-external-interfaces)
6. [GPIO Map](#6-gpio-map)
7. [Buses, Addresses and Signals](#7-buses-addresses-and-signals)
8. [Radio and Network Interfaces](#8-radio-and-network-interfaces)
9. [Indicators, Test Points and Switches](#9-indicators-test-points-and-switches)
10. [Electrical Characteristics](#10-electrical-characteristics)
11. [Mechanical and Layout](#11-mechanical-and-layout)
12. [External Pivot-System Integration](#12-external-pivot-system-integration)
13. [References](#13-references)

---

# 1. Overview

The Pivot Control System is the site controller for a centre-pivot irrigation machine. It is a single
board, the Pivot Control Board V1, mounted in a sealed IP65 enclosure near the pivot centre and wired
into an IRRAGRIS standard control cabinet. The enclosure, called the Brain Box, holds the controller,
both radios, the relay bank and the current-measurement circuits.

The board switches the cabinet's 220 VAC control circuit. One master relay contact feeds seven branch
relay contacts, and each branch contact drives one control output in the cabinet, where the
contactors, overloads and motor protection are located. The board carries control current only.

All cabinet connections are made through the mains terminals: J13 for the 220 VAC line input, and
J14 to J20 for the seven branch outputs and their neutral return. The cabinet's HOA selector remains
the hardware master; the board sees its selection as the presence or absence of AC at J13.

## 1.1 The Brain Box Role

The Brain Box sits between the Q-Farming platform and the pivot's electrical cabinet. It receives a
control intent over the radio link, decides which outputs to energise, and closes the corresponding
relay contacts. It measures the current in every branch so the platform can follow what the pivot is
doing, and it reports the state of its own supply.

The relay bank is one master relay followed by seven branch relays. K1 G5LE-1 is the master: its
contact is in series with the common feed of K2 to K8 G5LE-1, so the branches are energised only
when K1 is closed. Current sensor U5 ACS724xLCTR-30AB sits in the master feed and a second sensor
sits in every branch, giving both the total current and each branch current.

The board is powered from the same 220 VAC control circuit that it switches, with a 3S Li-ion pack
as standby. When AC is lost, the controller continues on the pack, keeps the radios active and
reports the outage.

## 1.2 Two Radio Links

The board carries two independent radio paths. An EG915NEUAP LTE Cat 1 modem provides the wide-area
link to the Q-Farming platform, with a nano-SIM in U12 and the main RF port on J5. An
E28-2G4M27SX 2.4 GHz LoRa module provides a local radio path. The two share no pins and can operate
at the same time; firmware and deployment choose which one carries a given message.

The LTE modem has a dedicated 3.8 V rail from U19 TPS54540B, and its UART reaches the controller
through U20 TXS0102, a 1.8 V to 3.3 V translator. The modem's GNSS receiver is brought out on J6, so
the installation can be positioned with the same module.

The ESP32-S3-WROOM-1 also provides Wi-Fi and Bluetooth through its own PCB antenna.

## 1.3 Board at a Glance

| Parameter | Value |
|---|---|
| Controller | Espressif ESP32-S3-WROOM-1, U1, with PCB antenna |
| Local radio | Ebyte E28-2G4M27SX, U24, 2.4–2.5 GHz LoRa, 27 dBm |
| Cellular | Quectel EG915NEUAP, U21, LTE Cat 1, nano-SIM in U12 |
| Relay bank | K1 master plus K2–K8 branch, Omron G5LE-1, 5 V coils |
| Relay contacts | 10 A 250 VAC general use, normally open contact used |
| Current sensing | Eight ACS724xLCTR-30AB, ±30 A, 66 mV/A, 2.1 kVRMS isolation |
| ADC | Two ADS1115, 16-bit, I²C `0x48` and `0x49`, eight channels total |
| Relay control | PCA9555, I²C `0x20`, port 0 outputs |
| AC input | 85–264 VAC on J13, IRM-60-15 module, 15 V / 60 W |
| Backup supply | 3S2P 18650 Li-ion, 11.1 V nominal / 12.6 V full, BMS U18 |
| Source selection | U13 TPS2121, AC priority over pack |
| Logic rails | `+5V`, `+3.3V`, `+3V8`; `+15V` intermediate |
| Programming | Native USB on J11, or UART0 and auto-reset on J12 |
| Board size | 179.535 mm × 204.826 mm, 4 copper layers, 1.6 mm |
| Mounting | Four M3 holes on plated GND pads |
| Enclosure | Sealed IP65 box near the pivot centre |

---

# 2. Architecture

The board divides into four groups around the controller:

- **Control:** U1, U3 and the eight relay drivers.
- **Measurement:** the eight ACS724 sensors and the two ADS1115 converters.
- **Communication:** the LTE modem, the LoRa module and the two console ports.
- **Power:** the AC module, the pack, the source selector and three switching converters.

Control and measurement use separate I²C buses. U3 PCA9555 and the controller share the 3.3 V bus.
The eight current sensors feed U4 and U9 ADS1115 on a 5 V bus, bridged to the controller by U25
PCA9306. This keeps the ADC bus at the same reference as the sensors.

## 2.1 Functional Block Diagram

```text
┌──────────────────────────────────────────────────────────────────────────┐
│  ESP32-S3-WROOM-1  (U1)                                                  │
│  Application controller  ·  Wi-Fi / BLE  ·  native USB                   │
└────┬────────────┬────────────┬────────────┬────────────┬────────────┬────┘
┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
│   U3    │  │  U4 U9  │  │   U21   │  │   U24   │  │   U25   │  │ J11 J12 │
│ PCA9555 │  │ ADS1115 │  │ EG915N  │  │  E28    │  │ PCA9306 │  │ USB FTDI│
│ relays  │  │ current │  │  LTE    │  │ 2.4 GHz │  │ I²C lvl │  │ console │
└─────────┘  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └─────────┘

Mains chain:  J13 ·2 ─► F1 ─► L ─► K1 ─► U5 ─► K2…K8 ─► branch ACS724 ─► J14…J20
```

The six blocks below the controller are the interfaces it owns: the relay expander, the two ADCs,
the LTE modem, the LoRa module, the I²C level translator and the two console connectors. The mains
chain is a separate hard-wired path.

**Relay control.** U1 drives U3 over the main I²C bus, U3 drives eight transistor stages, and each
transistor pulls its relay coil low.

**Current measurement.** Each ACS724 outputs an analogue voltage proportional to the current in its
path. U4 or U9 converts it to a 16-bit result, which U1 reads over the ADC bus through U25. The ADC
bus is powered from `+5V`.

## 2.2 Control Ownership

| Function | Controlled by | Component affected |
|---|---|---|
| Master relay K1 | U3 port 0 bit 0 | Q1 BC817 → K1 coil |
| Branch relays K2–K8 | U3 port 0 bits 1–7 | Q2, Q5–Q10 BC817 → K2–K8 coils |
| Relay power-up state | Hardware pull-downs and U3 reset default | All eight relay coils |
| AC presence | U2 MID400, output only | `Voltage_Presence` → GPIO16 |
| Branch current | Always active | U5 and the seven branch ACS724 → U4 / U9 → I²C |
| Pack voltage | Always active | R59 / R60 divider → GPIO2 |
| Source in use | U13 `ST`, output only | `VIN_STATE` → GPIO47 |
| Modem rail | GPIO7 (`EN_LTE`) | U19 TPS54540B enable |
| Modem reset | GPIO6 (`LTE_RESET`) | Q3 BC847 → U21 `RESET_N` |
| Modem power-on | Tied low through R12 220 Ω | U21 `~PWRKEY`, automatic |
| Modem UART | GPIO4 / GPIO5 | U20 TXS0102 → U21 main UART |
| Modem network LED | U21 `NET_STATUS`, output only | Q4 BC847 → D14 |
| LoRa radio | GPIO10–GPIO13, GPIO38–GPIO42 | U24 E28-2G4M27SX |
| Controller reset | EN1, or DTR on J12 | `EN_PIN_ESP32`, Q11 |
| Download mode | BOOT1, or RTS on J12 | `IO0`, Q12 |

Firmware controls the eight relays, the modem rail and the modem reset line. K1 removes power from
all seven branch relays at once.

U3 is reset by its own `+3.3V` supply and holds its last output value through a controller reset
(EN1, the J12 auto-reset circuit or a firmware restart). The relays are released when `+5V` or
`+3.3V` is removed, or when firmware writes a new value.

## 2.3 Reading Paths

| Data | Path into the controller |
|---|---|
| Total branch current | U5 ACS724 → U4 AIN0 → I²C `0x48` → U25 → U1 |
| Branch 1 current | U10 ACS724 → U4 AIN1 → I²C `0x48` → U25 → U1 |
| Branch 2 current | U11 ACS724 → U4 AIN2 → I²C `0x48` → U25 → U1 |
| Branch 3 current | U14 ACS724 → U4 AIN3 → I²C `0x48` → U25 → U1 |
| Branch 4 current | U15 ACS724 → U9 AIN0 → I²C `0x49` → U25 → U1 |
| Branch 5 current | U16 ACS724 → U9 AIN1 → I²C `0x49` → U25 → U1 |
| Branch 6 current | U22 ACS724 → U9 AIN2 → I²C `0x49` → U25 → U1 |
| Branch 7 current | U23 ACS724 → U9 AIN3 → I²C `0x49` → U25 → U1 |
| AC present | U2 MID400 → `Voltage_Presence` → GPIO16 |
| Source in use | U13 `ST` → `VIN_STATE` → GPIO47 |
| Pack voltage | R59 / R60 divider → GPIO2, ADC1 channel 1 |
| Modem registration | AT interface; D14 shows it on the board |
| Console | Native USB on J11, or UART0 on J12 |

- `Voltage_Presence` is active low: U2 pulls the net down while AC is present at J13.
- `VIN_STATE` is a logic level indicating which input U13 has selected: low for the pack, high for AC.
- `Battery_Level` is the pack voltage divided by four (R59 30 kΩ / R60 10 kΩ) on ADC1 channel 1:
  3.15 V at a 12.6 V pack.

---

# 3. Power System

Two sources feed the board: the 220 VAC control line on J13, converted by U8 IRM-60-15, and the 3S
pack in U17. U13 TPS2121 selects between them in hardware, with AC as the priority input. The
selected node, `VSYS`, feeds U27 and U19 directly and reaches U26 through a three-diode OR.

## 3.1 Power Tree

```text
+15 V ────────────────────────────► IN1 ┐
                                        ├─ U13 TPS2121 ─► VSYS ─┬─► U27 TPS629210 ──► +5V
+12.6 V ─► U17 ─► U18 ─► SW2 ─► IN2     ┘                       └─► U19 TPS54540B ──► +3V8

VSYS ─────► D22   ┐
                  │
J11 VBUS ─► D21   ├──► VIN_3V3_BUCK ──► U26 TPS629210 ──► +3.3V
                  │
J12 ·4  ──► D20   ┘
```

- **AC branch (primary).** J13 pin 2 carries the line through F1 to node `L`, which feeds U8 and the
  MID400 presence sensor U2. U8 produces `+15V`, U13 input 1. RV1 sits across `L` and `NN`
  downstream of the fuse.
- **Pack branch (standby).** U17 holds six 18650 cells in 3S2P, U18 is a 3S BMS, and SW2 connects
  the pack to U13 input 2 as `Battery_IN`.
- **Logic rails.** U27 makes `+5V` and U19 makes `+3V8` from `VSYS`. U26 makes `+3.3V` from
  `VIN_3V3_BUCK`, a diode OR of `VSYS`, USB VBUS and the FTDI 5 V pin, so the controller can also
  run from a bench USB or FTDI supply.

## 3.2 AC Input, Fuse and Surge Protection

J13 is a two-pin KF45C-9.5 screw terminal at the left edge. Pin 2 is the line and feeds F1; pin 1 is
the neutral, on `NN`. The silkscreen marks the positions `L` and `N`. The AC side is isolated from
the DC ground by U8, U2, the ACS724 sensors and the relay contacts.

F1 is a 5×20 mm fuse holder (`Fuseholder_Cylinder-5x20mm_Stelvio-Kontek_PTF78_Horizontal_Open`).
U8 draws about 0.3 A at 230 VAC at its full 60 W output, which a 1 A-class time-lag fuse suits.

RV1 is a 14D471K metal-oxide varistor (14 mm disc, 470 V class) across `L` and `NN`, downstream of
F1. It clamps line transients ahead of U8 and the relay contacts.

## 3.3 Source Selection — U13 TPS2121

U13 is a priority power mux. Input 1 is `+15V` from the AC module, input 2 is `Battery_IN` from the
pack, and the output is `VSYS`. Priority, overvoltage and current-limit thresholds are set by
resistors around the device.

| Pin | Net | Setting |
|---|---|---|
| 1 / 1_1 | `VSYS` | Output |
| 2 / 2_1 | `Battery_IN` | Input 2, pack |
| 3 | `/1.615V` | CP2, R70 68 kΩ / R71 10 kΩ, ratio 7.8:1 |
| 4 | `/OV2` | OV2, R74 120 kΩ / R75 10 kΩ, ratio 13:1 |
| 5 | `/OV1` | OV1, R72 150 kΩ / R73 10 kΩ, ratio 16:1 |
| 6 | `/2.06V` | PR1, R68 75 kΩ / R69 12 kΩ, ratio 7.25:1 |
| 7 / 7_1 | `+15V` | Input 1, AC |
| 8 / 8_1 | `VSYS` | Output |
| 9 | `VIN_STATE` | Status, R81 10 kΩ pull-up to `+3.3V` |
| 10 | — | ILIM, R67 18.7 kΩ |
| 11 | — | Soft start, C63 1 µF |
| 12 | `GND` | Ground |

Switchover is automatic and break-before-make. When `+15V` falls, U13 moves to the pack; when
`+15V` returns, it moves back. C63 sets the soft-start ramp and R67 the input current limit.
`VIN_STATE` is low while the pack is selected.

## 3.4 Regulators

| Ref | Device | Input | Output | Rated current | Notes |
|---|---|---|---|---|---|
| U8 | IRM-60-15 | 85–264 VAC | `+15V` | 4 A / 60 W | Encapsulated AC module, 89 % typical |
| U27 | TPS629210 | `VSYS` | `+5V` | 1 A | 4.995 V set by R76 619 kΩ / R80 84.5 kΩ |
| U26 | TPS629210 | `VIN_3V3_BUCK` | `+3.3V` | 1 A | 3.311 V set by R61 619 kΩ / R62 137 kΩ |
| U19 | TPS54540B | `VSYS` | `+3V8` | 5 A | 3.80 V set by R78 75 kΩ / R79 20 kΩ |

U8 is a complete AC/DC module with four pads: line, neutral, `+15V` and ground. It provides the
isolation between the 220 VAC side and every DC rail.

U27 and U26 use the same converter with 3.3 µH inductors, L6 and L5. Their MODE pins are tied to
ground through R54 and R16 (0 Ω), selecting automatic PFM/PWM operation. Their power-good pins are
tied to ground through R55 and R17 (0 Ω).

U19 supplies the modem and is enabled by `EN_LTE` from GPIO7, with R18 100 kΩ holding it low while
the controller is in reset. It runs at about 400 kHz (R63 243 kΩ on `RT/CLK`), with D13 SS54 as
catch diode, C89 0.1 µF bootstrap, R77 13 kΩ / C90 15 nF compensation and L7 5.5 µH.

## 3.5 Rail Summary

| Rail | Source | Nominal | Rated current | Principal loads |
|---|---|---|---|---|
| `+15V` | U8 IRM-60-15 | 15 V | 4 A / 60 W | U13 input 1 |
| `VSYS` | U13 TPS2121 | 15 V or pack | — | U27, U19, D22 |
| `+5V` | U27 TPS629210 | 4.995 V | 1 A | K1–K8 coils, U5 and the branch ACS724, U4/U9, U25, U2 |
| `+3.3V` | U26 TPS629210 | 3.311 V | 1 A | U1, U24, U3, U20, U25, pull-ups, GNSS bias |
| `+3V8` | U19 TPS54540B | 3.80 V | 5 A | U21 modem, D14 anode |
| `VIN_3V3_BUCK` | D20 / D21 / D22 | ≈14.6 V AC, ≈10.8 V pack, ≈4.7 V USB/FTDI | — | U26 input only |
| `VDD_EXT` | U21 internal LDO | 1.8 V | — | U20 VCCA, OE divider, TP25, D23 |
| `+12V_BAT_main` | U18 BMS | 9.0–12.6 V | — | SW2 → `Battery_IN` |

## 3.6 Power Budget

The figures below are design estimates from datasheet values.

| Load | Rail | Typical | Peak | Basis |
|---|---|---|---|---|
| K1–K8 coils | `+5V` | 635 mA | 635 mA | 8 × 79.4 mA, all energised |
| U5, U10, U11, U14, U15, U16, U22, U23 | `+5V` | 80 mA | 112 mA | 8 × 10 mA typical, 14 mA maximum |
| U4, U9 ADS1115 | `+5V` | 0.3 mA | 0.6 mA | Two converters |
| U3 PCA9555 | `+3.3V` | 0.1 mA | 0.2 mA | Quiescent |
| U1 ESP32-S3 | `+3.3V` | 45 mA | 355 mA | Connected idle; 802.11b TX peak |
| U24 E28 | `+3.3V` | 14.5 mA | 580 mA | Receive / transmit burst |
| U21 EG915N | `+3V8` | 20 mA idle | 2 A | Registered idle; LTE burst |
| GNSS bias | `+3.3V` | 20 mA | 30 mA | Active antenna |

- **Idle:** about 80 mA on `+5V`, 80 mA on `+3.3V` and 20 mA on `+3V8`.
- **All relays energised:** the `+5V` load is about 0.72 A (coils plus sensors) of U27's 1 A rating.
- **`+3V8`:** sized for the modem's 2 A burst; U8's 60 W covers the whole downstream budget.
- **On the pack:** the all-relay load draws about 0.35 A at 12.6 V and 0.49 A at 9.0 V.

## 3.7 Battery Pack, BMS and Switches

U17 is a BK-18650-PC6 holder for six 18650 cells wired 3S2P: 11.1 V nominal, 12.6 V full. The
holder brings out the series taps as `/+12.6V`, `/+8.4V`, `/+4.2V` and `/0V`.

U18 is a 3S BMS module connected to the three taps and `/0V`; its output is `+12V_BAT_main`. C32
470 µF sits on that node. S3 and S4 are service switches that bypass the BMS: S3 connects `/+12.6V`
to `+12V_BAT_main` and S4 connects `/0V` to `GND`.

SW2 is the pack isolator: pin 2 is `+12V_BAT_main`, pin 1 is `Battery_IN`. Opening SW2 disconnects
the pack from U13 input 2. The pack is charged externally.

## 3.8 Off-State Current

With AC absent and SW2 closed, the pack supplies only the U13 dividers and the battery-sense
divider:

| Path | Current at 12.6 V |
|---|---|
| CP2 divider R70 / R71 | ≈162 µA |
| OV2 divider R74 / R75 | ≈97 µA |
| Battery divider R59 / R60 | ≈315 µA |
| U13 quiescent | ≈15 µA |
| **Total** | **≈0.6 mA** |

The BMS's own consumption is set by U18. With SW2 open the board draws nothing from the pack.

---

# 4. Power Control and Operating States

The power stage is a series chain. Branch current passes through K1, then U5, then one of K2 to K8,
then that branch's sensor, before it reaches the terminal. This order makes K1 the gate for the
whole bank and lets U5 measure the sum of all branches.

## 4.1 The Mains Chain

```text
J13 ·2 ─► F1 ─► L ─► K1 ·1 ─► ·3 ─► Master_to_slave_relays ─► U5 ─► Slave_Relays_PWR

Slave_Relays_PWR ──┬──► K2 ──► U10 ──► J14 ·1  TB1
                   ├──► K3 ──► U11 ──► J15 ·1  TB2
                   ├──► K4 ──► U14 ──► J16 ·1  TB3
                   ├──► K5 ──► U15 ──► J17 ·1  TB4
                   ├──► K6 ──► U16 ──► J18 ·1  TB5
                   ├──► K7 ──► U22 ──► J19 ·1  TB6
                   └──► K8 ──► U23 ──► J20 ·1  TB7
```

K1's common contact is `L` and its normally open contact is `Master_to_slave_relays`, the input of
U5. U5's output, `Slave_Relays_PWR`, is the common feed for the seven branch relays. Each branch
relay switches that feed to its own sensor, and the sensor output goes to pin 1 of its terminal.
Pin 2 of every terminal is `NN`, the neutral return.

The chain is entirely on the board, forming a copper interlock: the branch terminals are live only
when K1 is closed. U5 measures the total current of all energised branches; each branch sensor
measures its own branch.

## 4.2 Relay Contacts and Snubbers

Each relay is a single-pole changeover; the normally open contact is used.

| Ref | Driver | Common | Normally open | Sensor | Terminal | ADC |
|---|---|---|---|---|---|---|
| K1 | Q1 BC817, R4 470 Ω | `L` | `Master_to_slave_relays` | U5 | — | `/ADC0` |
| K2 | Q2 BC817, R7 470 Ω | `Slave_Relays_PWR` | `C7` pad 1 | U10 | J14 ·1 `TB1` | `/ADC1` |
| K3 | Q5 BC817, R10 470 Ω | `Slave_Relays_PWR` | `C8` pad 1 | U11 | J15 ·1 `TB2` | `/ADC2` |
| K4 | Q6 BC817, R14 470 Ω | `Slave_Relays_PWR` | `C9` pad 1 | U14 | J16 ·1 `TB3` | `/ADC3` |
| K5 | Q7 BC817, R20 470 Ω | `Slave_Relays_PWR` | `C10` pad 1 | U15 | J17 ·1 `TB4` | `/ADC4` |
| K6 | Q8 BC817, R23 470 Ω | `Slave_Relays_PWR` | `C11` pad 1 | U16 | J18 ·1 `TB5` | `/ADC5` |
| K7 | Q9 BC817, R26 470 Ω | `Slave_Relays_PWR` | `C12` pad 1 | U22 | J19 ·1 `TB6` | `/ADC6` |
| K8 | Q10 BC817, R34 470 Ω | `Slave_Relays_PWR` | `C13` pad 1 | U23 | J20 ·1 `TB7` | `/ADC7` |

The relay is an Omron G5LE-1 with a 5 VDC coil: 79.4 mA, 63 Ω, 10 ms operate and 5 ms release. The
normally open contact is rated 10 A at 250 VAC for general use. Each coil sits between `+5V` and its
driver transistor, with an SS34 flyback diode across it.

Every contact has a series RC snubber from common to normally open, suppressing the inductive kick
of the cabinet's contactor coil. K1 uses C6 47 nF / 275 VAC X2 with R6 100 Ω; K2 to K8 use C7 to
C13, each 47 nF / 275 VAC X2, with R9, R13, R19, R22, R25, R29 and R36 (100 Ω). With a contact open,
the snubber passes about 3 mA at 230 V / 50 Hz.

## 4.3 Relay Drivers and Power-Up State

Each relay is driven by its own BC817 NPN transistor: the expander output feeds a 470 Ω base
resistor, the emitter is grounded and the collector pulls the coil low. A 10 kΩ base-to-ground
resistor holds the transistor off when the expander output is high-impedance. With a 3.3 V output
the base current is about 5.5 mA, saturating the transistor against the 79.4 mA coil.

| Bit | Net | Relay | Function |
|---|---|---|---|
| P0.0 | `Master_relay` | K1 | Master gate for the whole bank |
| P0.1 | `relay1` | K2 | Branch 1, J14 `TB1` |
| P0.2 | `relay2` | K3 | Branch 2, J15 `TB2` |
| P0.3 | `relay3` | K4 | Branch 3, J16 `TB3` |
| P0.4 | `relay4` | K5 | Branch 4, J17 `TB4` |
| P0.5 | `relay5` | K6 | Branch 5, J18 `TB5` |
| P0.6 | `relay6` | K7 | Branch 6, J19 `TB6` |
| P0.7 | `relay7` | K8 | Branch 7, J20 `TB7` |

A high output energises the relay. At power-up the PCA9555 configures every pin as an input with a
weak internal pull-up (about 100 kΩ); the 10 kΩ base pull-down holds each base at about 0.3 V, so
all eight relays are released until firmware configures the port.

**Initialisation sequence:** write `0x00` to the output register, then clear the configuration
register to make the pins outputs (register addresses in section 7.3).

Relay state is monitored through the current sensors.

## 4.4 Operating States

| State | AC at J13 | SW2 | `+5V` | Relays | Behaviour |
|---|---|---|---|---|---|
| Normal, AC present | Yes | Closed | Up | Controllable | All rails up, pack on standby |
| AC present, pack isolated | Yes | Open | Up | Controllable | Board runs from AC |
| Backup, AC lost | No | Closed | Up | Controllable | Pack powers the board; branch outputs unpowered |
| Fully isolated | No | Open | Down | Released | Board off unless USB or FTDI is connected |
| Bench, USB only | No | Any | Down | Released | `+3.3V` only |
| Bench, FTDI only | No | Any | Down | Released | `+3.3V` only |

In the backup state the controller keeps the radios active and reports the outage. Since the
branch outputs switch the same AC line, they are unpowered until AC returns.

In the bench states, D21 or D20 feeds U26, and the controller, the LoRa module and the main I²C bus
run from `+3.3V`. `+5V` is off, so U25 is disabled and the relays, sensors and ADC bus are inactive.
This state is used for firmware development without mains or a pack.

## 4.5 Shutdown and Isolation

- **AC:** the cabinet's HOA selector is the master; switching the cabinet to Hand or Off, or
  isolating the upstream supply, removes AC from the board. F1 provides protection.
- **Pack:** SW2 isolates the pack. With AC present the board continues on `+15V`.
- **Full de-energisation:** remove AC and open SW2.
- **Controller:** EN1 resets the controller and BOOT1 selects download mode. The relay bank keeps its
  state through a controller reset (section 2.2).

---

# 5. Connectors and External Interfaces

| Ref | Type | Function |
|---|---|---|
| J13 | KF45C-9.5, 2-pin | 220 VAC line input, L and N |
| J14–J20 | KF45C-9.5, 2-pin, seven | Branch outputs `TB1`–`TB7` and `NN` return |
| J5 | SMA, vertical | LTE main RF, U21 `ANT_MAIN` |
| J6 | SMA, vertical | LTE GNSS, U21 `ANT_GNSS` |
| J11 | USB-C receptacle | Native USB-Serial-JTAG, 5 V bench input |
| J12 | 2.54 mm, 1×6 header | UART0, auto-reset, FTDI 5 V input |
| U12 | Nano-SIM socket | USIM1 |

All cabinet connections are 220 VAC terminals on J13 and J14–J20. The radios, console ports and SIM
are the other external interfaces.

## 5.1 J13 — AC Line Input

J13 is a two-pin KF45C-9.5 screw terminal at the left edge, with its wire entry facing the board
edge. Pin 2 is the line and goes to F1; pin 1 is the neutral and goes to `NN`. The silkscreen marks
`L` and `N`. J13 receives the 220 VAC control feed from the cabinet and supplies both U8 and the
MID400 presence sensor.

## 5.2 J14–J20 — Branch Outputs

The seven branch terminals are identical two-pin KF45C-9.5 connectors along the bottom edge. Pin 1
is the switched line for the branch (`TB1` to `TB7`); pin 2 is the common neutral return `NN`. A load
connects between pin 1 and pin 2 of its terminal.

| Ref | Pin 1 net | Sensor | ADC channel |
|---|---|---|---|
| J14 | `TB1` | U10 ACS724 | `/ADC1` |
| J15 | `TB2` | U11 ACS724 | `/ADC2` |
| J16 | `TB3` | U14 ACS724 | `/ADC3` |
| J17 | `TB4` | U15 ACS724 | `/ADC4` |
| J18 | `TB5` | U16 ACS724 | `/ADC5` |
| J19 | `TB6` | U22 ACS724 | `/ADC6` |
| J20 | `TB7` | U23 ACS724 | `/ADC7` |

The terminals sit on about a 23.5 mm pitch with 3.5 mm pads and 2.0 mm drills, leaving room for a
screwdriver between adjacent terminals.

## 5.3 J5 and J6 — LTE Antennas

J5 (main RF) and J6 (GNSS) are Amphenol 901-144 vertical SMA connectors on the left edge, each with
four shield pads on `GND`. Both connect to U21. The RF paths, including the GNSS antenna bias, are
described in section 8.2.

## 5.4 J11 — USB-C

J11 is a USB-C receptacle on the top edge carrying the ESP32-S3's native USB-Serial-JTAG pair on
A6/B6 and A7/B7, so programming and the serial console work directly over USB. R48 and R50 (5.5 kΩ)
from CC1 and CC2 to ground configure the board as a sink. VBUS feeds D21 and the `VIN_3V3_BUCK` OR
node.

U6 USBLC6-2P6 sits in line between the connector and the module and provides ESD protection. Pads 1
and 3 are the connector's D− and D+; pads 6 and 4 are the board-side nets `N` and `P` to U1 pads 13
and 14; pad 5 is VBUS. The shield pads are grounded.

## 5.5 J12 — UART and Auto-Reset Header

J12 is a 1×6, 2.54 mm header on the top edge, wired for a standard FTDI-style cable.

| Pin | Net | Direction | Function |
|---|---|---|---|
| 1 | `CH_DTR` | Input | DTR from the cable, drives the reset transistor |
| 2 | `TX0` | Output | UART0 TX, U1 pad 37 |
| 3 | `RX0` | Input | UART0 RX, U1 pad 36 |
| 4 | `FTDI_PWR` | Input | 5 V from the cable, through D20 to U26 |
| 5 | `CH_RTS` | Input | RTS from the cable, drives the boot transistor |
| 6 | `GND` | — | Ground |

`TX0` and `RX0` are the UART0 bootloader and console pair. Pin 4 is a supply input, with D20
blocking back-feed to the cable. The auto-reset circuit (Q11, Q12) is described in section 9.2.

## 5.6 U12 — Nano-SIM Socket

U12 is a push-push nano-SIM socket connected to the modem's USIM1 interface. Signal details are in
section 7.7.

---

# 6. GPIO Map

All 41 pins of U1 ESP32-S3-WROOM-1.

| Pin | Signal | Net | Function | Notes |
|---|---|---|---|---|
| 1 | GND | `GND` | Ground | |
| 2 | 3V3 | `+3.3V` | Supply | Main 3.3 V rail |
| 3 | EN | `EN_PIN_ESP32` | Chip enable | R53 10 kΩ pull-up, C15/C18 10 nF, EN1, Q11 |
| 4 | IO4 | `LTE_TX` | UART1 TX → modem RX | Through U20 B1 → A1; U21 `MAIN_RXD` |
| 5 | IO5 | `LTE_RX` | UART1 RX ← modem TX | Through U20 B2 ← A2; U21 `MAIN_TXD` |
| 6 | IO6 | `LTE_RESET` | Modem reset drive | High → Q3 → `RESET_N` low; R42 4.7 kΩ, R43 47 kΩ |
| 7 | IO7 | `EN_LTE` | Modem 3.8 V rail enable | High = `+3V8` on; R18 100 kΩ pull-down |
| 8 | IO15 | — | Unused | |
| 9 | IO16 | `Voltage_Presence` | AC presence input | Low = AC present; R1 10 kΩ pull-up |
| 10 | IO17 | — | Unused | |
| 11 | IO18 | — | Unused | |
| 12 | IO8 | `SDA` | I²C data | R64 4.7 kΩ to `+3.3V`; U3 and U25 |
| 13 | IO19 | `N` | USB D− | Native USB-Serial-JTAG; J11 |
| 14 | IO20 | `P` | USB D+ | Native USB-Serial-JTAG; J11 |
| 15 | IO3 | — | Unused | JTAG-source strapping pin |
| 16 | IO46 | — | Unused | Boot strapping pin |
| 17 | IO9 | `SCL` | I²C clock | R58 4.7 kΩ to `+3.3V`; U3 and U25 |
| 18 | IO10 | `NSS_LORA` | LoRa chip select | U24 pad 6; SPI2 CS0 pin |
| 19 | IO11 | `MOSI_LORA` | SPI data out | U24 pad 3 |
| 20 | IO12 | `SCK_LORA` | SPI clock | U24 pad 5 |
| 21 | IO13 | `MISO_LORA` | SPI data in | U24 pad 4 |
| 22 | IO14 | — | Unused | |
| 23 | IO21 | — | Unused | |
| 24 | IO47 | `VIN_STATE` | Source in use | Low = pack, high = AC; R81 10 kΩ pull-up |
| 25 | IO48 | — | Unused | |
| 26 | IO45 | — | Unused | `VDD_SPI` strapping pin |
| 27 | IO0 | `IO0` | Boot mode | R47 10 kΩ pull-up, C14 10 nF, BOOT1, Q12 |
| 28 | IO35 | — | Unused | |
| 29 | IO36 | — | Unused | |
| 30 | IO37 | — | Unused | |
| 31 | IO38 | `RXEN` | LoRa receive enable | U24 pad 8 |
| 32 | IO39 | `DIO1` | LoRa interrupt input | U24 pad 13 |
| 33 | IO40 | `BUSY_LORA` | LoRa busy input | U24 pad 12 |
| 34 | IO41 | `RESET_LORA` | LoRa reset | U24 pad 11; R37 10 kΩ pull-up, C37 0.1 µF |
| 35 | IO42 | `TXEN` | LoRa transmit enable | U24 pad 9 |
| 36 | RXD0 | `RX0` | UART0 RX | GPIO44; from J12 pin 3 |
| 37 | TXD0 | `TX0` | UART0 TX | GPIO43; to J12 pin 2 |
| 38 | IO2 | `Battery_Level` | Divided pack voltage | R59 30 kΩ / R60 10 kΩ; ADC1 channel 1 |
| 39 | IO1 | — | Unused | |
| 40 | GND | `GND` | Ground | |
| 41 | GND | `GND` | Ground | Exposed thermal pad |

Twenty-four pads carry signals (including EN), one is the supply, three are ground and thirteen are
unused. The native USB port reaches J11 and the UART0 ROM console reaches J12, so the controller can
be programmed and observed through either.

## 6.1 Boot Strapping Pins

| Pin | Strap | Effect | On this board |
|---|---|---|---|
| IO0 | Boot mode | Low at reset selects download mode | R47 10 kΩ pull-up, C14 10 nF, BOOT1, Q12 |
| IO3 | JTAG source | Selects the JTAG signal source | Default level |
| IO45 | `VDD_SPI` voltage | Selects the flash supply voltage | Default level |
| IO46 | Boot mode | Sampled with IO0 at reset | Default level |

IO0 is held high by R47 and pulled low by BOOT1 or by Q12 during the serial auto-reset sequence; C14
slows the edge. IO3, IO45 and IO46 take their default levels at reset.

The board's control signals sit on non-strapping pins. `EN_LTE` (IO7) is pulled down by R18, so
`+3V8` stays off until firmware drives IO7 high. `LTE_RESET` (IO6) drives only the base of Q3, with
R43 to ground, so the modem is not reset while the controller is in reset. `Voltage_Presence`
(IO16), `VIN_STATE` (IO47) and `Battery_Level` (IO2) are inputs.

## 6.2 Analogue Inputs

The board uses one controller ADC input: GPIO2 `Battery_Level`, ADC1 channel 1. The divider scales
`Battery_IN` by 0.25:

| Pack voltage | Pin voltage |
|---|---|
| 12.6 V (full) | 3.15 V |
| 11.1 V (nominal) | 2.78 V |
| 9.0 V (empty) | 2.25 V |

The divider's source impedance is 7.5 kΩ. The eight current-sense channels are measured by U4 and
U9 ADS1115 (section 7.4) and read over I²C.

---

# 7. Buses, Addresses and Signals

## 7.1 Bus Map

| Bus | Pins | Device | Address / rate | Notes |
|---|---|---|---|---|
| I²C control | GPIO8 SDA, GPIO9 SCL | U3 PCA9555, U25 PCA9306 | `0x20`, 100–400 kHz | R64/R58 4.7 kΩ to `+3.3V` |
| I²C measurement | `SDA_ADC`, `SCL_ADC` | U4/U9 ADS1115, U25 | `0x48`, `0x49`, 100–400 kHz | R65/R66 4.7 kΩ to `+5V` |
| SPI2 | GPIO10 CS, GPIO11 MOSI, GPIO12 SCK, GPIO13 MISO | U24 E28-2G4M27SX | Up to 10 Mbps | Control lines on GPIO38–GPIO42 |
| UART1 | GPIO4 TX, GPIO5 RX | U21 EG915NEUAP | 115200 8N1 | Through U20; TX/RX |
| UART0 | TXD0, RXD0 | J12 header | Application-defined | Flashing, console and auto-reset |
| SIM | `USIM1_CLK`, `USIM1_RST`, `USIM1_DATA` | U12 socket | — | 0 Ω links, ESD array D5 |
| LTE debug | `DBG_TXD`, `DBG_RXD` | U21 EG915NEUAP | 115200 8N1 | TP13 and TP24; 1.8 V |

## 7.2 I²C Bus and Level Shifting

The board has two I²C segments joined by U25 PCA9306D, a passive bidirectional translator.

| Segment | Reference | Devices | Pull-ups |
|---|---|---|---|
| Control | `+3.3V` | U1 master, U3 `0x20`, U25 SCL1/SDA1 | R64 4.7 kΩ on SDA, R58 4.7 kΩ on SCL |
| Measurement | `+5V` | U4 `0x48`, U9 `0x49`, U25 SCL2/SDA2 | R65 4.7 kΩ on `SCL_ADC`, R66 4.7 kΩ on `SDA_ADC` |

| U25 pin | Name | Net | Connection |
|---|---|---|---|
| 1 | `GND` | `GND` | Ground |
| 2 | `VREF1` | `+3.3V` | Low-side reference |
| 3 | `SCL1` | `SCL` | Control clock |
| 4 | `SDA1` | `SDA` | Control data |
| 5 | `SDA2` | `SDA_ADC` | Measurement data |
| 6 | `SCL2` | `SCL_ADC` | Measurement clock |
| 7 | `VREF2` | `Net-(U25-EN)` | Tied to pin 8 |
| 8 | `EN` | `Net-(U25-EN)` | R57 200 kΩ to `+5V`, C19 100 pF to `GND` |

VREF2 and EN are pulled to `+5V` through R57, so the translator is enabled whenever `+5V` is
present. In the bench states (USB or FTDI only), the measurement segment is unpowered and U3 remains
reachable at `0x20` on the control side.

## 7.3 U3 — Relay Expander

| Property | Value |
|---|---|
| Part | `PCA9555D` |
| Package | SOIC-24W, 7.5 × 15.4 mm |
| Interface | I²C, `0x20` (A2 = A1 = A0 = 0) |
| Supply | `+3.3V`, C81 100 nF |
| Port 0 | Eight outputs to K1–K8 |
| Port 1 | Unused |
| Defaults | Output latch `0xFF`, configuration `0xFF` |

| Pin | Name | Connection |
|---|---|---|
| 1 | `INT` | Not connected |
| 2 | `A1` | Not connected |
| 3 | `A2` | Not connected |
| 4 | `P0.0` | `Master_relay` → K1 |
| 5 | `P0.1` | `relay1` → K2 |
| 6 | `P0.2` | `relay2` → K3 |
| 7 | `P0.3` | `relay3` → K4 |
| 8 | `P0.4` | `relay4` → K5 |
| 9 | `P0.5` | `relay5` → K6 |
| 10 | `P0.6` | `relay6` → K7 |
| 11 | `P0.7` | `relay7` → K8 |
| 12 | `GND` | `GND` |
| 13–20 | `P1.0`–`P1.7` | Not connected |
| 21 | `A0` | Not connected |
| 22 | `SCL` | `SCL`, R58 4.7 kΩ to `+3.3V` |
| 23 | `SDA` | `SDA`, R64 4.7 kΩ to `+3.3V` |
| 24 | `VDD` | `+3.3V`, C81 100 nF |

The port-0 bit map is given in section 4.3.

**Initialisation:** write `0x00` to output register 0 (`0x02`) while the port is still an input,
then write `0x00` to configuration register 0 (`0x06`) to make the port outputs.

U3 holds its port-0 state through a controller reset until firmware writes it again or `+3.3V` is
removed.

## 7.4 U4 and U9 — Current-Sense ADCs

| Property | Value |
|---|---|
| Part | `ADS1115IDGS`, two devices |
| Package | TSSOP-10, 3 × 3 mm |
| Interface | I²C; U4 **`0x48`**, U9 **`0x49`** |
| Resolution | 16 bit |
| Full scale | ±6.144 V, 187.5 µV per code |
| Data rate | 8–860 SPS |
| Supply | `+5V`; C4 and C5 100 nF |
| Inputs | Four single-ended channels each |
| Reference | Internal |
| Read mode | Polled over I²C (`ALERT/RDY` not connected) |

| Pin | Name | U4 | U9 |
|---|---|---|---|
| 1 | `ADDR` | `GND` → `0x48` | `+5V` → `0x49` |
| 2 | `ALERT/RDY` | Not connected | Not connected |
| 3 | `GND` | `GND` | `GND` |
| 4 | `AIN0` | U5 `/ADC0` | U15 `/ADC4` |
| 5 | `AIN1` | U10 `/ADC1` | U16 `/ADC5` |
| 6 | `AIN2` | U11 `/ADC2` | U22 `/ADC6` |
| 7 | `AIN3` | U14 `/ADC3` | U23 `/ADC7` |
| 8 | `VDD` | `+5V`, C4 100 nF | `+5V`, C5 100 nF |
| 9 | `SDA` | `SDA_ADC` | `SDA_ADC` |
| 10 | `SCL` | `SCL_ADC` | `SCL_ADC` |

| Channel | Sensor | ADC / AIN | Filter | Branch |
|---|---|---|---|---|
| 0 | U5 ACS724 | U4 AIN0 | C25 10 nF | Total current |
| 1 | U10 ACS724 | U4 AIN1 | C27 10 nF | TB1 |
| 2 | U11 ACS724 | U4 AIN2 | C28 10 nF | TB2 |
| 3 | U14 ACS724 | U4 AIN3 | C29 10 nF | TB3 |
| 4 | U15 ACS724 | U9 AIN0 | C31 10 nF | TB4 |
| 5 | U16 ACS724 | U9 AIN1 | C35 10 nF | TB5 |
| 6 | U22 ACS724 | U9 AIN2 | C40 10 nF | TB6 |
| 7 | U23 ACS724 | U9 AIN3 | C41 10 nF | TB7 |

All eight sensors are ACS724xLCTR-30AB parts: 66 mV/A sensitivity, 2.5 V zero-current output and a
±30 A range. Each `VIOUT` drives its ADC input directly, and each `FILTER` pad has 10 nF to `GND`.
One ADC code represents 2.84 mA; zero current is about code 13,333. Current is obtained by
subtracting the zero level and scaling by 2.84 mA per code.

| Current | Sensor output | Approximate code |
|---|---|---|
| 0 A | 2.500 V | 13,333 |
| +10 A | 3.160 V | 16,853 |
| −10 A | 1.840 V | 9,813 |
| +20 A | 3.820 V | 20,373 |
| −20 A | 1.180 V | 6,293 |
| +30 A | 4.480 V | 23,893 |
| −30 A | 0.520 V | 2,773 |

The ±30 A rows show the sensor's full electrical range; the switched branch current is rated 10 A by
the G5LE-1 contact.

## 7.5 SPI — U24 LoRa Module

| Signal | ESP32 pin | U24 pad | Direction |
|---|---|---|---|
| `NSS_LORA` | GPIO10 | 6 | out |
| `MOSI_LORA` | GPIO11 | 3 | out |
| `SCK_LORA` | GPIO12 | 5 | out |
| `MISO_LORA` | GPIO13 | 4 | in |
| `BUSY_LORA` | GPIO40 | 12 | in |
| `DIO1` | GPIO39 | 13 | in |
| `RESET_LORA` | GPIO41 | 11 | out |
| `RXEN` | GPIO38 | 8 | out |
| `TXEN` | GPIO42 | 9 | out |

The four SPI signals use the ESP32-S3's default SPI2 IO_MUX pins (FSPICS0, FSPID, FSPICLK, FSPIQ),
so they reach the peripheral directly; chip select can be driven by the SPI2 hardware or as a GPIO.
The module supports SPI rates up to 10 Mbps, set by firmware. `RESET_LORA` is held high by R37
10 kΩ and filtered by C37 0.1 µF. `RXEN` and `TXEN` select the module's receive and transmit paths.

## 7.6 UARTs

| Port | Pins | Peer | Purpose |
|---|---|---|---|
| UART0 | TXD0 / RXD0 (GPIO43 / GPIO44) | J12 header | Flashing, console and auto-reset |
| UART1 | GPIO4 / GPIO5 | U21 EG915NEUAP | AT command and data channel |
| LTE debug | TP13 / TP24 | U21 EG915NEUAP | Modem firmware traces, 1.8 V |

UART0 is the ROM console and the path esptool uses through J12; DTR and RTS from the adapter drive
the auto-reset transistors.

UART1 passes through U20 TXS0102DCUR, which translates between the modem's 1.8 V logic and the
controller's 3.3 V (details in section 8.1). The link uses TX and RX at the modem default of
115200 8N1.

The modem debug UART is brought out on TP13 `DBG_TXD` and TP24 `DBG_RXD` at 1.8 V.

## 7.7 SIM Interface

| Signal | Socket pad | Series | Modem pin | Notes |
|---|---|---|---|---|
| `USIM1_VDD` | 1 | — | 43 | C55 100 nF at the socket |
| `USIM1_RST` | 2 | R33 0 Ω | 44 | C58 33 pF, D5 pad 1 |
| `USIM1_CLK` | 3 | R40 0 Ω | 46 | C57 33 pF, D5 pad 2 |
| `USIM1_DATA` | 7 | R41 0 Ω | 45 | C56 33 pF, R31 15 kΩ, D5 pad 4 |
| `GND` | 5, 8–11 | — | — | Shell and signal ground |
| `VPP` | 6 | — | — | Not connected |

The SIM interface is a three-wire link between U12 and U21: clock, reset and bidirectional data,
with the card supply generated by the modem on `USIM1_VDD`. R31 15 kΩ pulls the data line up to
`USIM1_VDD`. D5 TPD4E05U06DQAR clamps the three signal lines on the socket side of the 0 Ω links.
The card is powered whenever `+3V8` is on.

## 7.8 Power-State Signals

| Signal | ESP32 pin | Direction | Source or destination | Meaning |
|---|---|---|---|---|
| `Voltage_Presence` | GPIO16 | input | U2 MID400 pin 6 | Low = AC present; R1 10 kΩ pull-up to `+3.3V` |
| `VIN_STATE` | GPIO47 | input | U13 pin 9 `ST` | Low = pack selected; R81 10 kΩ pull-up to `+3.3V` |
| `Battery_Level` | GPIO2 | input | R59 30 kΩ / R60 10 kΩ | Divided pack voltage; 3.15 V at 12.6 V; ADC1 channel 1 |
| `EN_LTE` | GPIO7 | output | U19 pin 3 `EN` | High = `+3V8` on; R18 100 kΩ pull-down |
| `LTE_RESET` | GPIO6 | output | Q3 base through R42 4.7 kΩ | High = `RESET_N` low |
| `RESET_N` | — | modem input | U21 pin 17 | Active low; Q3 collector, TP30 |
| `NET_STATUS` | — | modem output | U21 pin 21 | Drives D14 |
| `PWRKEY` | — | modem input | U21 pin 15 | Held low by R12 220 Ω, TP32 |

`Voltage_Presence` indicates that AC is present at J13, and `VIN_STATE` indicates which input U13 has
selected. The modem's registration state is read over the AT interface.

---

# 8. Radio and Network Interfaces

The board has two radio links, LTE through U21 and 2.4 GHz LoRa through U24, plus the ESP32-S3's
integrated Wi-Fi and Bluetooth. The two SMA connectors serve the LTE modem and its GNSS receiver;
the LoRa module and the ESP32-S3 each use their own antenna interface.

## 8.1 U21 — LTE Modem

| Property | Value |
|---|---|
| Part | `EG915NEUAP-N06-SGNSA`, Quectel EG915N |
| Standard | LTE Cat 1, 10 Mbps down / 5 Mbps up |
| Fallback | GSM/EDGE/GPRS |
| Bands | LTE-FDD B1/B3/B7/B8/B20; GSM B3/B8 |
| Package | LGA, 23.6 × 19.9 × 2.4 mm, 126 pads |
| Supply | `+3V8`, 3.80 V nominal (3.4–4.5 V) |
| Rail enable | GPIO7 `EN_LTE`, active high |
| Reset | `RESET_N`, active low, driven by Q3 |
| Power key | Tied low by R12 220 Ω, TP32 |
| Host link | UART1, 115200 8N1 |
| SIM | Nano-SIM socket U12 |
| Antenna | `ANT_MAIN` through J5 |
| GNSS | `ANT_GNSS` through J6 |
| Status | `NET_STATUS`, pin 21, drives D14 |

| Modem pin | Name | Direction | Net | Board connection |
|---|---|---|---|---|
| 15 | `~PWRKEY` | in | `Net-(U21A-~{PWRKEY})` | R12 220 Ω to `GND`, TP32 |
| 17 | `RESET_N` | in | `RESET_N` | Q3 collector, TP30 |
| 21 | `NET_STATUS` | out | `NET_STATUS` | R45 → Q4 → R56 → D14 |
| 22 | `DBG_RXD` | in | `DBG_RXD` | TP24, D18 |
| 23 | `DBG_TXD` | out | `DBG_TXD` | TP13, D17 |
| 29 | `VDD_EXT` | out | `VDD_EXT` | U20 VCCA, R28, TP25, D23 |
| 32, 33 | `VBAT_BB` | power | `+3V8` | U19 output |
| 34 | `MAIN_RXD` | in | `MAIN_RXD` | U20 A1 ← B1 `LTE_TX` ← GPIO4 |
| 35 | `MAIN_TXD` | out | `MAIN_TXD` | U20 A2 → B2 `LTE_RX` → GPIO5 |
| 43 | `USIM1_VDD` | out | `USIM1_VDD` | U12 pad 1, C55 |
| 44 | `USIM1_RST` | out | `USIM1_RST` | U12 pad 2, R33, C58 |
| 45 | `USIM1_DATA` | I/O | `USIM1_DATA` | U12 pad 7, R41, C56 |
| 46 | `USIM1_CLK` | out | `USIM1_CLK` | U12 pad 3, R40, C57 |
| 47 | `USIM1_GND` | ground | `GND` | SIM ground |
| 49 | `ANT_GNSS` | RF | `ANT_GNSS` | C64, R49, C65, L4, D16, J6 |
| 52, 53 | `VBAT_RF` | power | `+3V8` | U19 output |
| 60 | `ANT_MAIN` | RF | `ANT_MAIN` | C60, R32, C59, D15, J5 |
| 28 pads | `GND` | ground | `GND` | Ground plane |

**Power-on.** `~PWRKEY` is held low by R12, so the module starts as soon as `+3V8` appears. The
modem is powered down by driving GPIO7 low or with its AT power-down command.

**Reset.** GPIO6 drives Q3 BC847 through R42 4.7 kΩ, with R43 47 kΩ holding the base low. When
GPIO6 is high, Q3 pulls `RESET_N` low; the module's internal pull-up returns it high. Firmware sets
the pulse width.

**Status LED.** `NET_STATUS` drives D14 through Q4 BC847 (section 9.1).

**Level shifting.** The modem's UART and `VDD_EXT` use 1.8 V logic. U20 TXS0102DCUR translates the
two UART lines: VCCA is `VDD_EXT` (modem side) and VCCB is `+3.3V` (ESP32-S3 side). R28 10 kΩ and
R30 120 kΩ hold OE at about 1.66 V, so the translator is enabled whenever the modem is powered.
`VDD_EXT` is the modem's 1.8 V reference output.

**Debug port.** `DBG_TXD` and `DBG_RXD` are brought to TP13 and TP24 at 1.8 V, with D17 and D18 as
TVS clamps, for use with a 1.8 V serial adapter. `VDD_EXT` is clamped by D23.

**GNSS.** `ANT_GNSS` (pin 49) connects to J6 through the bias and matching network in section 8.2.
The receiver is enabled and configured over the AT interface.

## 8.2 J5 and J6 — Antenna Connectors

| Property | J5 — LTE | J6 — GNSS |
|---|---|---|
| Connector | Amphenol 901-144, SMA female, vertical | Amphenol 901-144, SMA female, vertical |
| Signal net | `Net-(J5-In)` | `Net-(J6-In)` |
| Protection | D15 PESD0402-140 | D16 PESD0402-140 |
| Series elements | R32 0 Ω | C65 100 pF, R49 0 Ω |
| Bias | — | `+3.3V` → R52 10 Ω → L4 47 nH |
| Matching positions | C59, C60, DNP | C61, C64, DNP |
| Modem pin | 60 `ANT_MAIN` | 49 `ANT_GNSS` |

**J5 (LTE main).** The centre pin feeds `Net-(J5-In)`, clamped by D15 on the connector side, with C59
as a shunt matching position. R32 0 Ω links the line to `ANT_MAIN` at U21 pin 60, where C60 provides
the second shunt position.

**J6 (GNSS).** The port supplies bias for an active antenna. D16 clamps the connector side, and L4
47 nH injects DC from `+3.3V` through R52 10 Ω; C66 100 nF decouples the feed. C65 100 pF blocks the
DC from the modem, and R49 0 Ω links to `ANT_GNSS` at U21 pin 49. The bias is present whenever
`+3.3V` is on.

C59, C60, C61 and C64 are 0603 shunt positions from the RF line to ground, two per path, allowing a
matching network to be fitted without a layout change. R32 and R49 also allow either path to be
opened for measurement. The RF transitions are supported by local ground pours and 23 RF-launch
copper pours.

## 8.3 U24 — LoRa Module

| Property | Value |
|---|---|
| Part | `E28-2G4M27SX` |
| Radio | SX1281 |
| Band | 2.4–2.5 GHz |
| Output | 27 dBm |
| Interface | SPI, up to 10 Mbps |
| Supply | `+3.3V` |
| Current | 580 mA transmit, 14.5 mA receive |
| Package | 15 × 20 mm |
| Antenna | Module's own antenna interface |

| U24 pad | Name | Net | Connection |
|---|---|---|---|
| 1 | `VCC` | `+3.3V` | Supply |
| 2 | `GND` | `GND` | Ground |
| 3 | `MOSI` | `MOSI_LORA` | GPIO11 |
| 4 | `MISO` | `MISO_LORA` | GPIO13 |
| 5 | `SCK` | `SCK_LORA` | GPIO12 |
| 6 | `NSS` | `NSS_LORA` | GPIO10 |
| 7 | `GND` | `GND` | Ground |
| 8 | `RXEN` | `RXEN` | GPIO38 |
| 9 | `TXEN` | `TXEN` | GPIO42 |
| 10 | `GND` | `GND` | Ground |
| 11 | `RESET` | `RESET_LORA` | GPIO41, R37 10 kΩ pull-up, C37 0.1 µF |
| 12 | `BUSY` | `BUSY_LORA` | GPIO40 |
| 13 | `DIO1` | `DIO1` | GPIO39 |
| 14 | `DIO2` | — | Not connected |
| 15 | `DIO3` | — | Not connected |
| 16 | `GND` | `GND` | Ground |

U24 is a complete 2.4 GHz transceiver module. The board supplies 3.3 V, SPI (section 7.5) and five
control lines. Its 580 mA transmit burst is the largest single load on `+3.3V` (section 3.6).

## 8.4 Wi-Fi and Bluetooth — U1

| Property | Value |
|---|---|
| Radio | ESP32-S3-WROOM-1, integrated |
| Bands | 2.4 GHz Wi-Fi 802.11 b/g/n, Bluetooth 5 LE |
| Antenna | PCB antenna on the module |
| Keepout | `F.Cu` and `B.Cu`, x 150.955–198.955 mm, y 28.32–49.32 mm |
| Module position | Top edge, antenna end overhangs by ≈6.02 mm |

Wi-Fi and Bluetooth use the module's PCB antenna and are controlled through U1 firmware. The module
body extends about 6.02 mm past the top edge, placing the antenna in free space. A 48.0 × 21.0 mm
keepout on `F.Cu` and `B.Cu` covers that area and excludes tracks, vias, pads, pours and footprints.

---

# 9. Indicators, Test Points and Switches

The board has one LED, a pack isolator, two BMS service slides, two push buttons and seventeen test
points.

## 9.1 LED

| Ref | Silk | Path | Current | Meaning |
|---|---|---|---|---|
| D14 | `Net LED` | `+3V8` → D14 → R56 2.2 kΩ → Q4 → `GND` | ≈0.73 mA | `NET_STATUS` is high |

D14 is an 0805 LED near the top edge. Its anode is on `+3V8` and its cathode is switched by Q4, which
is driven from the modem's 1.8 V `NET_STATUS` output through R45 4.7 kΩ, with R46 47 kΩ from base to
emitter. It lights while `NET_STATUS` is high, giving a visual indication of the modem's network
status.

## 9.2 Switches and Buttons

| Ref | Silk | Type | Function |
|---|---|---|---|
| SW2 | `ON/OFF` | Toggle, SPDT | Pack isolator |
| S3 | `+12V` | Slide, SPDT | BMS high-side bypass, service |
| S4 | `GND` | Slide, SPDT | BMS low-side bypass, service |
| EN1 | — | Push button | ESP32-S3 reset |
| BOOT1 | — | Push button | ESP32-S3 download mode |

**SW2** is a toggle (200MSP1T2B4M2QE footprint). Pin 2 is `+12V_BAT_main`, pin 1 is `Battery_IN`,
pin 3 is unused. Opening SW2 disconnects the pack from U13 input 2.

**S3 and S4** are E-Switch EG1218 SPDT slides used for BMS bypass during service. S3 connects
`/+12.6V` to `+12V_BAT_main` and S4 connects `/0V` to `GND`. In normal operation both rest on their
unconnected throw.

**EN1 and BOOT1** are RS-282G05A3-SM tactile switches near the top edge. EN1 shorts `EN_PIN_ESP32` to
ground; R53 10 kΩ holds it high and C15/C18 10 nF set the reset delay. BOOT1 shorts `IO0` to ground;
R47 10 kΩ holds it high and C14 10 nF filters the line.

**Auto-reset.** Q11 and Q12 SS8050 let a host on J12 reset the chip and enter the bootloader:

| Transistor | Base | Emitter | Collector | Action |
|---|---|---|---|---|
| Q11 | `CH_DTR` via R38 10 kΩ | `CH_RTS` | `EN_PIN_ESP32` | DTR high, RTS low → EN low |
| Q12 | `CH_RTS` via R39 10 kΩ | `CH_DTR` | `IO0` | RTS high, DTR low → IO0 low |

## 9.3 Test Points

The test points are 1.0 × 1.0 mm SMD pads on `F.Cu`.

| Ref | Net | Silk | Use |
|---|---|---|---|
| TP2 | `VIN_3V3_BUCK` | — | ORed input to U26 from `FTDI_PWR`, `VBUS` or `VSYS` |
| TP3 | `Battery_IN` | `+12V` | Pack positive at U13 input 2, after SW2 |
| TP4 | `GND` | — | Ground reference |
| TP5 | `GND` | `GND` | Ground reference |
| TP6 | `GND` | `GND` | Ground reference |
| TP7 | `VBUS` | — | USB-C input, before D21 |
| TP8 | `VSYS` | `VSYS` | U13 output |
| TP9 | `+15V` | `15v` | U8 output |
| TP13 | `DBG_TXD` | — | Modem debug UART transmit, 1.8 V |
| TP16 | `+3.3V` | `+3.3V` | Digital rail |
| TP24 | `DBG_RXD` | — | Modem debug UART receive, 1.8 V |
| TP25 | `VDD_EXT` | `VDD_EXT` | Modem 1.8 V reference output |
| TP26 | `+3V8` | `VBATT_RF` | Modem RF supply |
| TP27 | `+3V8` | `VBATT_BB` | Modem baseband supply |
| TP30 | `RESET_N` | `RST` | Modem reset, active low |
| TP31 | `+3V8` | `3.8V` | Modem supply |
| TP32 | `Net-(U21A-~{PWRKEY})` | `PWRKEY` | Modem power key, held low by R12 |

TP26, TP27 and TP31 are on the same `+3V8` net, placed next to the modem's `VBAT_RF` and `VBAT_BB`
pins.

---

# 10. Electrical Characteristics

The figures in this section are operating windows and design estimates derived from datasheet
limits, resistor values and converter ratings.

## 10.1 Supply

| Node or rail | Min | Typ | Max | Notes |
|---|---|---|---|---|
| J13 AC input | 85 VAC | 220 VAC | 264 VAC | 47–63 Hz; U8 IRM-60-15 input window |
| `+15V` | 14.6 V | 15.0 V | 15.4 V | U8 IRM-60-15, 4 A / 60 W, ±2.5 % |
| `VSYS`, AC selected | — | ≈14.6 V | — | U13 output |
| `VSYS`, pack selected | 9.0 V | 11.1 V | 12.6 V | U13 output, `Battery_IN` |
| `+12V_BAT_main` | 9.0 V | 11.1 V | 12.6 V | U18 BMS output before SW2 |
| `Battery_IN` | 9.0 V | 11.1 V | 12.6 V | SW2 output, U13 input 2 |
| `VIN_3V3_BUCK`, AC | — | ≈14.6 V | — | `VSYS` through D22 |
| `VIN_3V3_BUCK`, pack | — | ≈10.8 V | — | `Battery_IN` through D22 |
| `VIN_3V3_BUCK`, USB or FTDI | 4.45 V | 4.70 V | 4.95 V | 5 V service input through D20 or D21 |
| `VBUS` | 4.75 V | 5.00 V | 5.25 V | J11 before D21 |
| `FTDI_PWR` | 4.75 V | 5.00 V | 5.25 V | J12 pin 4 before D20 |
| `+5V` | 4.90 V | 4.995 V | 5.09 V | U27 TPS629210, ≈±2 %, 1 A |
| `+3.3V` | 3.24 V | 3.31 V | 3.38 V | U26 TPS629210, ≈±2 %, 1 A |
| `+3V8` | 3.72 V | 3.80 V | 3.88 V | U19 TPS54540B, ≈±2 %, 5 A |
| `VDD_EXT` | — | 1.8 V | — | U21 output |
| `Battery_Level` | 2.25 V | 2.78 V | 3.15 V | R59 30 kΩ / R60 10 kΩ, ratio 0.25 |
| `VIN_STATE` | 0 V | — | 3.3 V | U13 ST, R81 10 kΩ pull-up; low = pack |
| `Voltage_Presence` | 0 V | — | 3.3 V | U2 MID400 output; low = AC present |

The pack is a 3S Li-ion stack: 9.0 V empty, 11.1 V nominal and 12.6 V full. `VSYS` follows the
selected input less the U13 switch resistance. `VIN_3V3_BUCK` values are approximate, as diode drops
vary with current and temperature; all are within U26's input range.

## 10.2 Current

| Load or state | Typical | Peak | Basis |
|---|---|---|---|
| Off state, SW2 closed, 12.6 V | 0.59 mA | — | U13 and `Battery_Level` dividers |
| Off state, SW2 closed, 9.0 V | 0.42 mA | — | Same dividers at the lower pack voltage |
| K1–K8 coils, each | 79.4 mA | 79.4 mA | G5LE-1 5 V coil, 63 Ω |
| K1–K8 coils, all | 635 mA | 635 mA | Eight coils |
| U5, U10, U11, U14, U15, U16, U22, U23 ACS724 | 10 mA each | 14 mA each | Datasheet quiescent |
| U4, U9 ADS1115 | 0.15 mA each | 0.3 mA each | Datasheet |
| U3 PCA9555 | 0.1 mA | 0.2 mA | Quiescent |
| Relay base drive, all on | 43 mA | 43 mA | 8 × 5.4 mA through 470 Ω |
| U1 ESP32-S3-WROOM-1 | 45 mA | 355 mA | Connected idle; 802.11b TX peak |
| U24 E28-2G4M27SX | 14.5 mA | 580 mA | Receive / transmit burst |
| U21 EG915NEUAP idle | 19.7 mA | — | Quectel datasheet |
| U21 EG915NEUAP LTE data | 594–658 mA | — | Quectel datasheet, band dependent |
| U21 EG915NEUAP transmit burst | — | ≈2 A | Design estimate |
| GNSS bias | 20 mA | 30 mA | Active antenna |
| U2 MID400 input at 220 VAC | ≈4.4 mA RMS | — | R2/R3 24.9 kΩ in series |
| D14 `Net LED` | 0.73 mA | 0.73 mA | `+3V8`, R56 2.2 kΩ, Q4 switch |
| Snubber, each open branch | ≈3 mA | ≈3 mA | 47 nF + 100 Ω at 230 V / 50 Hz |

**Idle, AC present, relays released.** About 80 mA on `+5V`, 80 mA on `+3.3V` and 20 mA on `+3V8`.
This is about 57 mA from `+15V`, or about 4.4 mA at 220 VAC with U8 at 89 %. The idle case assumes
the modem is registered, the LoRa radio is receiving, the GNSS antenna is powered and the ESP32-S3 is
connected.

**All relays energised.** `+5V` rises to about 0.72 A and `+3.3V` gains 43 mA of base drive. The
`+15V` draw is about 0.30 A, or about 23 mA at 220 VAC. On the pack the same load is about 0.35 A at
12.6 V and 0.49 A at 9.0 V.

**Modem burst.** The 2 A `+3V8` burst reflects to about 0.6 A on `VSYS` at 15 V and about 1 A at
9.0 V. C47, C48, C92 and C93 (100 µF) on `+3V8`, with C44 47 µF and the 4.7 µF ceramics on `VSYS`,
supply the transient. U19 dissipates about 0.35 W at 0.6 A output and about 1.2–1.3 W during the full
burst, at approximately 86 % efficiency.

**Current sensing.** U5 and the seven branch sensors are ACS724LCTR-30AB parts in series with their
paths: 66 mV/A, ±30 A range, 2.5 V at zero current. On the ADS1115 at ±6.144 V, one code is 2.84 mA
and zero current is near code 13,333.

**Contact rating.** The G5LE-1 contact is rated 10 A at 250 VAC for general use, per branch and for
the K1 total.

## 10.3 Operating Environment

| Parameter | Value | Basis |
|---|---|---|
| Modem operating temperature | −35 °C to +75 °C | EG915N datasheet |
| Modem extended operating | −40 °C to +85 °C | EG915N datasheet |
| ESP32-S3 module operating | −40 °C to +85 °C | Espressif datasheet |
| LoRa module operating | −40 °C to +85 °C | E28 datasheet |
| AC module U8 | −30 °C to +70 °C, derated | IRM-60 datasheet |
| AC presence sensor U2 | 0 °C to +70 °C | MID400 datasheet |
| Service switches S3, S4 | −20 °C to +70 °C | EG1218 datasheet |
| Relays K1–K8 | −25 °C to +85 °C, 35–85 % RH | G5LE datasheet |
| Board operating window | 0 °C to +70 °C | Intersection of the fitted parts |
| Ingress protection | IP65 | Provided by the enclosure |

The board's operating window is 0 °C to +70 °C, set by U2 MID400 at both ends and by the EG1218
switches and the derated IRM-60-15 at the upper end. The pack's temperature window is set by the
cell datasheet. With all eight relays energised, the coils dissipate about 3.2 W.

---

# 11. Mechanical and Layout

## 11.1 Outline and Mounting

| Item | Value |
|---|---|
| Board outline | 179.535 mm × 204.826 mm |
| Board thickness | 1.6062 mm including mask |
| Corners | Square |
| Mounting holes | H1–H4, 3.2 mm drill, 6.4 mm pad, M3, `GND` |
| Hole centres | H1 (251.120, 54.535), H2 (85.745, 53.632), H3 (256.170, 249.405), H4 (85.545, 249.490) mm |
| Hole spacing | H1–H2 165.38 mm, H2–H4 195.86 mm, H3–H4 170.63 mm, H1–H3 194.94 mm |
| Stitching ring | Eight 0.8 mm pads with 0.5 mm drills on a 2.4 mm radius |

The outline is a single rectangle from x = 81.320 mm to 260.855 mm and y = 49.344 mm to 254.170 mm
in board coordinates.

| Hole | Position | From side edge | From top / bottom |
|---|---|---|---|
| H1 | Top right | 9.74 mm from right | 5.19 mm from top |
| H2 | Top left | 4.43 mm from left | 4.29 mm from top |
| H3 | Bottom right | 4.69 mm from right | 4.77 mm from bottom |
| H4 | Bottom left | 4.23 mm from left | 4.68 mm from bottom |

Each hole uses the `MountingHole_3.2mm_M3_Pad_Via` footprint: a 6.4 mm plated pad around a 3.2 mm
drill, plus eight 0.8 mm stitching pads. All pads are on `GND`, so the mounting hardware bonds to the
ground plane.

## 11.2 Stackup

| Layer | Function | Thickness |
|---|---|---|
| F.Cu | Signal, local pours and RF launches | 0.035 mm |
| Prepreg | FR4, εr 4.5 | 0.2104 mm |
| In1.Cu | Solid ground plane | 0.0152 mm |
| Core | FR4 | 1.065 mm |
| In2.Cu | `+5V` pour lower, `+3.3V` pour upper | 0.0152 mm |
| Prepreg | FR4 | 0.2104 mm |
| B.Cu | Signal and ground pour | 0.035 mm |
| **Total** | **1.6 mm nominal** | **1.5862 mm copper and dielectric** |

The finished thickness is 1.6062 mm including a 0.01 mm solder mask on each side. In1 is a
continuous ground plane. In2 carries the `+5V` pour in the lower area and the `+3.3V` pour in the
upper area. The 3.8 V rail has a local F.Cu pour at the U19 output and is routed to the modem as a
trace. A 50 Ω microstrip on F.Cu over In1 is approximately 0.40 mm wide.

## 11.3 Layout Structure

- **Left edge — AC entry and conversion.** J13 KF45C-9.5 at mid-height, F1 and RV1 above and below
  it, and U8 IRM-60-15 at the lower left.
- **Lower third — relay bank.** K1 G5LE-1 above the K2–K8 row, U5 ACS724 between K1 and the branch
  relays, and the seven branch sensors below the relay row. J14–J20 on the bottom edge.
- **Top edge — controller and service.** U1 ESP32-S3-WROOM-1, J11 USB-C, J12 FTDI, EN1, BOOT1 and
  D14. U1 sits at (174.955, 56.07) with its antenna end over the keepout.
- **Top left — modem.** U21 EG915NEUAP, U12 nano-SIM, U20 TXS0102, and J5 and J6 on the left edge.
- **Centre right — power conversion.** U27 and U26 TPS629210, U19 TPS54540B, U13 TPS2121 and SW2.
  U24 E28 sits above them at the top right.
- **Centre — measurement and control.** U2 MID400, U4 and U9 ADS1115, U25 PCA9306 and U3 PCA9555.
- **Right — pack.** U17 BK-18650-PC6 at mid-height, U18 BMS below it, S3 and S4 at the centre and
  lower centre, and SW2 at the right edge at (257.443, 107.55).
- **Copper pours.** Forty-five F.Cu pours: seven terminal pours, seven relay-contact node pours, two
  relay-feed pours, three rail pours (`+5V`, `+3.3V`, `+3V8`), two switch pours (`/SW11`, `/SW22`),
  `Net-(D13-K)` and 23 local RF pours.

## 11.4 Board Statistics

| Metric | Value |
|---|---|
| Footprints | 283 (270 components + 4 mounting holes + 9 logo or drawing items) |
| Pads | 999 |
| Nets | 295 |
| Tracks | 1,964 plus 48 arcs |
| Vias | 388, all 0.8/0.4 mm |
| Copper zones | 49 board-level zones (45 F.Cu, 1 B.Cu, 1 In1.Cu, 2 In2.Cu) plus 3 footprint keepouts |
| Board text | 19 text items |
| Silkscreen | `Pivot Control Board V1` |

---

# 12. External Pivot-System Integration

This section describes the board's interface to the pivot's control cabinet. The assignment of each
branch output to a cabinet function is made at installation.

## 12.1 Interfaces Provided by the Board

| Interface | Board side | Property |
|---|---|---|
| AC supply | J13 KF45C-9.5, ·2 `L`, ·1 `NN` | 85–264 VAC, 47–63 Hz, fused by F1 |
| Master gate | K1 G5LE-1 in the `L` feed | Normally open contact in series with all branch feeds |
| Branch outputs | K2–K8 G5LE-1, J14–J20 ·1 | Seven switched line outputs, 10 A 250 VAC contact rating each |
| Neutral return | J14–J20 ·2 `NN` | Common neutral for all seven branch outputs |
| AC presence | U2 MID400 → GPIO16 `Voltage_Presence` | Logic low when AC is present |
| Total current | U5 ACS724 → `/ADC0` | ±30 A, 66 mV/A, 2.5 V at zero |
| Branch current | U10, U11, U14, U15, U16, U22, U23 ACS724 → `/ADC1`–`/ADC7` | ±30 A, 66 mV/A, 2.5 V at zero |
| Radio | U21 LTE, U24 E28-2G4M27SX, U1 ESP32-S3 | LTE Cat 1; 2.4 GHz LoRa; Wi-Fi / BLE |
| Enclosure | IP65 box near the pivot centre | Board 179.535 × 204.826 mm, four M3 holes |

The board switches the line side of each branch. The external load or contactor coil connects
between pin 1 and pin 2 of its terminal, and the neutral return is common to all seven branches. K1
gates the line feed shared by the branch relays, so the branch terminals are live only when K1 is
closed. `Voltage_Presence` reports AC presence at J13, and the ACS724 sensors report the current in
each branch's line path.

## 12.2 Terminal Map

| Terminal | Type | Pin 1 | Pin 2 | Cabinet function |
|---|---|---|---|---|
| J13 | KF45C-9.5 | `NN` | `L` | AC control feed |
| J14 | KF45C-9.5 | `TB1` | `NN` | Branch 1 — assigned at installation |
| J15 | KF45C-9.5 | `TB2` | `NN` | Branch 2 — assigned at installation |
| J16 | KF45C-9.5 | `TB3` | `NN` | Branch 3 — assigned at installation |
| J17 | KF45C-9.5 | `TB4` | `NN` | Branch 4 — assigned at installation |
| J18 | KF45C-9.5 | `TB5` | `NN` | Branch 5 — assigned at installation |
| J19 | KF45C-9.5 | `TB6` | `NN` | Branch 6 — assigned at installation |
| J20 | KF45C-9.5 | `TB7` | `NN` | Branch 7 — assigned at installation |

The branch terminals sit on about a 23.5 mm pitch with 3.5 mm pads and 2.0 mm drills. J5, J6, J11
and J12 are antenna, console and service connectors.

---

# 13. References

| Component | Datasheet |
|---|---|
| ESP32-S3-WROOM-1 | https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf |
| ESP32-S3 Technical Reference Manual | https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf |
| EG915N Series Hardware Design | https://www.quectel.com/content/uploads/2024/02/Quectel_EG915N_Series_Hardware_Design_V1.2.pdf |
| E28-2G4M27SX | https://voltiq.ru/datasheets/ebyte/E28-2G4M27SX.pdf |
| Omron G5LE-1 | https://omronfs.omron.com/en_US/ecb/products/pdf/en-g5le.pdf |
| Mean Well IRM-60-15 | https://www.meanwell.com/Upload/PDF/IRM-60/IRM-60-spec.pdf |
| TPS2121 | https://www.ti.com/lit/ds/symlink/tps2121.pdf |
| TPS54540B | https://www.ti.com/lit/ds/symlink/tps54540b.pdf |
| TPS629210 | https://www.ti.com/lit/ds/symlink/tps629210.pdf |
| PCA9555 | https://www.nxp.com/docs/en/data-sheet/PCA9555.pdf |
| PCA9306 | https://www.ti.com/lit/ds/symlink/pca9306.pdf |
| TXS0102 | https://www.ti.com/lit/ds/symlink/txs0102.pdf |
| ADS1115 | https://www.ti.com/lit/ds/symlink/ads1115.pdf |
| MID400 | https://www.onsemi.com/download/data-sheet/pdf/mid400-d.pdf |
| ACS724 | https://www.allegromicro.com/-/media/files/datasheets/acs724-datasheet.pdf |
| USBLC6-2P6 | https://www.st.com/resource/en/datasheet/usblc6-2.pdf |
| TPD4E05U06 | https://www.ti.com/lit/ds/symlink/tpd4e05u06.pdf |
| Littelfuse PESD0402-140 | https://www.littelfuse.com/products/overvoltage-protection/polymer-esd-suppressors/pesd-protection-device/pesd/pesd0402-140 |
| 1N5819WS | https://semiware.com/uploads/datasheet/1N5819WS.pdf |
| Amphenol RF 901-144 | https://www.amphenolrf.com/en-us/part/901-144/3962/ |
| E-Switch EG1218 | https://configured-product-images.s3.amazonaws.com/2D/specs/EG1218.pdf |
| E-Switch 200MSP1T2B4M2QE | https://configured-product-images.s3.amazonaws.com/2D/specs/200MSP1T2B4M2QE.pdf |

---

*End of document.*
