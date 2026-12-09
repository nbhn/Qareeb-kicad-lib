# Q-Farming Node ESP — Technical Documentation

**Board:** Node ESP V1.2
**Company:** Qareeb (Algeria)
**Project:** Q-Farming
**Document revision:** 1.2 (1.0 = as-designed analysis; 1.1 = prototype rework recorded; 1.2 = rework folded into the artwork on 9 Dec 2026, see §6.3)
**Scope:** Schematic + PCB of the Node ESP board only (Gateway, Node RTC, Weather Station, Pivot Control System are out of scope)

---

## Document Control

| Item | Value |
|---|---|
| Design files | `Node ESP V1.2.kicad_sch`, `Node ESP V1.2.kicad_pcb` |
| KiCad version | 10.0.1 |
| Copper layers | 4 |
| Board outline | 145.57 mm × 138.71 mm |
| Netlist components | 228 (226 fitted + D4 and R56, both `dnp`, no footprint placed) |
| Board footprints | 229 (226 components + 3 logo/drawing footprints) |
| Nets | 229 |
| Tracks | 1,829 (+46 arcs) |
| Vias | 399 |
| Copper zones | 16 |
| Silkscreen | `Qfarm - Node Board V2.` / `Designed in Algeria` |
| Title block | Not populated in the PCB or schematic (no revision, date, or company fields) |

> **Note:** the silkscreen says "Node Board **V2.**" while the design files are revision **V1.2**. This is cosmetic but should be reconciled before a production run.

> **⚠️ Board status — the rework is now in the artwork.** The KiCad schematic and layout were updated on 9 Dec 2026, so the V1.2 files in this folder carry the three corrections that were originally made by hand: `Battery_Level` moved from IO47 to **IO2** (ADC1_CH1), the LoRa SPI data pair was untangled at the module, and `ESP_to_SENSOR1` moved from IO2 to **IO47**. The hand-wired prototype differs in exactly one pin — its sensor-enable wire runs to **IO46**, not IO47:
>
> | Signal | V1.2 files (9 Dec 2026) | Hand-reworked prototype | Finding |
> |---|---|---|---|
> | LoRa SPI data pair | U1 pin 3 → IO13, pin 4 → IO11 | same (swapped at the module end) | H-2 |
> | `Battery_Level` | **IO2** (pin 38, ADC1_CH1) | same | H-3 |
> | `ESP_to_SENSOR1` | **IO47** (pin 24) | **IO46** (pin 16) | H-3 |
>
> Everything below describes the **artwork** as it now stands. Firmware for the current prototype must drive **IO46** for the sensor enable; the next fabricated board uses **IO47**. The consolidated delta is in §6.3.

---

# 1. Hardware Overview

The Node ESP is a battery-powered agricultural telemetry node. It combines four radios/links on a single board:

1. **LTE Cat 1 bis** (Quectel EG915U, `EG915NEUAP-N06-SGNSA`) — primary long-range backhaul.
2. **GNSS** (u-blox NEO-M9N) — position and time.
3. **2.4 GHz LoRa** (Ebyte E28-2G4M27SX, SX1281, 27 dBm) — local telemetry / mesh link.
4. **RS-485** (MAX3485) — wired sensor bus.

The defining architectural feature is a **hardware power domain split**:

- A **TPS629210 (U12)** produces `+3.3V_ESP`, which is **always on** whenever input power is present. It feeds only the ESP32-S3, its reset circuitry, and the sleep-control pull-ups.
- A second **TPS629210 (U10)** produces `+3.3V`, which feeds **every peripheral** and is **gated by the ESP32 itself** through GPIO7.

This lets the ESP32 enter deep sleep while physically removing power from LoRa, GNSS, RS-485, the sensor boost converter, the LTE level shifter, and the GNSS antenna bias — eliminating the leakage that normally dominates sleep current in always-powered designs.

## 1.1 Operational Parameters

| Parameter | Value |
|---|---|
| Battery | 3S 18650 Li-ion (holder U14, BK-18650-PC6), 11.1 V nominal / 12.6 V full |
| Protection | 3S BMS module (U8), 6-pin |
| Main input switch | SW2 (SPDT slide, "ON/OFF") |
| Regulated rails | `+3.3V`, `+3.3V_ESP`, `+3V8`, `VCC_SENSOR1` |
| Bench power | USB-C 5 V and/or FTDI 5 V (diode-OR into `TPS_PWR`) |
| On-board charger | **None** — battery must be charged externally |
| Cellular | LTE Cat 1 bis (EG915U), nano-SIM |
| GNSS | GPS/GLONASS/Galileo/BeiDou, active antenna support |
| Local radio | 2.4 GHz LoRa, up to +27 dBm conducted |
| Wired sensor | RS-485 half-duplex, 120 Ω terminated |
| Firmware interface | UART0 (FTDI header) + native USB-Serial-JTAG (USB-C) |
| Deep-sleep current (est.) | ≈ 330 µA, dominated by the battery divider |

---

# 2. Board and Mechanical

## 2.1 Dimensions and Mounting

| Item | Value |
|---|---|
| Outline | 145.57 mm × 138.71 mm |
| Mounting holes | H1–H4, 3.2 mm plated through, M3 |
| H1 | (174.82, 58.65) mm |
| H2 | (238.82, 58.65) mm |
| H3 | (174.82, 187.34) mm |
| H4 | (238.82, 187.34) mm |
| Hole pattern | 64.00 mm × 128.69 mm |

All four mounting holes are `MountingHole_3.2mm_M3_Pad_Via` — they carry a plated pad and vias, so they can optionally be tied to chassis/GND. The default netlist leaves them unconnected; confirm the intended chassis-bonding strategy.

## 2.2 Layer Stackup

| Layer | Material | Thickness |
|---|---|---|
| F.Silkscreen | — | — |
| F.Mask | Solder mask | 0.010 mm |
| **F.Cu** | Copper | 0.035 mm |
| Prepreg | FR4 (εr 4.5, tan δ 0.02) | 0.2104 mm |
| **In1.Cu** | Copper — **solid GND plane** | 0.0152 mm |
| Core | FR4 | 1.065 mm |
| **In2.Cu** | Copper — **`+3.3V` / `TPS_PWR` pours** | 0.0152 mm |
| Prepreg | FR4 | 0.2104 mm |
| **B.Cu** | Copper | 0.035 mm |
| B.Mask | Solder mask | 0.010 mm |
| **Total** | | **1.6062 mm** |

Copper + dielectric = 1.5862 mm; the two 0.010 mm mask layers bring the finished thickness to 1.6062 mm (~1.6 mm nominal, standard 4-layer JLCPCB-style stackup).

**Impedance note:** on this stack, a 50 Ω microstrip on F.Cu over the In1 GND plane is approximately **0.40 mm wide** (Hammerstad estimate with εr 4.5, h 0.2104 mm, t 0.035 mm → 49.9 Ω). Confirm with the fabricator's actual prepreg before committing to impedance-controlled RF routing. The design does not declare an impedance-controlled stackup; RF stubs are kept short.

## 2.3 Copper Zones

16 filled zones are present, including dedicated pours for:

| Zone | Layer | Purpose |
|---|---|---|
| `+3.3V_ESP` | F.Cu | ESP supply, high-current local pour |
| `+3.3V` | F.Cu | Peripheral rail |
| `TPS_PWR` | F.Cu (×2) | Pre-regulator bus |
| `+3V8` | F.Cu | LTE supply |
| `VCC_LORA` | F.Cu | LoRa supply |
| `ANT_MAIN`, `ANT_GNSS` | F.Cu | Controlled RF runs |
| `Net-(D14-BOT)` | F.Cu | Boost/buck switch node heat spreading |
| `Net-(J5-In)`, `Net-(J6-In)` | F.Cu | Antenna connector launch |

---

# 3. System Architecture

```
                         ┌─────────────────────────────────────────────┐
                         │              ESP32-S3-WROOM-1 (U13)         │
                         │                                             │
   USB-C J1 ──┬─ D+/D− ──┼─ IO20 / IO19   (native USB-Serial-JTAG)      │
              └─ VBUS ───┼─ (→ D12 → TPS_PWR)                          │
                         │                                             │
   J12 FTDI ──┬─ TX/RX ──┼─ TXD0 / RXD0                               │
              ├─ DTR/RTS ─┼─ Q1/Q2 auto-reset → EN / IO0               │
              └─ 5 V ─────┼─ (→ D5 → TPS_PWR)                          │
                         │                                             │
   U19 EG915U ───────────┼─ IO4/IO5 (UART via U18), IO6 reset,        │
     (LTE Cat 1 bis)     │  IO14 EN_LTE, IO37 STATUS                   │
                         │                                             │
   U4 NEO-M9N ───────────┼─ IO8/IO9 (I2C), IO17 reset, IO18 power      │
     (GNSS)              │                                             │
                         │                                             │
   U1 E28-2G4M27SX ──────┼─ IO10/11/12/13 (SPI), IO38 BUSY,           │
     (2.4 GHz LoRa)      │  IO39 RXEN, IO40 PWR, IO41 NRESET, IO42 TXEN│
                         │                                             │
   U9 MAX3485 ───────────┼─ IO3 DI, IO15 DE/RE, IO16 RO, IO21 PWR     │
     (RS-485 / J4)       │                                             │
                         │                                             │
   S1 wake switch ───────┼─ IO1 (RTC GPIO)                             │
   S2 mode switch ───────┼─ IO7 → /EN_TPS → U10 EN                     │
   Battery divider ──────┼─ IO2 (ADC1_CH1)                              │
                         └─────────────────────────────────────────────┘
```

**Power domains:**

| Domain | Source | Always on? | Loads |
|---|---|---|---|
| `+12V_BAT_main` | BMS (U8) | Yes, whenever the pack is connected | SW2, S3 (BMS bypass) |
| `+12V_BAT` | SW2 | Yes (when SW2 on) | U11, battery divider, D2 |
| `TPS_PWR` | D2 / D12 / D5 diode-OR | Yes | U10, U12, U20 |
| `+3.3V_ESP` | U12 (always enabled) | **Yes** | ESP32-S3, R7, R15, R17, R47, S2 pin 3 |
| `+3.3V` | U10, EN = `/EN_TPS` | **No — gated by IO7** | U6, U15, U16, U18 VCCB, R52, D1 |
| `+3V8` | U20, EN = IO14 | No | EG915U, D16, D13, R3 |
| `VCC_LORA` | U15, EN = IO40 | No | E28-2G4M27SX |
| `VCC_GPS_SW` | U16, EN = IO18 | No | NEO-M9N, I2C pull-ups |
| `VCC_MAX_SW` | U6, EN = IO21 | No | MAX3485, RS-485 bias network |
| `VCC_MT3608` | U11, EN = IO47 | No | MT3608 module |
| `VCC_SENSOR1` | U7 MT3608 | No | J4 pin 1 |
| `VDD_EXT` | EG915U pin 29 (1.8 V) | No | U18 VCCA, SIM, OE divider |
| `VCC_RF` | NEO-M9N pin 9 | No | GNSS active-antenna bias |
| `VBUS` | USB-C | Only when plugged | U2 ESD, D12 |
| `FTDI_PWR` | J12 pin 4 | Only when powered | D5 |
| `V_BCKP` | D6 OR (`+3.3V`, B4 cell) | While either present | NEO-M9N backup |
| `USIM1_VDD` | EG915U pin 43 | No | Nano-SIM |

---

# 4. Power Tree

## 4.1 Battery and Protection

```
   U14  BK-18650-PC6  (3S holder)
    tap 3-  tap 3+   tap 2-  tap 2+   tap 1-  tap 1+
      │       │        │       │        │       │
     /0V  /+4.2V   /+4.2V  /+8.4V   /+8.4V  /+12.6V
      │       │        │       │        │       │
      └───────┴────────┴───────┴────────┴───────┘
                        │
                        ▼
   U8  BMS 3S  ── pin 1 /+12.6V   pin 2 /+8.4V   pin 3 /+4.2V
                  pin 4 /0V       pin 5 − → GND   pin 6 + → +12V_BAT_main
                        │
                        │   S3  (bypass +)  /+12.6V ↔ +12V_BAT_main
                        │   S4  (bypass −)  /0V     ↔ GND
                        ▼
                     SW2  ON/OFF
                        │
                        ▼
                    +12V_BAT
```

- **U14** is a 3-cell 18650 holder with intermediate taps at 4.2 V, 8.4 V, and 12.6 V relative to `/0V`.
- **U8** is a generic 3S BMS board that provides over-charge, over-discharge, over-current, and short-circuit protection.
- **S3** and **S4** are deliberate **BMS bypass** switches. Closing S3 shorts the BMS positive FET path; closing S4 shorts the BMS negative FET path.

> ⚠️ **Safety:** with S3 and/or S4 closed, the battery pack is connected directly to the board with **no protection**. A short on `+12V_BAT` will then be limited only by the cells' internal resistance — a serious fire risk. These switches should be clearly labelled and should only be closed to recover a board whose BMS has latched off. The schematic note [4] still refers to an obsolete "backup plan (J9, J10)"; the actual implementation is S3/S4.

## 4.2 Input Diode-OR (Power Priority)

Three sources are diode-OR'd into `TPS_PWR`:

| Source | Diode | Part | Behaviour |
|---|---|---|---|
| `+12V_BAT` | D2 | SS34 (3 A Schottky) | **Dominant** — battery always wins |
| `VBUS` (USB-C) | D12 | 1N5819WS | Backs up when battery is off/absent |
| `FTDI_PWR` (J12) | D5 | 1N5819WS | Bench/flash power |

Because D2's anode sits at the battery voltage and the other two anodes sit at ~5 V, the **battery always supplies `TPS_PWR` when SW2 is on and the pack is charged**. USB and FTDI only take over when the battery is switched off, depleted, or disconnected. This is intentional: no reverse charging path exists, and there is **no on-board charger**.

**Voltage headroom caveat:** with USB-C only, `TPS_PWR` ≈ 5 V − 0.3 V ≈ **4.6–4.7 V**. The TPS54540B (U20) has a 4.5 V minimum input, and it must regulate `+3V8` at up to ~2 A during LTE transmit bursts. This is a **marginal** operating point — see Finding M-4.

## 4.3 Regulators

### U10 — TPS629210DRLR, `+3.3V` (peripheral rail, gated)

| Parameter | Value |
|---|---|
| Topology | Synchronous buck, 1 A |
| Input | `TPS_PWR` (pin 6) |
| Output | `+3.3V` (VOS pin 3) |
| Inductor | L1, 3.3 µH |
| Feedback | R5 619 kΩ / R6 137 kΩ → **3.31 V** (0.6 V internal ref) |
| Enable | `EN` = `/EN_TPS` |
| MODE | R50 0 Ω to GND → auto PFM/PWM |
| PG | R4 0 Ω to GND (power-good unused) |

The enable pin is pulled down by **R47 10 kΩ**, so the rail is **off by default** whenever `/EN_TPS` is high-Z. This is the core of the deep-sleep design.

### U12 — TPS629210DRLR, `+3.3V_ESP` (ESP rail, always on)

| Parameter | Value |
|---|---|
| Input | `TPS_PWR` (pin 6) |
| Output | `+3.3V_ESP` (VOS pin 3) |
| Inductor | L5, 3.3 µH |
| Feedback | R27 619 kΩ / R28 137 kΩ → **3.31 V** |
| Enable | `EN` tied to `TPS_PWR` — **always on** |
| MODE | R12 0 Ω to GND → auto PFM/PWM |
| PG | Not connected |

U12 powers the ESP32-S3 and nothing else of consequence. Its ~4 µA quiescent current plus the 619 k/137 k feedback divider (≈4.4 µA) set the irreducible sleep floor.

### U20 — TPS54540BDDAR, `+3V8` (LTE rail, switched)

| Parameter | Value |
|---|---|
| Topology | Asynchronous buck, 5 A, integrated switch |
| Input | `TPS_PWR` |
| Output | `+3V8` |
| Inductor | L6, 5.5 µH |
| Catch diode | D14 SS54 (SS34 footprint) |
| Feedback | R64 75 kΩ / R65 20 kΩ → **3.80 V** (0.8 V internal ref) |
| Switching frequency | R59 243 kΩ on RT/CLK |
| Compensation | R60 13 kΩ + C74/C75 |
| Enable | `EN_LTE` = **IO14**, R18 100 kΩ pulldown |
| Soft-start / boot | C on BOOT pin, D14, standard non-synchronous arrangement |

`EN_LTE` is pulled low by R18, so the LTE rail is **off by default** and also turns off automatically in deep sleep when IO14 goes high-Z. This is deliberate and correct.

### U7 — MT3608 Boost Module, `VCC_SENSOR1`

| Parameter | Value |
|---|---|
| Topology | Boost only (step-up) |
| Input | `VCC_MT3608` (from U11 load switch on `+12V_BAT`) |
| Output | `VCC_SENSOR1` → J4 pin 1 |
| Setpoint | **On-module trim pot — not represented in the schematic** |

> ⚠️ **Critical:** a boost converter **cannot regulate below its input voltage**. With a 3S pack, VIN ranges 9.0–12.6 V. The module's setpoint must therefore be **> 12.6 V** for the output to be regulated at all, and the attached sensor must tolerate the full battery voltage when the pack is above the setpoint. The setpoint is not captured in the design files and must be verified and documented on the assembly drawing.

## 4.4 Load Switches (TPS22810)

All four peripheral rails use TPS22810 load switches with a 10 kΩ pulldown on EN, a 1 kΩ quick-output-discharge resistor, and a 10 nF soft-start capacitor.

| Ref | Input | Output | EN signal | Pulldown | QOD | Soft-start |
|---|---|---|---|---|---|---|
| U6 | `+3.3V` | `VCC_MAX_SW` | `ESP_to_MAX` = **IO21** | R2 10 k | R9 1 k | C28 10 nF |
| U11 | `+12V_BAT` | `VCC_MT3608` | `ESP_to_SENSOR1` = **IO47** | R53 10 k | R55 1 k | C9 10 nF |
| U15 | `+3.3V` | `VCC_LORA` | `ESP_to_LORA` = **IO40** | R63 10 k | R68 1 k | C17 10 nF |
| U16 | `+3.3V` | `VCC_GPS_SW` | `ESP_to_GPS` = **IO18** | R10 10 k | R11 1 k | C30 10 nF |

The TPS22810 integrates the pass MOSFET and its gate drive, so each switched rail collapses when its EN pin is released; the 1 kΩ QOD resistor then actively discharges the output. `VCC_MAX_SW`, `VCC_LORA`, and `VCC_GPS_SW` are hard-switched 3.3 V rails, and `VCC_MT3608` switches the 12 V battery feed into the boost module.

Note that U6, U15, and U16 are fed from `+3.3V` — which is itself gated by IO7. They are therefore **doubly switched**: they cannot be on unless `+3.3V` is present *and* their own EN is high.

## 4.5 Bulk Capacitance

| Rail | Bulk | Notes |
|---|---|---|
| `+12V_BAT` | C1 470 µF (electrolytic, THT), C4 1 µF, C25 100 nF | Input reservoir for U11 and the D2 feed |
| `TPS_PWR` | C22 47 µF, C38 47 µF, C69–C72 4.7 µF, C44/C45 4.7 µF, C46/C47 100 nF | Pre-regulator reservoir; ~120 µF total |
| `+3.3V` | C14 220 µF (polarized), C12/C19 22 µF, C16 1 µF, C20/C65/C78 100 nF | Peripheral rail |
| `+3.3V_ESP` | C36 220 µF (polarized), C32/C33 22 µF, C2 10 µF, C3 100 nF | ESP rail — sized for Wi-Fi/BLE TX bursts |
| `+3V8` | C48/C52 100 µF (polarized), C76/C77 100 µF, C49/C53 100 nF, C50/C54 33 pF, C51/C56 10 pF | LTE rail — ~400 µF bulk for 2 A TX bursts |
| `VCC_LORA` | C26 220 µF, C18/C39 10 µF, C62 100 nF | Local LoRa reservoir |
| `VCC_GPS_SW` | C31 10 µF, C27 1 µF, C35 100 nF | GNSS |
| `VCC_MAX_SW` | C29 10 µF, C40 100 nF | RS-485 |
| `VCC_SENSOR1` | C23/C24 47 µF | Sensor output |
| `VCC_MT3608` | C6 10 µF | Boost input |

## 4.6 Battery Monitoring

```
   +12V_BAT ──[ R21 30 kΩ ]──┬──► Battery_Level
                             │
                        [ R26 10 kΩ ]
                             │
                            GND
```

| Board state | `Battery_Level` lands on | Readable by firmware? |
|---|---|---|
| V1.2 files, 9 Dec 2026 (and the hand-reworked prototype) | U13 pin 38 — **IO2 / ADC1_CH1** | Yes — 12-bit ADC, 12 dB attenuation |
| V1.2 files as originally issued | U13 pin 24 — **IO47** | **No** — IO47 has no ADC channel (H-3) |

- Divider ratio: 10/(30+10) = **0.25**
- 12.6 V → **3.15 V**; 9.0 V → 2.25 V
- Continuous divider current: 12.6 V / 40 kΩ = **315 µA**
- Tap source impedance: 30 kΩ ∥ 10 kΩ = **7.5 kΩ** (needs a sample window of a few µs, not the minimum)

This divider is the **single largest sleep-current contributor** on the board (~95 % of the estimated 330 µA total). See Finding M-2.

> ✅ **Current artwork:** the tap goes to **IO2 (ADC1_CH1)**. The pin that used to sit here, `ESP_to_SENSOR1`, moved to **IO47** — which is not a strapping pin, so the sensor enable needs no special treatment at reset. Firmware configures `ADC_CHANNEL_1` with 12 dB attenuation. Note that 3.15 V at a full pack is right at (or slightly above) the ≈ 3.1 V full scale of the 12 dB range, so a freshly charged pack can clip — read it as "> 3.1 V" and, for a real state-of-charge curve, change R21 to 33 kΩ as described in H-3.

> ⚙ **Hand-reworked prototype:** identical divider and identical IO2 tap. The only difference from the artwork is that its sensor-enable wire lands on **IO46** instead of IO47 — see §6.3.

## 4.7 Estimated Power Budget

| State | Load | Current @ 12.6 V |
|---|---|---|
| Deep sleep | Battery divider (315 µA) + U12 IQ (4 µA) + U12 FB divider (4.4 µA) + ESP32-S3 deep sleep (7 µA) | **≈ 330 µA** |
| Idle (all peripherals off) | Deep sleep load + U10 IQ + LED D1 (~1.3 mA) + BMS quiescent (unspecified) | ≈ 2–3 mA + BMS |
| GNSS tracking | + NEO-M9N (~25 mA @ 3.3 V) | ≈ 30 mA |
| LoRa RX | + SX1281 RX (~10 mA) | ≈ 40 mA |
| LoRa TX @ 27 dBm | + ~250 mA peak @ 3.3 V | ≈ 800 mA peak |
| LTE idle (registered) | + EG915U (~25 mA @ 3.8 V) | ≈ 90 mA |
| LTE TX (Cat 1 bis) | + ~500 mA average, 2 A peak | ≈ 1.8 A peak |

A 3S1P 3000 mAh pack (11.1 V nominal) gives a theoretical ~380 days of deep sleep at 330 µA. **This is optimistic** — the BMS board's own quiescent draw is not specified and is frequently 100–500 µA for low-cost 3S modules, which would dominate. It must be measured on the bench.

---

# 5. Deep-Sleep and Wake Control

This is the board's signature feature and deserves a full treatment.

## 5.1 Concept

A conventional ESP32 node keeps every peripheral regulator powered and relies on each peripheral's own sleep mode. In practice this leaks: GNSS backup domains, LoRa crystal oscillators, RS-485 bias networks, and level shifters all draw milliamps. The Node ESP instead **removes power** from the entire peripheral domain.

The ESP32-S3 therefore has two supplies:

| Rail | Regulator | EN source | Behaviour |
|---|---|---|---|
| `+3.3V_ESP` | U12 | tied to `TPS_PWR` | **Always on** while any input power exists |
| `+3.3V` | U10 | `/EN_TPS` | **Off by default**, enabled by the ESP32 |

Because U10's EN pin is pulled down by R47, and because the ESP32's GPIO7 is high-impedance from reset until firmware configures it, **the peripheral rail is off at cold boot**. The firmware must explicitly turn it on.

## 5.2 The Enable Selector — S2

S2 is an **EG1218 SPDT slide switch** with three terminals:

```
                    ┌──────── pin 1  ESP_EN_MAIN  (U13 IO7)
                    │
   /EN_TPS ─────────┤ pin 2  common
                    │
                    └──────── pin 3  +3.3V_ESP
                    
                    + R47 10 kΩ to GND on /EN_TPS
                    + TP14 on /EN_TPS
```

Silkscreen legend: **`TEST | ESP`**

| S2 position | `/EN_TPS` driven by | `+3.3V` | Use |
|---|---|---|---|
| **TEST** (pin 3) | `+3.3V_ESP` (hard tied high) | **Always ON** | Bench debug, bring-up, RF testing |
| **ESP** (pin 1) | IO7 | **ON only when IO7 high** | Field / battery operation |

In the **TEST** position the ESP32 has no control over the peripheral rail — the peripherals stay powered even while the ESP32 itself can still deep-sleep. This is the correct mode for bench work and for measuring rails, but it will flatten the battery in the field.

> **Operational rule:** the board must be shipped and deployed with S2 in the **ESP** position.

## 5.3 The Wake / Arm Switch — S1

S1 is an **EG1215AA slide switch** wired as a level selector, not a momentary pushbutton:

```
                  ┌──────── pin 1 ──[ R19 10 kΩ ]── GND
                  │
   IO1 ───────────┤ pin 2  common  ── EXT_BUTTON ── U13 pin 39
                  │
                  └──────── pin 3 ──[ R17 10 kΩ ]── +3.3V_ESP
```

Silkscreen legend: **`+ | G`**

| S1 position | IO1 level | Meaning |
|---|---|---|
| **+** | HIGH (3.3 V via R17) | Armed / request |
| **G** | LOW (GND via R19) | Idle / disarm |

Key properties:

1. **The level persists.** Unlike a pushbutton, the switch holds its state, so firmware can read IO1 after wake and know *why* it woke.
2. **IO1 is RTC GPIO1**, so it is a valid EXT0/EXT1 wake source from deep sleep.
3. **It draws essentially no current.** R17 and R19 sit in *series* with the switch, and the far end of whichever resistor is selected lands on a high-impedance GPIO input — so there is no DC path in either position. They are current-limiting protection in case firmware ever drives IO1 as an output, not pull resistors. Keep IO1 configured as an input with the internal pulls **disabled**; enabling a pull against the opposite rail would add up to ~60 µA (3.3 V / (45 kΩ + 10 kΩ)).
4. The switch is **break-before-make**, so IO1 floats for a fraction of a millisecond during a transition. This is harmless for a wake source but should be considered if IO1 is ever used as a data input.

## 5.4 State Table

| # | S2 | IO7 | `/EN_TPS` | `+3.3V` | `+3.3V_ESP` | Board state |
|---|---|---|---|---|---|---|
| 1 | TEST | any | HIGH | **ON** | ON | Bench mode, peripherals always powered |
| 2 | ESP | HIGH | HIGH | **ON** | ON | Normal run |
| 3 | ESP | LOW (driven) | LOW | **OFF** | ON | Deep sleep, rail hard-off |
| 4 | ESP | Hi-Z (reset / sleep) | LOW via R47 | **OFF** | ON | Cold boot / sleep |
| 5 | ESP | Hi-Z | LOW | **OFF** | ON | Wake on S1 or RTC timer |
| 6 | — | — | — | — | — | Battery removed and no USB → everything off |

State 4 is the default power-on state: **inserting the battery does not power the peripherals.** This is by design and provides a controlled, firmware-sequenced power-up.

## 5.5 Power-Down Sequence (Entering Sleep)

Firmware must tear down in the right order. Cutting a rail while a peripheral is still driving an ESP input — or while an ESP output is still driving a peripheral that has lost power — can back-power either side through its ESD diodes. The sequence below assumes S2 is in the **ESP** position; in **TEST** the peripheral rail cannot be turned off at all.

```c
/* 1. GNSS: drop the I2C pull-ups before the rail dies ----------------- */
/*    R24/R25 10 kΩ terminate on VCC_GPS_SW, so an internal pull-up     */
/*    would leak into the dead rail in sleep (~60 µA per line).         */
gpio_config_t i2c = { .pin_bit_mask = BIT64(IO8) | BIT64(IO9),
                      .mode = GPIO_MODE_INPUT,
                      .pull_down_en = 0, .pull_up_en = 0 };
gpio_config(&i2c);

gnss_disable();                     /* NEO-M9N → backup mode, then:     */
gpio_set_level(IO18, 0);            /*   VCC_GPS_SW off                 */

/* 2. LoRa ------------------------------------------------------------- */
lora_sleep();                       /* SX1281 → sleep, then:            */
gpio_set_level(IO40, 0);            /*   VCC_LORA off                   */

/* 3. LTE: orderly power-down before removing 3V8 ---------------------- */
lte_send("AT+QPOWD=1\r\n");
vTaskDelay(pdMS_TO_TICKS(2000));    /* wait for module to shut down     */
gpio_set_level(IO14, 0);            /*   +3V8 off (also default-off)    */

/* 4. RS-485: tri-state the driver before its rail collapses ----------- */
gpio_set_level(IO15, 0);            /* DE/RE low = receive, not driving */
gpio_config_t di = { .pin_bit_mask = BIT64(IO3), .mode = GPIO_MODE_INPUT,
                     .pull_down_en = 0, .pull_up_en = 0 };
gpio_config(&di);                   /* DI1 high-Z                       */
gpio_set_level(IO21, 0);            /* VCC_MAX_SW off                   */

/* 5. Park every other ESP output driving a peripheral ---------------- */
/*    Inputs are safe; only outputs can back-power through ESD diodes.  */
gpio_set_level(IO47, 0);            /* ESP_to_SENSOR1 (IO46 on prototype)*/
gpio_set_level(IO6,  0);            /* LTE_RESET                        */
gpio_set_level(IO17, 0);            /* RESET_GPS                        */
gpio_set_level(IO41, 0);            /* RESET_LORA                       */
gpio_set_level(IO39, 0);            /* RXEN                             */
gpio_set_level(IO42, 0);            /* TXEN                             */

/* 6. Release the UART TX pad, then drop the peripheral rail ----------- */
uart_driver_delete(UART_NUM_1);     /* frees the driver ...             */
gpio_config_t tx = { .pin_bit_mask = BIT64(IO4), .mode = GPIO_MODE_INPUT,
                     .pull_down_en = 0, .pull_up_en = 0 };
gpio_config(&tx);                   /* ... but the pad idles HIGH: force Hi-Z */
gpio_set_level(IO7, 0);             /* U10 off; +3.3V and U18 VCCB fall  */

/* 7. Latch the pin states through deep sleep -------------------------- */
/*    Deep-sleep hold freezes the digital pads at their current levels. */
gpio_set_level(IO7, 0);   gpio_hold_en(IO7);    /* keep U10 disabled    */
gpio_set_level(IO14, 0);  gpio_hold_en(IO14);
gpio_deep_sleep_hold_en();

/* 8. Let the main rail discharge -------------------------------------- */
vTaskDelay(pdMS_TO_TICKS(5));

/* 9. Arm the wake source ---------------------------------------------- */
/*    Policy: any toggle of S1 wakes the node (arm the edge opposite to
      the level it is resting at). Firmware then reads IO1 after boot to
      learn the new position. For "+ only" semantics, arm ANY_HIGH and
      refuse to sleep while IO1 is already high. */
int level = gpio_get_level(IO1);    /* current S1 position             */
esp_sleep_enable_ext1_wakeup_io(BIT64(IO1),
                                level ? ESP_EXT1_WAKEUP_ANY_LOW
                                      : ESP_EXT1_WAKEUP_ANY_HIGH);
esp_sleep_enable_timer_wakeup(60ULL * 60 * 1000000);   /* 1 h fallback */

esp_deep_sleep_start();
```

### Why the pin releases matter

- **IO3 (`DI1`)** is an output into the MAX3485 driver. Left high when `VCC_MAX_SW` collapses, it back-powers the transceiver through its input ESD diode. Reconfiguring it as a floating input removes the path; DE/RE is already low, so a floating DI cannot key the bus.
- **IO4 (`LTE_TX`)** is the UART1 TX pad, and a UART TX pad idles **high**. `uart_driver_delete()` frees the driver but does not reliably detach the pad — it can remain driven high. That would feed current into U18's B1 input and back-power `+3.3V` (U18 VCCB) after U10 is disabled. The explicit `gpio_config()` as an input is therefore required, not optional.
- **IO8/IO9 (`SDA_GPS`/`SCL_GPS`)** have 10 kΩ pull-ups (R24/R25) to the *switched* `VCC_GPS_SW`, not to `+3.3V`. Any internal pull-up left enabled holds the line at 3.3 V and leaks through the external resistor into the dead GNSS rail, up to ~60 µA per line.

The enable nets are independently safe: **R2, R10, R53, R63, and R18** (10 kΩ, 10 kΩ, 10 kΩ, 10 kΩ, 100 kΩ) pull every load-switch EN and U20's EN low. Even if firmware crashes before this sequence runs, all peripheral rails stay off once the ESP pads go Hi-Z — which is exactly what R47 does for `+3.3V` itself.

## 5.6 Power-Up Sequence (Waking)

On wake, the ESP32-S3 reboots into `app_main()` with **only `+3.3V_ESP` powered**. Every peripheral rail is off: R47 holds U10 disabled, and **R2, R10, R53, R63, and R18** pull all four load-switch enables and U20's EN low. U11 is the one switch fed from the always-live `+12V_BAT`, and it too is held off by R53 until IO47 is driven high (IO46 on the hand-reworked prototype; see §6.3).

```c
void app_main(void)
{
    esp_sleep_wakeup_cause_t why = esp_sleep_get_wakeup_cause();

    /* IO7 is Hi-Z after reset; R47 holds U10 off.
       Release the deep-sleep hold, then configure the pad as an output
       LOW *before* deciding to enable the rail. */
    gpio_deep_sleep_hold_dis();
    gpio_hold_dis(IO7);
    gpio_config_t o = { .pin_bit_mask = BIT64(IO7), .mode = GPIO_MODE_OUTPUT,
                        .pull_down_en = 0, .pull_up_en = 0 };
    gpio_config(&o);
    gpio_set_level(IO7, 0);

    if (why == ESP_SLEEP_WAKEUP_EXT1) {
        bool armed = gpio_get_level(IO1);        /* read S1 position */
        /* ... decide whether to run a full cycle ... */
    }

    /* Bring the peripheral rail up and wait for it to settle. */
    gpio_set_level(IO7, 1);
    vTaskDelay(pdMS_TO_TICKS(10));   /* soft-start + 220 µF bulk (C14) */

    /* Now, and only now, enable individual peripherals. */
    gpio_set_level(IO21, 1);         /* RS-485          */
    gpio_set_level(IO18, 1);         /* GNSS            */
    gpio_set_level(IO40, 1);         /* LoRa            */
    gpio_set_level(IO47, 1);         /* sensor boost (IO46 on prototype)*/
    gpio_set_level(IO14, 1);         /* LTE 3V8         */

    /* ... application work ... */
}
```

**Important:** a 10 ms delay is adequate for the TPS629210 soft-start plus the 220 µF bulk capacitor on `+3.3V`. If the GNSS or LTE module misbehaves at first contact, increase to 50 ms. A more robust implementation would monitor a power-good signal — but note that U10's PG pin is tied to GND through R4 (0 Ω), so **PG is not available** on this revision (see Finding L-1).

## 5.7 Wake Sources

| Source | Pin | Mechanism | Notes |
|---|---|---|---|
| Wake switch S1 | IO1 (RTC GPIO1) | EXT1, level-triggered | Preferred; level readable after boot |
| RTC timer | internal | `esp_sleep_enable_timer_wakeup()` | **No 32.768 kHz crystal fitted** → uses the internal RC32K oscillator, ±5 % over temperature |
| USB insertion | — | Not wired to wake | USB asserts no ESP wake or reset pin, so a sleeping node stays asleep when USB is plugged in. With the battery removed, the EN RC (R7/C5/C10) still produces a power-on reset when `TPS_PWR` appears, so the board boots. |
| BOOT1 / EN1 | — | Manual reset | Always available |

> **No 32.768 kHz crystal:** the design does not include an external RTC crystal. The ESP32-S3 uses its internal RC32K oscillator, which drifts by several percent over temperature. For a node that wakes on a schedule, this means the wake interval is only approximate. If accurate timekeeping matters, either fit a 32.768 kHz crystal — which on the S3 needs the `XTAL_32K_P/N` pins (GPIO15/GPIO16), both already used here for RS-485 — or discipline from GNSS. Note that the GNSS PPS output is **not routed** (see Finding L-3).

## 5.8 Sleep Current Breakdown

| Contributor | Current | Share |
|---|---|---|
| Battery divider R21/R26 | 315 µA | ~95 % |
| S1 wake switch (R17/R19) | 0 µA — series into a high-Z input | — |
| U12 quiescent | ~4 µA | ~1 % |
| U12 feedback divider | 4.4 µA | ~1 % |
| ESP32-S3 deep sleep | ~7 µA | ~2 % |
| **Total (S2 = ESP)** | **≈ 330 µA** | |

All switched rails are genuinely off in this state. R2, R10, R53, and R63 hold the four TPS22810 enables low, and R18 holds U20's EN low. U11 is the only load switch whose input is the always-live `+12V_BAT`, but its EN is held low by R53; U7 is fed from U11's output (`VCC_MT3608`), so it is unpowered too. Nothing downstream can leak into the battery.

At 330 µA a 3S1P 3000 mAh pack (11.1 V nominal) lasts **≈ 380 days**. One change would transform this:

- Gate the battery divider with a small P-channel MOSFET driven by a GPIO, so it only draws current while a measurement is taken. Alternatively raise R21/R26 to 1 MΩ/330 kΩ (9.5 µA), but then the source impedance becomes 250 kΩ and the ADC needs a long sample window or an external buffer.

That would bring sleep current to **≈ 15 µA**, i.e. over 20 years — at which point the BMS quiescent draw dominates. It is not applied in V1.2.

---

# 6. ESP32-S3 Pin Map (U13, ESP32-S3-WROOM-1)

All 41 module pins, with the net each connects to and its function in this design. These are the nets in the 9 Dec 2026 schematic; the one signal that still differs on the hand-reworked prototype (sensor enable, so pins 16 and 24) is marked **⚙**.

| Pin | Module pin | Net | Function | Notes |
|---|---|---|---|---|
| 1 | GND | GND | Ground | |
| 2 | 3V3 | `+3.3V_ESP` | Supply | Always-on rail |
| 3 | EN | `EN_PIN_ESP32` | Chip enable | R7 10 kΩ pull-up, C5 10 nF, C10 10 nF, Q1 open-collector, EN1 button |
| 4 | IO4 | `LTE_TX` | UART1 TX → LTE RX | Via U18 level shifter |
| 5 | IO5 | `LTE_RX` | UART1 RX ← LTE TX | Via U18 level shifter |
| 6 | IO6 | `LTE_RESET` | LTE reset drive | Active-high drive → Q3 → `RESET_N` |
| 7 | IO7 | `ESP_EN_MAIN` | **Peripheral rail enable** | → S2 pin 1 → `/EN_TPS` → U10 EN |
| 8 | IO15 | `DE1` | RS-485 DE / RE | Active high = transmit |
| 9 | IO16 | `RO1` | RS-485 receiver output | |
| 10 | IO17 | `RESET_GPS` | GNSS reset | Active low to NEO-M9N |
| 11 | IO18 | `ESP_to_GPS` | GNSS rail enable | U16 EN |
| 12 | IO8 | `SDA_GPS` | I2C SDA | R24 10 kΩ pull-up to `VCC_GPS_SW` |
| 13 | IO19 | `N` | USB D− | Native USB-Serial-JTAG |
| 14 | IO20 | `P` | USB D+ | Native USB-Serial-JTAG |
| 15 | IO3 | `DI1` | RS-485 driver input | **Strapping pin** (JTAG source) |
| 16 | IO46 | — | Unused (marked *no-connect*) | **Strapping pin**, sampled at reset — keep it low. ⚙ The hand-reworked prototype instead drives `ESP_to_SENSOR1` → U11 EN from here, held low through boot by R53 |
| 17 | IO9 | `SCL_GPS` | I2C SCL | R25 10 kΩ pull-up to `VCC_GPS_SW` |
| 18 | IO10 | `NSS_LORA` | LoRa SPI CS | |
| 19 | IO11 | `MOSI_LORA` | LoRa SPI data → module `MOSI_RX` | Master **MOSI output**; default SPI2 mapping restored in the 9 Dec 2026 edit — see H-2 |
| 20 | IO12 | `SCK_LORA` | LoRa SPI clock | |
| 21 | IO13 | `MISO_LORA` | LoRa SPI data ← module `MISO_TX` | Master **MISO input**; default SPI2 mapping restored in the 9 Dec 2026 edit — see H-2 |
| 22 | IO14 | `EN_LTE` | LTE 3.8 V enable | R18 100 kΩ pulldown → default off |
| 23 | IO21 | `ESP_to_MAX` | RS-485 rail enable | U6 EN |
| 24 | IO47 | `ESP_to_SENSOR1` | Sensor boost enable → U11 EN | R53 10 kΩ pulldown; **not** a strapping pin. ⚙ The hand-reworked prototype drives this from IO46 instead |
| 25 | IO48 | `DIO1` | LoRa DIO1 interrupt | |
| 26 | IO45 | — | Unused | **Strapping pin** (`VDD_SPI` select); free, must be low at reset |
| 27 | IO0 | `IO0` | Boot mode | R15 10 kΩ pull-up, C11 10 nF, Q2, BOOT1 button |
| 28 | IO35 | — | Unused | Reserved on octal-PSRAM variants |
| 29 | IO36 | — | Unused | Reserved on octal-PSRAM variants |
| 30 | IO37 | `STATUS` | LTE status input | **1.8 V logic — see Finding M-1**; reserved on octal-PSRAM variants |
| 31 | IO38 | `BUSY_LORA` | LoRa BUSY input | |
| 32 | IO39 | `RXEN` | LoRa RX enable | |
| 33 | IO40 | `ESP_to_LORA` | LoRa rail enable | U15 EN |
| 34 | IO41 | `RESET_LORA` | LoRa reset | R20 10 kΩ pull-up, C37 0.1 µF |
| 35 | IO42 | `TXEN` | LoRa TX enable | |
| 36 | RXD0 | `RX0` | UART0 RX | From J12 pin 3 (`CH_RTS` circuitry) |
| 37 | TXD0 | `TX0` | UART0 TX | To J12 pin 2 |
| 38 | IO2 | `Battery_Level` | Battery voltage sense | ADC1_CH1; divider tap, 0–3.15 V at 12 dB attenuation (H-3) |
| 39 | IO1 | `EXT_BUTTON` | Wake / arm switch | **RTC GPIO1** — EXT1 wake source |
| 40 | GND | GND | Ground | |
| 41 | GND | GND | Ground | Exposed thermal pad |

## 6.1 Pin Utilisation Summary

| Category | Count |
|---|---|
| GPIO used | 32 (30 on IO0–IO48, plus GPIO43/44 as U0TXD/U0RXD) |
| GPIO free | 4 — artwork: IO35, IO36, IO45, **IO46** (now marked *no-connect*); prototype: IO35, IO36, IO45, **IO47** |
| RTC GPIO used | 22 of 22 (GPIO0–21) — **no spare** |
| ADC-capable GPIO used | All 20 (ADC1 = IO1–IO10, ADC2 = IO11–IO20) |
| ADC-capable GPIO free | **0** |
| Strapping pins | IO0 (boot mode), IO3 (JTAG source), IO45 (`VDD_SPI` select — free, needs its own pulldown if used), IO46 (sampled at reset — free on the artwork, held low on the prototype by R53). **IO47 is not a strapping pin** |

> **This is the most important constraint in the design:** there is **no free ADC-capable pin**. Any future analog sensor requires either an external I2C/SPI ADC or repurposing a digital pin that currently carries a simple output. The H-3 fix does exactly the latter, and it is now **both in the artwork and on the prototype**: the divider sits on IO2 and the sensor enable sits on IO47 (IO46 on the prototype — see §6.3). All four spare pins are digital-only; IO35 and IO36 are unavailable if an octal-PSRAM module is fitted (§6.2).

## 6.2 Module Variant

The design does not specify the ESP32-S3-WROOM-1 ordering code (flash size, PSRAM, antenna option). This matters because:

- **`…R8` / `…R2` variants with octal PSRAM** internally use GPIO35, GPIO36, and **GPIO37**. On this board GPIO37 is `STATUS`, so an octal-PSRAM module would silently conflict.
- `…U` variants use an external antenna connector; `…UE` and `…N` variants differ. The PCB has no U.FL footprint, so a **PCB-antenna (`…N`) or a module with an integrated antenna must be specified**.

**Required action:** lock the exact MPN in the BOM and verify the PSRAM option before ordering.

## 6.3 Pin Changes — Now in the Artwork, One Prototype Deviation

The two high-severity findings that touch the pin map are independent. Both were prototyped by hand first and then drawn into the schematic and layout on **9 Dec 2026**, so the V1.2 files in this folder now carry them.

| Signal | Original V1.2 artwork | 9 Dec 2026 files | Hand-reworked prototype | Finding |
|---|---|---|---|---|
| LoRa SPI data pair | `MISO_TX` → IO11, `MOSI_RX` → IO13 (crossed) | `MISO_TX` → **IO13**, `MOSI_RX` → **IO11** | same | H-2 |
| `Battery_Level` | IO47 (pin 24) | **IO2** (pin 38, ADC1_CH1) | same | H-3 |
| `ESP_to_SENSOR1` | IO2 (pin 38) | **IO47** (pin 24) | **IO46** (pin 16) | H-3 |

**How this was verified** (fresh netlist export plus a parse of the board file, 9 Dec 2026):

- Netlist: `Battery_Level` = {R21/1, R26/2, U13/38}; `ESP_to_SENSOR1` = {R53/2, TP21/1, U11/3, U13/24}; `MISO_LORA` = {U1/3, U13/21}; `MOSI_LORA` = {U1/4, U13/19}.
- Board pads carry the same net names, and every pad on those four nets has copper terminating on it (0.00 mm from the pad centre to the nearest track end) — so the nets were **re-routed**, not just renamed.
- Track count moved 1,861 → **1,829** and vias 401 → **399** (46 arcs), consistent with old routes being deleted and redrawn.
- IO46 (pin 16) now carries an explicit *no-connect* flag: net `unconnected-(U13-IO46-Pad16)`.

**What each change consists of**

1. **LoRa (H-2).** The two SPI data wires are swapped at the *module* end:
   - U1 pin 3 (`MISO_TX`, module output) → **IO13**
   - U1 pin 4 (`MOSI_RX`, module input) → **IO11**
   - U1 pin 5 (`SCK`) → IO12 and pin 6 (`NSS`) → IO10 are unchanged.

   With this wiring the ESP32-S3 SPI2 IO_MUX defaults are correct as-is, so firmware must **not** apply the `mosi_io_num = 13` / `miso_io_num = 11` override from H-2. Net names are now correct from the master's perspective: `MOSI_LORA` is the master output, `MISO_LORA` the master input.
2. **Battery divider (H-3).** The `Battery_Level` tap leaves IO47 and lands on **IO2** (ADC1_CH1). R21/R26 are unchanged (30 kΩ / 10 kΩ), so 12.6 V still gives 3.15 V at the tap.
3. **Sensor enable (H-3).** `ESP_to_SENSOR1` (U11 EN) leaves IO2 and moves to **IO47**. IO47 is **not** a strapping pin, so there is no boot-mode hazard; R53 (10 kΩ to GND) still holds the boost off through reset and until firmware drives the pin high.

**Consequences for the pin budget:** IO47 is now consumed by the sensor enable and **IO46 is free** (digital only), which is the reverse of the original artwork. The number of free ADC-capable pins is still **zero** — the fix moves the divider onto an existing analog pin rather than creating a new one.

> **Firmware must know which board it is on.** The next fabricated board drives the sensor boost from **IO47**. The current hand-reworked prototype drives it from **IO46**. Everything else in this document applies to both.

---

# 7. Interfaces

## 7.1 LTE — Quectel EG915U (U19)

**Part:** `EG915NEUAP-N06-SGNSA` — LTE Cat 1 bis, regional variant. Footprint `XCVR_EG915NEUAP-N06-SGNSA`, 126 pads.

### Supply

| Rail | Pins | Bulk |
|---|---|---|
| `+3V8` | 32, 33 (`VBAT_BB`), 52, 53 (`VBAT_RF`) | C48/C52 100 µF, C76/C77 100 µF, C49/C53 100 nF, C50/C54 33 pF, C51/C56 10 pF |
| `VDD_EXT` | 29 (1.8 V output) | C58 0.1 µF, C68 2.2 µF, D19 ESD |

D16 (SMAJ5.0A) clamps `+3V8` to GND for transient protection.

R3 (10 kΩ) is a permanent bleeder on `+3V8`, drawing 0.38 mA. Its purpose is to ensure the rail collapses quickly when U20 is disabled; it is a deliberate trade-off of 0.38 mA of sleep leakage for a clean power-down. **Note:** this 0.38 mA is *not* in the 330 µA sleep estimate because `+3V8` is off in sleep. It only matters if LTE is left powered while the ESP sleeps — which the firmware must not do.

### UART (via U18 TXS0102DCUR level shifter)

```
   ESP32-S3                U18 TXS0102                EG915U
   IO4  LTE_TX  ── B1 ─────────────── A1 ──  MAIN_RXD (pin 34)
   IO5  LTE_RX  ── B2 ─────────────── A2 ──  MAIN_TXD (pin 35)

   VCCB = +3.3V      VCCA = VDD_EXT (1.8 V)
   OE   = R32 10 kΩ to VDD_EXT / R30 120 kΩ to GND  ≈ 1.66 V
```

The OE divider is a **power-sequencing trick**: OE only rises when `VDD_EXT` is present, so the level shifter is automatically disabled whenever the LTE module is unpowered — no firmware action needed, and no back-powering of the ESP from a dead module.

`MAIN_CTS`, `MAIN_RTS`, `MAIN_DCD`, `MAIN_RI`, `MAIN_DTR` are all unconnected. **Hardware flow control is not available**; the UART must run without RTS/CTS.

### Control signals

| Signal | Module pin | Net | Circuit | Behaviour |
|---|---|---|---|---|
| `PWRKEY` | 15 | `PWRKEY` | R51 220 Ω to GND | **Tied low → auto power-on** when 3.8 V is applied. Cannot be used to power the module down. |
| `RESET` | 17 | `RESET_N` | Q3 BC847 open-collector, R42 4.7 kΩ base, R43 47 kΩ pulldown | IO6 high → Q3 on → `RESET_N` low |
| `STATUS` | 20 | `STATUS` | Direct to IO37 | **1.8 V output** |
| `NET_STATUS` | 21 | `NET_STATUS` | R45 4.7 kΩ → Q4 BC847 → R57 2.2 kΩ → D13 → `+3V8` | Drives "Net LED" |

**`PWRKEY` is permanently low.** The module powers up as soon as `+3V8` appears and cannot be shut down through PWRKEY. The only way to cycle it is to drop `EN_LTE` (IO14) and re-raise it. This is a legitimate simplification for a field node, but it removes the ability to do a clean AT-driven power-down — the firmware should use `AT+QPOWD` *before* dropping the rail.

**`RESET_N` has no external pull-up.** It relies entirely on the module's internal pull-up. Q3's collector is open; when IO6 is low, Q3 is off and `RESET_N` must be pulled high by the module. Verify on the bench — an external 10 kΩ to `+3V8` would be cheap insurance.

### Other pins

| Function | Pins | State |
|---|---|---|
| USB | — | Unconnected |
| PCM / audio | — | Unconnected |
| I2C (module side) | — | Unconnected |
| AUX UART | — | Unconnected |
| `W_DISABLE`, `AP_READY`, `WAKEUP_IN`, `SLEEP_IND` | 1 | Unconnected |
| `PPS_GNSS` | — | Unconnected (module GNSS not used) |
| Second SIM (`USIM2`) | — | Unconnected |
| Debug UART `DBG_TXD` / `DBG_RXD` | 23 / 22 | To TP13 / TP24 with ESD D17 / D18 |

### SIM Interface (U17, nano-SIM, XG6P)

| Signal | Net | Series | ESD |
|---|---|---|---|
| `USIM1_VDD` | Power from module pin 43 | — | C63 100 nF |
| `USIM1_RST` | — | R33 0 Ω | D3 ch. 1 |
| `USIM1_CLK` | — | R40 0 Ω | D3 ch. 2 |
| `USIM1_DATA` | — | R41 0 Ω | D3 ch. 3 |
| `USIM1_IO` | — | — | R31 15 kΩ pull-up to `USIM1_VDD` |

D3 is a **TPD4E05U06** four-channel ESD array; one channel (pin 5) is unused. `USIM1_DET` and `USIM2` are unconnected — **SIM presence cannot be detected in firmware**.

Three 33 pF capacitors (C59, C60, C61) sit on the SIM RST/CLK/DATA lines. ISO/IEC 7816-3 allows a maximum of 50 pF total load on the I/O line; with 33 pF of fixed capacitance plus connector and trace capacitance, the margin is thin. This is more likely to affect CLK edge quality than data. It works in practice on most modules, but is worth noting if the SIM is unreliable.

## 7.2 GNSS — u-blox NEO-M9N (U4)

### Configuration

The module is strapped for **I2C** operation:

| Pin | Name | Net | Note |
|---|---|---|---|
| 2 | `D_SEL` | pulled up via R23 10 kΩ to `VCC_GPS_SW` | **I2C mode** |
| 18 | `SDA` | `SDA_GPS` → IO8 | R24 10 kΩ pull-up |
| 19 | `SCL` | `SCL_GPS` → IO9 | R25 10 kΩ pull-up |
| 8 | `RESET_N` | `RESET_GPS` → IO17 | Active low |
| 23 | `VCC` | `VCC_GPS_SW` | Switched 3.3 V |
| 7 | `VDD_USB` | **GND** | USB interface disabled |
| 22 | `V_BCKP` | `V_BCKP` | Backup domain |
| 9 | `VCC_RF` | `VCC_RF` | Active-antenna bias supply |
| 11 | `RF_IN` | via C21 47 pF | Antenna input |

TP12 is provided on the `D_SEL` net.

> **Documentation error:** schematic note [25] says *"D_SEL connected to the ground = SPI activated"*, but the actual build **pulls D_SEL up** (R23 to `VCC_GPS_SW`) for I2C. The note is a leftover from an SPI variant. See Finding L-2.

### Backup Domain

```
   B4 (BS-02-A1AJ010 coin cell)
        +  ──────────────┐
                         ├─ D6 BAT54C pin 1 (anode)
   +3.3V ────────────────┼─ D6 pin 2 (anode)
                         │
                    D6 pin 3 (common cathode) ── V_BCKP ── U4 pin 22
                                                       C64 100 nF
                                                       TP32
```

- D6 is a **BAT54C common-cathode dual Schottky**, used correctly: both anodes are the sources, the common cathode is the load.
- `V_BCKP` is fed from `+3.3V` (the **peripheral** rail, not `+3.3V_ESP`) and from the coin cell.
- **Consequence:** when the board enters deep sleep, `+3.3V` disappears, so the backup domain falls back to the coin cell. This preserves ephemeris and RTC across sleep, but it also means the cell is drained during **every** sleep period, not just when the main battery is removed. At the NEO-M9N's 15–30 µA backup current a CR2032-class cell lasts roughly **a year**, so the cell becomes a consumable. See Finding L-9.
- When the coin cell is absent and the board is asleep, `V_BCKP` is unpowered. The NEO-M9N will do a cold start on the next wake (~26 s TTFF vs ~2 s hot start).

### Not Connected

`TXD`, `RXD`, `TIMEPULSE`, `EXTINT`, `SAFEBOOT`, `LNA_EN`, and the USB data pins (`USB_DP`/`USB_DM`) are all unconnected. In particular, **`TIMEPULSE` (PPS) is not routed**, so the node cannot discipline its clock from GNSS.

## 7.3 LoRa — Ebyte E28-2G4M27SX (U1)

**Chipset:** Semtech SX1281, 2.4 GHz ISM, up to +27 dBm conducted.

### Supply and Control

| Net | Pin | Function |
|---|---|---|
| `VCC_LORA` | 1 | 3.3 V from U15 load switch |
| GND | 2, 7, 10, 16 | Ground |
| `NSS_LORA` | 6 | SPI chip select |
| `SCK_LORA` | 5 | SPI clock |
| `MOSI_LORA` | 4 | module `MOSI_RX` — an **input** (master MOSI output) |
| `MISO_LORA` | 3 | module `MISO_TX` — an **output** (master MISO input) |
| `RESET_LORA` | 11 | Reset, R20 10 kΩ pull-up, C37 0.1 µF |
| `BUSY_LORA` | 12 | Busy output |
| `DIO1` | 13 | Interrupt |
| `RXEN` | 8 | RX enable |
| `TXEN` | 9 | TX enable |
| `DIO2`, `DIO3` | 14, 15 | Unconnected |

### ⚠️ SPI Data Wires Were Crossed (Finding H-2) — Fixed in the Artwork and the Prototype

The Ebyte datasheet is explicit:

| Module pin | Name | **Direction** |
|---|---|---|
| 3 | `MISO_TX` | **Output** |
| 4 | `MOSI_RX` | **Input** |

**Original V1.2 artwork — crossed.** Pin 3 (`MISO_TX`, the module's data *output*) was wired to net `MOSI_LORA` → **ESP IO11**, and pin 4 (`MOSI_RX`, the module's data *input*) was wired to net `MISO_LORA` → **ESP IO13**. By the book, the master's MOSI (output) must meet the module's `MOSI_RX` (input) and the master's MISO (input) must meet the module's `MISO_TX` (output) — as drawn, each one met the other. Read against the S3's default SPI2 IO_MUX mapping (**MISO = IO13, MOSI = IO11**), that was two drivers on the module's output and a floating input on the module's input.

**9 Dec 2026 artwork and the prototype — corrected.** The two data wires are swapped at the *module* end, so the copper now carries:

| Net | Connects to | Module signal | Module direction | SPI2 default role |
|---|---|---|---|---|
| `MOSI_LORA` | U1 pin **4** | `MOSI_RX` | input | IO11 = MOSI → **output** ✔ |
| `MISO_LORA` | U1 pin **3** | `MISO_TX` | output | IO13 = MISO → **input** ✔ |

`SCK_LORA` (pin 5 → IO12) and `NSS_LORA` (pin 6 → IO10) were already correct and are unchanged. With this wiring the ESP32-S3's default IO_MUX mapping is right, so the SPI bus is configured with the ordinary pin numbers:

```c
spi_bus_config_t bus = {
    .mosi_io_num = 11,   /* → U1 pin 4  MOSI_RX (module input)   */
    .miso_io_num = 13,   /* ← U1 pin 3  MISO_TX (module output)  */
    .sclk_io_num = 12,
    .quadwp_io_num = -1,
    .quadhd_io_num = -1,
    .max_transfer_sz = 64,
};
```

**Confirm it before the first transaction.** With the board unpowered, buzz continuity from U1 pin 3 to IO13 (U13 pin 21) and from U1 pin 4 to IO11 (U13 pin 19), and confirm there is *no* continuity from pin 3 to IO11 or from pin 4 to IO13. IO11/IO13 are inputs from reset, so a wiring mistake only becomes destructive once the bus is initialised — which is exactly why the continuity check comes first.

**Only if you meet an original V1.2 board (pre-9 Dec 2026).** That release still had the as-drawn crossover. The ESP32-S3 GPIO matrix can route any SPI signal to any pad, so declare the pins the way the module is *actually* wired instead of cutting traces:

```c
spi_bus_config_t bus = {
    .mosi_io_num = 13,   /* module MOSI_RX (input)  ← ESP drives this */
    .miso_io_num = 11,   /* module MISO_TX (output) → ESP reads this  */
    .sclk_io_num = 12,
    .quadwp_io_num = -1,
    .quadhd_io_num = -1,
};
```

**Do not use both at once.** On the current artwork (and on the prototype) the override would invert the bus again and put two drivers on the module's output — the exact fault H-2 describes.

Note that the module pin names ("MISO_TX", "MOSI_RX") are from the *module's* perspective, which is why the KiCad symbols look deceptively correct.

### Bulk

C26 220 µF, C18 10 µF, C39 10 µF, C62 100 nF on `VCC_LORA` — generous, appropriate for a 27 dBm PA.

**Antenna:** U1 has no antenna pin on this PCB and no RF trace leaves the module footprint — the 2.4 GHz port is the module's own U.FL/IPEX connector. There is therefore no LoRa SMA on the board and no antenna net in the netlist.

## 7.4 RS-485 — MAX3485 (U9)

| MAX3485 pin | Net | Function |
|---|---|---|
| 1 `RO` | `RO1` → IO16 | Receiver output |
| 2 `RE` | `DE1` | Receiver enable (active low) |
| 3 `DE` | `DE1` | Driver enable (active high) |
| 4 `DI` | `DI1` → IO3 | Driver input |
| 5 GND | GND | |
| 6 `A` | `A1` | Non-inverting bus |
| 7 `B` | `B1` | Inverting bus |
| 8 `VCC` | `VCC_MAX_SW` | 3.3 V from U6 |

`RE` and `DE` are **tied together** to IO15, so the transceiver is either transmitting or receiving — standard half-duplex control.

### Bias and Termination

| Component | Value | Function |
|---|---|---|
| R34 | 10 kΩ to `VCC_MAX_SW` | `RO` pull-up |
| R35 | 10 kΩ to `VCC_MAX_SW` | `DE/RE` pull-up |
| R36 | 10 kΩ to `VCC_MAX_SW` | `DI` pull-up |
| R38 | 47 kΩ, A → `VCC_MAX_SW` | **Failsafe bias** (A high) |
| R37 | 47 kΩ, B → GND | **Failsafe bias** (B low) |
| R39 | 120 Ω, A–B | **Termination** |
| R61, R62 | 51 Ω series | Short-circuit / surge limiting to J4 |
| D7 | TVS, A–B | Differential clamp |
| D8, D9 | TVS, A–GND / GND–B | Common-mode clamp |

The failsafe bias (47 kΩ/47 kΩ) plus termination (120 Ω) yields a bias current of 3.3 V / (47 k + 47 k + 120) ≈ **35 µA**, and therefore a differential bias of only ≈ **4 mV**. That is well below the MAX3485's ±200 mV threshold guarantee but is a common compromise; it works for short buses with few nodes. For a long bus, reduce R37/R38 to 560–1 kΩ.

> **Note:** this bias network is powered from `VCC_MAX_SW`, which is off in sleep. When the node sleeps, the bus loses its failsafe bias. Any other node on the bus that relies on this bias will see an undefined idle state. If that matters, the bias must be moved to a permanently-powered node or to the master.

D7/D8/D9 are `D_TVS_Small` symbols with no specified part number — the BOM should call out an actual TVS (e.g. SM712) since a generic 5 V TVS is unsuitable for a ±7 V RS-485 bus.

### Connector

J4 — WAGO 233-504, 2×4 terminal block, 2.54 mm pitch. Only 4 of the 8 positions are used:

| J4 pin | Net | Silk |
|---|---|---|
| 1 | `VCC_SENSOR1` | `VCC_SENSOR` |
| 2 | `B1` | `B` |
| 3 | `A1` | `A` |
| 4 | GND | `G` |

## 7.5 USB-C (J1)

**Connector:** `USB_C_Receptacle_USB2.0_16P`, G-Switch GT-USB-7051x footprint. 16-pin USB 2.0-only USB-C.

| Pin(s) | Net | Function |
|---|---|---|
| A4, A9, B4, B9 | `VBUS` | 5 V in → D12 → `TPS_PWR`; also to U2 pin 5 |
| A5, B5 | CC1, CC2 | **R1 / R8 5.5 kΩ to GND** (sink advertisement) |
| A6, B6 | `USB_D+` | → U2 pin 3 |
| A7, B7 | `USB_D−` | → U2 pin 1 |
| A8, B8 | SBU1, SBU2 | Not connected |
| Shell | GND | |

### Data Path

```
   J1 D+ ── U2 pin 3 ──[USBLC6-2P6]── pin 4 ── net P ── U13 IO20
   J1 D− ── U2 pin 1 ──[USBLC6-2P6]── pin 6 ── net N ── U13 IO19
```

U2 is a **USBLC6-2P6 flow-through ESD array**: the signal enters one side and exits the other, so the package's parasitic inductance is not in the stub. This is the correct way to use this part.

**CC resistors are 5.5 kΩ**, not the USB-C specification's 5.1 kΩ. 5.1 kΩ ±20 % covers 4.08–6.12 kΩ, so 5.5 kΩ is within tolerance and will be detected as a sink by compliant sources. It is slightly high and reduces the current advertised by some chargers; consider 5.1 kΩ for a production revision.

**No USB PD, no SuperSpeed, no DTR/RTS.** The USB-C port provides:
- 5 V board power (battery off/disconnected only)
- The ESP32-S3's **native USB-Serial-JTAG** on IO19/IO20, which can reset the chip into download mode without any button presses.

## 7.6 Flashing and Debug (J12)

6-pin, 2.54 mm vertical header.

| J12 pin | Net | Silk | Function |
|---|---|---|---|
| 1 | `CH_DTR` | | DTR from USB-UART adapter |
| 2 | `TX0` | `TX` | ESP32 TXD0 → adapter RX |
| 3 | `RX0` | `RX` | ESP32 RXD0 ← adapter TX |
| 4 | `FTDI_PWR` | | 5 V in → D5 → `TPS_PWR` |
| 5 | `CH_RTS` | | RTS from adapter |
| 6 | GND | `GND` | |

### Auto-Reset

```
   CH_DTR ──[R13 10 kΩ]── Q1 base (SS8050)
                          Q1 emitter = CH_RTS
                          Q1 collector = EN_PIN_ESP32

   CH_RTS ──[R14 10 kΩ]── Q2 base (SS8050)
                          Q2 emitter = CH_DTR
                          Q2 collector = IO0
```

This is the classic two-transistor NodeMCU arrangement; it lets esptool drive EN and IO0 independently using only DTR/RTS. EN has R7 10 kΩ pull-up and C5/C10 10 nF; IO0 has R15 10 kΩ pull-up and C11 10 nF.

The EN RC is **10 kΩ × 20 nF = 0.2 ms**. Espressif's reference designs use 1 µF (10 ms), which gives the supply time to settle before the chip leaves reset. At 0.2 ms the chip may start before `+3.3V_ESP` has fully risen. In practice the TPS629210's soft-start plus 220 µF on `+3.3V_ESP` dominates, but if you see flaky boot behaviour, **increase C5 to 1 µF**. See Finding L-4.

EN1 and BOOT1 are panel-mount momentary buttons to GND for manual reset and download-mode entry.

### Powering from J12

> ⚠️ **J12 pin 4 accepts 5 V only.** A 3.3 V USB-UART adapter will not work: D5 drops ~0.3 V, leaving ~3.0 V at `TPS_PWR`, which is below the TPS629210's minimum operating input. Use a 5 V adapter, or leave pin 4 unconnected and power the board from the battery/USB-C.

Also note that J12 pin 4 is an **input from the adapter**, i.e. the adapter's 5 V rail is being back-driven if the adapter is self-powered. Only use adapters that tolerate this (most do, via their own diode or regulator), or leave pin 4 open.

## 7.7 Antenna Interfaces

Three SMA connectors, one per radio:

| Connector | Silk | Radio | Series element | Bias |
|---|---|---|---|---|
| J3 | `VCC_GPS` | NEO-M9N GNSS | C21 47 pF (DC block) | `VCC_RF` → R22 10 Ω → L3 27 nH, with C34 47 pF shunt to GND |
| J5 | `VBATT_RF` | EG915U LTE main | R49 0 Ω | None (passive antenna) |
| J6 | (none) | EG915U GNSS | C79 100 pF | `+3.3V` (switched by U10) → R52 10 Ω → L4 47 nH |

### J3 — GNSS Active Antenna

```
   U4 pin 9  VCC_RF ──[R22 10 Ω]──┬──[L3 27 nH]──┬── J3 center
                                  │              │
                             C34 47 pF → GND     │   (coax carries DC bias
                                                 │    to the active antenna)
   U4 pin 11 GPS_ANT ──[C21 47 pF]────────────────┘   (RF, DC-blocked)
```

R22 limits the bias current and L3 is the RF choke that keeps RF off the bias supply; C34 bypasses any residual RF on that supply node to ground. C21 is the **DC block** that protects the module's RF input from the antenna bias voltage. This is a correct active-antenna bias Tee. The bias is only present when `VCC_GPS_SW` is on — i.e. **the GNSS LNA is correctly powered down in sleep.**

### J5 — LTE Main Antenna

```
   U19 pin 60 ANT_MAIN ──┬──[R49 0 Ω]──┬── J5 center
                         │             ├── D15 PESD0402-140
                         │             └── C66 0 Ω → GND
                         └── C67 0 Ω → GND
```

R49 is a 0 Ω link, so `ANT_MAIN` and the connector side are the same DC node; C67 and C66 are therefore two shunt pads on either side of that link, both currently marked `in_bom yes` (Finding H-1).

### J6 — LTE GNSS Antenna

```
   U19 pin 49 ANT_GNSS ──┬──[R58 0 Ω]──┬──[C79 100 pF]──┬── J6 center
                         │             │                ├── D20 PESD0402-140
                         │             │                └── L4 47 nH → R52 10 Ω → +3.3V
                         │             └── C80 0 Ω → GND
                         └── C81 0 Ω → GND
```

Three distinct nodes matter here: `ANT_GNSS` at U19 pin 49, the mid node between R58 and C79, and `Net-(J6-In)` at the connector. C81 shunts the module pin itself, C80 shunts the mid node, and the bias is injected on the **connector side** of C79. C79 therefore DC-isolates the module from the antenna bias — correct for an active antenna — while C80/C81 sit on the module side where they short the RF path (Finding H-1) but not the bias feed.

### ⚠️ Zero-Ohm RF Shunts (Finding H-1)

**C66, C67, C80, and C81 are all value `0` (Ω), are `Device:C` footprints, and are marked `in_bom yes`.** They are placed as 0603 capacitors from the RF line to GND. If they are populated with a 0 Ω resistor — or with a 0 pF capacitor, which is also a short at RF — they will **hard-short the LTE main antenna and both GNSS antennas to ground**, destroying the RF paths.

This is almost certainly a "do not populate" placeholder that was forgotten. The fix is to set `dnp yes` / `in_bom no` on all four (as was correctly done for D4 and R56), or to delete them.

If the intent was a tuning/matching pad, the value should be a real capacitance (e.g. 0.5–2 pF) chosen by VNA measurement.

### ⚠️ J6 Bias Rail Ordering (Finding M-3)

R52 feeds the J6 bias Tee from **`+3.3V`** — the **peripheral** rail — while the LTE module itself is on `+3V8`. This is actually **better** than the other way round, because it means the J6 LNA bias is removed in deep sleep along with the rest of the peripherals (the bias is therefore *not* a sleep-leakage path). However, it creates a dependency: if `+3.3V` is on but `+3V8` is off (LTE disabled, peripherals enabled), the J6 bias is still applied to an unpowered module's antenna input. Most modules tolerate this, but it is an unusual ordering. Consider gating the bias from `EN_LTE` instead.

## 7.8 Test Points

| TP | Net | Silk / value | Note |
|---|---|---|---|
| TP1 | `ESP_to_MAX` | | RS-485 rail enable |
| TP2, TP8 | `TPS_PWR` | `TPS_PWR` | Pre-regulator bus |
| TP3 | `+12V_BAT` | `+12V` | Post-switch battery |
| TP4, TP5, TP6 | GND | `GND` | |
| TP7 | `VBUS` | `VBUS` | USB 5 V |
| TP9 | `VCC_MAX_SW` | `VCC_MAX_SW` | RS-485 rail |
| TP12 | `U4 D_SEL` | `D_SEL` | GNSS interface select |
| TP13 | `DBG_TXD` | `TXD` | LTE debug UART |
| TP14 | `/EN_TPS` | `EN_TPS` | **Peripheral rail enable — key probe** |
| TP15 | `+3.3V_ESP` | `+3.3V_ESP` | ESP rail |
| TP16 | `ESP_to_GPS` | `ESP_to_GPS` | GNSS rail enable |
| TP17 | `VCC_MT3608` | `VCC_MT3608` | Boost input |
| TP18 | `VCC_SENSOR1` | `VCC_SENSOR` | Boost output |
| TP19 | `VCC_GPS_SW` | **`+3.3V_GPS`** | ⚠️ silk/value mismatch |
| TP20 | `+3.3V` | `+3.3V` | **Peripheral rail — key probe** |
| TP21 | `ESP_to_SENSOR1` | `ESP_TO_SENSOR` | Boost enable — driven by **IO47** (IO46 on the hand-reworked prototype) |
| TP22 | `VCC_GPS_SW` | `+3.3V_GPS` | Duplicate of TP19 |
| TP23 | `ESP_to_LORA` | `ESP_to_LORA` | LoRa rail enable |
| TP24 | `DBG_RXD` | `RXD` | LTE debug UART |
| TP25 | `VDD_EXT` | `VDD_EXT` | 1.8 V from LTE |
| TP26 | `+3V8` | `VBATT_RF` | LTE RF supply |
| TP27 | `+3V8` | `VBATT_BB` | LTE baseband supply |
| TP28 | `+3V8` | `3.8V` | Third `+3V8` probe |
| TP29 | `RESET_N` | `RST` | LTE reset |
| TP30 | `VCC_LORA` | `VCC_LORA` | LoRa rail |
| TP31 | `U19 PWRKEY` | `PWRKEY` | Tied to GND through 220 Ω |
| TP32 | `V_BCKP` | `V_BCKP` | GNSS backup domain |

TP10 and TP11 are absent from the board (numbering gap).

For deep-sleep bring-up, the two useful probes are **TP14** (`/EN_TPS`) and **TP20** (`+3.3V`) — together they show whether the ESP32 has actually released the peripheral rail.

---

# 8. Switches, Buttons and Indicators

| Ref | Part | Type | Function |
|---|---|---|---|
| SW2 | `SW_SPDT` (200MSP1T2B4M2QE) | Slide, panel | Master battery disconnect (`+12V_BAT_main` ↔ `+12V_BAT`), silk `ON/OFF` |
| S1 | EG1215AA | Slide | Wake / arm level switch on IO1, silk `+ \| G` |
| S2 | EG1218 | Slide | `/EN_TPS` source select, silk `TEST \| ESP` |
| S3 | EG1218 | Slide | **BMS positive bypass** (`/+12.6V` ↔ `+12V_BAT_main`) |
| S4 | EG1218 | Slide | **BMS negative bypass** (`/0V` ↔ GND) |
| EN1 | `SW_Push` | Momentary | ESP32 reset to GND |
| BOOT1 | `SW_Push` | Momentary | IO0 to GND (download mode) |

### LEDs

| Ref | Colour/type | Anode | Cathode | Series | Current | Meaning |
|---|---|---|---|---|---|---|
| D1 | `LED_Small`, silk `Power LED` | `+3.3V` | GND | R54 1 kΩ | ≈ 1.3 mA | **Peripheral rail is on.** Extinguishes in deep sleep — a free visual sleep indicator. |
| D13 | `LED_Small`, silk `Net LED` | `+3V8` | Q4 collector | R57 2.2 kΩ | ≈ 0.5–0.8 mA | LTE network status (driven by `NET_STATUS`) |
| D4 | `LED_Small` | — | — | R56 | — | **DNP**, alternative power LED, not fitted |

D1's placement on the *gated* rail rather than the always-on rail is excellent: it tells you at a glance whether the board is asleep. Note that it also adds 1.3 mA whenever the firmware has the peripherals enabled, which is a meaningful fraction of the idle budget.

---

# 9. Bill of Materials Summary

## 9.1 Major Integrated Circuits and Modules

| Ref | Part | Function | Package |
|---|---|---|---|
| U13 | ESP32-S3-WROOM-1 | MCU + Wi-Fi/BLE | Module, 41 pins + EP |
| U19 | EG915NEUAP-N06-SGNSA | LTE Cat 1 bis | LGA, 126 pads |
| U4 | NEO-M9N | GNSS receiver | u-blox NEO, 24 pins |
| U1 | E28-2G4M27SX | 2.4 GHz LoRa, 27 dBm | SMD, 16 pins |
| U10 | TPS629210DRLR | 3.3 V buck (peripherals) | SOT-583 |
| U12 | TPS629210DRLR | 3.3 V buck (ESP) | SOT-583 |
| U20 | TPS54540BDDAR | 3.8 V buck (LTE) | SO-PowerPAD-8 |
| U7 | MT3608 | Boost module (sensor) | Module, 4 pins |
| U6 | TPS22810 | Load switch, RS-485 | SOT-23-6 |
| U11 | TPS22810 | Load switch, boost input | SOT-23-6 |
| U15 | TPS22810 | Load switch, LoRa | SOT-23-6 |
| U16 | TPS22810 | Load switch, GNSS | SOT-23-6 |
| U9 | MAX3485 | RS-485 transceiver | SOIC-8 |
| U18 | TXS0102DCUR | 3.3 V ↔ 1.8 V level shifter | VSSOP-8 |
| U2 | USBLC6-2P6 | USB ESD array | SOT-23-6 |
| U17 | Nano-SIM XG6P | SIM socket | SMD |
| U8 | BMS 3S | Battery protection | Module, 6 pins |
| U14 | BK-18650-PC6 | 3S 18650 holder | THT module |

## 9.2 Discrete Semiconductors

| Ref | Part | Function |
|---|---|---|
| D2 | SS34 | Battery OR diode (3 A Schottky) |
| D5, D12 | 1N5819WS | FTDI / USB OR diodes |
| D14 | SS54 (SS34 footprint) | TPS54540B catch diode |
| D6 | BAT54C | GNSS backup-domain OR |
| D3 | TPD4E05U06 | SIM ESD array |
| D15, D20 | PESD0402-140 | RF ESD (0402) |
| D16 | SMAJ5.0A | `+3V8` transient clamp |
| D7, D8, D9 | `D_TVS_Small` | RS-485 bus TVS |
| D17, D18 | `D_TVS_Small` | Debug UART TVS (`DBG_TXD`/`DBG_RXD`) |
| D19 | `D_TVS_Small` | `VDD_EXT` (1.8 V) rail clamp |
| Q1, Q2 | SS8050-G (BC847/BC846 footprint) | Auto-reset transistors |
| Q3, Q4 | BC847 | LTE reset and net-LED drivers |
| D1, D13 | LED_Small | Power LED, net LED |
| D4 | LED_Small | **DNP** |

**Footprint substitutions to note:**

- Q1/Q2 are `SS8050-G` (NPN, 1.5 A) on **BC847/BC846** footprints. Both are SOT-23 with the same pinout (1 = base, 2 = emitter, 3 = collector) — electrically compatible, but the BOM and the footprint disagree on the part family. Not a defect, but a sourcing ambiguity.
- D14 is `SS54` (5 A) on an `SS34` (3 A) footprint. Same SMA package, higher current rating — acceptable, just confirm the assembly house uses the higher-rated part.

## 9.3 Passive Summary

139 passive components — 62 resistors, 72 capacitors, 5 inductors:

| Value | Count | Value | Count |
|---|---|---|---|
| 10 kΩ | 21 | 470 µF | 1 |
| 100 nF (`100nF`) | 13 | 2.2 µF | 1 |
| 0 Ω (`0`) | 9 | 100 kΩ | 1 |
| 10 nF | 7 | 120 kΩ | 1 |
| 4.7 µF | 6 | 15 kΩ | 1 |
| 1 kΩ | 5 | 220 Ω | 1 |
| 33 pF | 5 | 30 kΩ | 1 |
| 10 µF | 5 | 5.5 µH (L6) | 1 |
| 100 nF (`0.1uF`) | 4 | 47 nH (L4) | 1 |
| 0 Ω (`0R`) | 4 | 10 µF/10 V (C2) | 1 |
| 100 µF | 4 | 100 pF (C79) | 1 |
| 22 µF | 4 | 15 nF | 1 |
| 47 kΩ | 4 | 2.2 kΩ | 1 |
| 47 µF | 4 | 120 Ω | 1 |
| 1 µF | 3 | 13 kΩ | 1 |
| 220 µF | 3 | 20 kΩ | 1 |
| 47 pF | 3 | 243 kΩ | 1 |
| 137 kΩ | 2 | 75 kΩ | 1 |
| 619 kΩ | 2 | 27 nH (L3) | 1 |
| 5.5 kΩ | 2 | | |
| 10 pF | 2 | | |
| 4.7 kΩ | 2 | | |
| 51 Ω | 2 | | |
| 10 Ω | 2 | | |
| 3.3 µH (L1, L5) | 2 | | |

**Value spelling is inconsistent.** The 100 nF parts appear as both `100nF` (13) and `0.1uF`/`0.1uf` (4); zero-ohm parts as `0` (9) and `0R` (4); 10 kΩ parts as `10K` (18) and `10k` (3); 1 kΩ parts as `1K`; and C79 is `100pf`, C2 is `10uF/10V`. The ohm suffix itself is written four ways (`kΩ`, `k`, `K`, `R`). This will cause problems in any automated BOM consolidation. Recommend normalising all values to a single SI style before release.

## 9.4 DNP / Not Fitted

| Ref | Part | Status |
|---|---|---|
| D4 | LED_Small | `dnp yes`, `in_bom no`, `on_board no` |
| R56 | Resistor | `dnp yes`, `in_bom no`, `on_board no` |
| C66, C67, C80, C81 | `Device:C` value `0` | **In BOM — must be changed to DNP** (Finding H-1) |

---

# 10. Layout Notes

- **Stackup:** 4-layer, 1.6 mm, with In1 as a solid ground plane and In2 carrying `+3.3V` and `TPS_PWR` pours. This is the right choice for a mixed RF/switching design — a continuous reference plane under every signal layer.
- **RF routing:** the antenna nets are short point-to-point traces on F.Cu at 0.35 mm width (≈50 Ω on this stackup) — 4–10 mm long — with small F.Cu zones at the SMA launches (`Net-(J5-In)`, `Net-(J6-In)`) and at the module antenna pins (`ANT_MAIN`, `ANT_GNSS`). There is no long 50 Ω transmission line to manage at 2.4 GHz or LTE.
- **Switching regulators:** U10, U12, and U20 sit in a compact power block on the right-hand side around mid-height, together with their inductors (L1, L5, L6) and input/output capacitors. `Net-(D14-BOT)` has a dedicated zone for heat spreading from the TPS54540B's catch diode.
- **Battery section:** U14 (3S holder) is in the lower-left, with U8 (BMS) and C1 (470 µF THT electrolytic) at the bottom-centre. The high-current battery loop is kept in the lower half of the board, below the GNSS/LTE modules and their SMA launches on the left edge.
- **Thermal:** the TPS54540B (U20) is the only significant dissipator. At 12.6 V → 3.8 V and 500 mA average, it dissipates ≈ 0.8 W in the internal switch plus ≈ 0.4 W in D14. The SS54 in an SMA package will run warm; the copper zone under it is the only heatsink.
- **Via count:** 399 vias on a 145 × 139 mm board is modest — consistent with a design that relies on planes rather than stitching.
- **Silkscreen:** comprehensive, with every rail and signal test point labelled. The `R_bleed` label next to R3 is a functional annotation rather than a component reference (R3 itself is also silkscreened), which is slightly confusing. The board title says "V2." for a V1.2 design.

---

# 11. Design Review Findings

Ordered by severity. Each item states the issue, the consequence, and the recommended action.

## 11.1 High Severity

### H-1 — Four 0 Ω RF shunts in the BOM

**Refs:** C66, C67, C80, C81
**Value:** `0` (Ω) | **Footprint:** `Device:C`, 0603 | **BOM:** included

| Ref | Net 1 | Net 2 |
|---|---|---|
| C66 | `Net-(J5-In)` (LTE main antenna) | GND |
| C67 | `ANT_MAIN` (LTE module RF out) | GND |
| C80 | `Net-(C79-Pad2)` (LTE GNSS antenna) | GND |
| C81 | `ANT_GNSS` (LTE module GNSS RF) | GND |

**Consequence:** populating these parts shorts the LTE main antenna and both GNSS antenna paths to ground. The radios will see a dead short — no transmit, no receive, and potentially damage to the PA.

**Action:** set `dnp yes` / `in_bom no` on all four, exactly as was done for D4 and R56. If they are intended as tuning pads, assign real capacitance values chosen by VNA measurement.

### H-2 — LoRa SPI MISO/MOSI crossed ✅ fixed in the artwork and the prototype

**Status:** the original V1.2 artwork was faulty. The two data wires are now swapped at the module end **in both the 9 Dec 2026 schematic/PCB and the hand-reworked prototype** (U1 pin 3 → IO13, U1 pin 4 → IO11). The firmware workaround further down is needed only on a board that has *not* been reworked.

**Refs:** U1 pins 3, 4 ↔ U13 IO11, IO13

| Module pin | Datasheet name | Module direction | Net (original artwork) | ESP pin | SPI2 default role |
|---|---|---|---|---|---|
| 3 | `MISO_TX` | **Output** | `MOSI_LORA` | IO11 | **MOSI → output** ❌ |
| 4 | `MOSI_RX` | **Input** | `MISO_LORA` | IO13 | **MISO → input** ❌ |

**Consequence with the default assignment:** IO11 is driven as an output into the module's output (`MISO_TX`) — two drivers on one net — while IO13 listens as an input to the module's floating input (`MOSI_RX`). SPI cannot work, and the sustained contention can stress both drivers.

**Why the pin numbers alone do not describe the fault:** the ESP32-S3 GPIO matrix routes peripheral input and output signals to *any* GPIO. Which pad becomes an output is decided by which `spi_bus_config_t` field it is assigned to, not by the pin number. Assigning the module's input to `mosi_io_num` makes that pad the driver, and assigning the module's output to `miso_io_num` makes the other pad the receiver. The default IO_MUX mapping (MISO = IO13, MOSI = IO11) is simply the wrong assumption for this board.

**Workaround — firmware only, for an original V1.2 board (pre-9 Dec 2026):**

```c
spi_bus_config_t bus = {
    .mosi_io_num = 13,      /* → U1 pin 4  MOSI_RX (module input)  */
    .miso_io_num = 11,      /* ← U1 pin 3  MISO_TX (module output) */
    .sclk_io_num = 12,
    .quadwp_io_num = -1,
    .quadhd_io_num = -1,
    .max_transfer_sz = 64,
};
ESP_ERROR_CHECK(spi_bus_initialize(SPI2_HOST, &bus, SPI_DMA_CH_AUTO));
```

**Current artwork and prototype — use the normal pin numbers.** After the swap the copper is:

| Net | Module pin | Module signal | Direction | ESP pin |
|---|---|---|---|---|
| `MOSI_LORA` | 4 | `MOSI_RX` | input | IO11 (MOSI, output) |
| `MISO_LORA` | 3 | `MISO_TX` | output | IO13 (MISO, input) |

So `mosi_io_num = 11` / `miso_io_num = 13` — the defaults — are correct. **Do not apply the override above** on these boards: it would invert the bus again and recreate the contention.

**Verification:** before configuring the bus, confirm continuity U1-3 → IO13 and U1-4 → IO11, and no continuity U1-3 → IO11 / U1-4 → IO13. After reset the pins are inputs, so nothing is damaged until the bus is initialised. Bring the bus up at 1–10 MHz, read the SX1281 `GetStatus` and version registers, and confirm stable, plausible values before raising the clock (the SX1281 is rated to 18 MHz). Then verify a real TX/RX exchange.

**Production status:** done. The 9 Dec 2026 schematic redrew `MOSI_LORA`/`MISO_LORA` so the artwork matches the prototype, which also makes the net names read correctly from the ESP's perspective. The board was re-routed on the same day: all four pads (U1-3, U1-4, U13-19, U13-21) have copper terminating on them and the track count dropped from 1,861 to 1,829.

### H-3 — Battery voltage on a non-ADC pin ✅ fixed in the artwork and the prototype

**Status:** the original V1.2 artwork routed `Battery_Level` to IO47, which cannot measure it. Both the 9 Dec 2026 schematic/PCB **and** the prototype now put the divider tap on **IO2 (ADC1_CH1)**, and `ESP_to_SENSOR1` has moved off IO2. The only remaining difference is which pin carries the sensor enable: **IO47 on the artwork, IO46 on the prototype.**

**Refs:** R21 30 kΩ, R26 10 kΩ, U13 pin 38 (IO2)

**As originally drawn:** `Battery_Level` was divided down (12.6 V → 3.15 V) and routed to **IO47**. On the ESP32-S3, ADC1 covers GPIO1–GPIO10 and ADC2 covers GPIO11–GPIO20. **GPIO47 has no ADC channel at all**, so firmware could not measure the battery.

IO47 was not usable as a threshold detector either. It is a plain digital input, and the divider output sits between 2.25 V (9.0 V pack) and 3.15 V (12.6 V) — always above VIL(max) = 0.25 × VDD ≈ 0.83 V, so the pin is never legitimately low. Even under the most favourable threshold (VIH ≈ 0.75 × VDD ≈ 2.5 V) the only transition would be at ≈ 9.9 V pack — 3.3 V/cell, already past the 3.0 V/cell point where the pack must be disconnected. In practice the input was stuck at 1 across the whole usable range.

**Consequence on the original board:** no battery monitoring, no low-battery shutdown, no state-of-charge estimate.

**Current routing:**

| Signal | Original V1.2 artwork | 9 Dec 2026 artwork | Hand-reworked prototype | Rationale |
|---|---|---|---|---|
| `Battery_Level` | IO47 | **IO2 / ADC1_CH1** | **IO2 / ADC1_CH1** | ADC1 is independent of the radio; 0–3.15 V fits the 12 dB range |
| `ESP_to_SENSOR1` | IO2 | **IO47** | **IO46** | plain output; R53 10 kΩ pulldown holds it low at reset |

**Why IO47 is the better home for the sensor enable:** IO47 is **not** a strapping pin, so U11's enable needs no boot-mode consideration at all — R53 simply holds it low until firmware drives it. IO46, the pin the prototype happens to use, is sampled at reset; R53 keeps it low there too, which is the required state, so the prototype is fine, but it is an extra constraint the artwork no longer carries. Either pin is output-capable — on the ESP32-S3 **no GPIO is input-only** (`SOC_GPIO_VALID_OUTPUT_GPIO_MASK == SOC_GPIO_VALID_GPIO_MASK`).

Note that IO39/IO42 (`RXEN`/`TXEN`) are **not** ADC-capable, so relocating those two does not free an analog pin. Only IO1–IO20 have ADC channels.

**Firmware on the current board:** configure ADC1 channel 1 (`ADC_CHANNEL_1`) with 12 dB attenuation and calibrate against a DMM reading at the tap. With R21 = 30 kΩ the tap reaches 3.15 V at 12.6 V, which is at or slightly above the ≈ 3.1 V full scale of the 12 dB range — a freshly charged pack will clip. Treat the top of the range as "full" until R21 is changed.

**Still to do — divider headroom:** change R21 to **33 kΩ** (12.6 V → 2.93 V, 9.0 V → 2.09 V, tap impedance 7.7 kΩ) and add a **100 nF** capacitor from the tap to GND for the sample-and-hold and to reject buck-converter noise (see also M-2). This is a component change, not a wiring change.

**If a board has *not* been reworked** — i.e. an original V1.2 board made before 9 Dec 2026, with the tap on IO47 — three fallbacks exist:

1. **External I2C ADC (immediate, no PCB change).** Add an ADS1115 on the GNSS I2C bus (`SDA_GPS`/`SCL_GPS`) at a second address, feed AIN0 from the `Battery_Level` tap, and power it from `+3.3V`. The bus pull-ups (R24/R25) terminate on the switched `VCC_GPS_SW`, so the ADC is only reachable while the GPS rail is on — acceptable, because a battery reading is a single short transaction that can be taken inside a GNSS wake window.
2. **Comparator on a digital pin (binary flag, no PCB change).** Feed the divider into a comparator whose threshold sits just below the tap voltage at the desired cutoff — e.g. a TLV3012 with its internal 1.242 V reference and an extra 2:1 divider on the tap — and take its open-drain output to a free digital input. On an original V1.2 board that is **IO46** (free, and R53 is on IO2 in that variant, not here), which gives a hardware-level interrupt but no voltage reading.
3. **Repurpose a GPIO.** All 20 ADC-capable pins are in use. IO35/IO36 are free on quad-PSRAM modules but are reserved on octal-PSRAM variants **and are not ADC-capable**, so they do not help here.

## 11.2 Medium Severity

### M-1 — LTE `STATUS` is 1.8 V logic into a 3.3 V input

**Refs:** U19 pin 20 → U13 pin 30 (IO37)

The EG915U's `STATUS` output is referenced to `VDD_EXT` (1.8 V). The ESP32-S3's input high threshold is approximately 0.75 × VDD = **2.48 V**. A 1.8 V signal sitting between VIL(max) ≈ 0.25 × 3.3 = 0.83 V and VIH(min) = 2.48 V is **indeterminate** — the input stage may oscillate or draw crowbar current.

**Consequence:** unreliable reading of LTE status, and unnecessary current draw in the input buffer.

**Action:** add a level shifter (a spare TXS0102 channel, or a simple resistor divider: 10 kΩ series / 20 kΩ to GND gives 1.2 V — still marginal; better to use a proper shifter or a comparator). Alternatively, note that **IO37 is also reserved on octal-PSRAM ESP32-S3 variants**, so the cleanest fix is to move this signal entirely in the next revision.

### M-2 — Battery divider dominates sleep current

**Refs:** R21 30 kΩ, R26 10 kΩ

Continuous 315 µA draw from `+12V_BAT` — about **95 % of the total 330 µA sleep current**, and by far the dominant standby loss on the board.

**Action:** gate the divider from a GPIO (a small P-channel MOSFET or the spare half of a load switch), or raise the values to 1 MΩ/330 kΩ (9.5 µA). If raising the values, add a 100 nF capacitor at the divider midpoint and note that the source impedance becomes ~250 kΩ, which requires a long ADC sample window.

There is **no filter capacitor** on the `Battery_Level` tap today (the tap now lands on IO2 in both the artwork and the prototype). Even with the current values, a 100 nF cap is advisable to reject switching noise from the buck converters.

### M-3 — J6 antenna bias rail ordering

**Refs:** R52, L4, J6

The J6 bias Tee is fed from `+3.3V` (peripheral rail, switched by U10), while the served module (U19) is on `+3V8` (switched by IO14). The two rails are independent, so there is a window where `+3.3V` is on and `+3V8` is off, applying bias to an unpowered module's antenna input.

**Action:** gate the bias from `EN_LTE` instead, or accept the risk after checking the EG915U's absolute maximum ratings on `ANT_GNSS`.

### M-4 — LTE from USB power is marginal

**Refs:** D12, U20

With USB-C only, `TPS_PWR` ≈ 4.6–4.7 V. The TPS54540B's minimum input is 4.5 V and it must deliver 3.8 V at up to 2 A during LTE transmit. That leaves ~0.8 V of headroom for the switch, inductor DCR, and catch diode — not enough for a 2 A pulse.

**Consequence:** `+3V8` will sag or drop out during LTE transmit when running on USB power alone. The module may brown out or reset.

**Action:** for bench LTE testing, use a 12 V battery or a bench supply on `+12V_BAT`. Document this limitation clearly. For production, USB is a flashing/debug interface only, so this is acceptable — but the bring-up procedure must not assume LTE works on USB power.

### M-5 — MT3608 setpoint is undocumented

**Refs:** U7, J4

The boost converter's output voltage is set by an on-module trim pot that is not part of the schematic. A boost converter cannot regulate below its input, so with a 9.0–12.6 V battery the setpoint must be above 12.6 V (or the output simply follows the battery minus a diode drop).

**Action:** measure and document the setpoint on the assembly drawing. Verify the attached sensor's maximum input voltage. Consider replacing the module with a fixed-setpoint part (or a buck-boost) in the next revision.

### M-6 — No on-board charger

The battery can only be charged externally. USB-C and FTDI provide board power but cannot charge the pack (D2 is reverse-biased at 12 V).

**Action:** document the external charging procedure, or add a 3S charger (e.g. BQ25798 or a dedicated 3S CC/CV charger) in the next revision. This is a significant field-operations limitation for a battery-powered node.

### M-7 — BMS bypass switches defeat protection

**Refs:** S3, S4

Closing S3 or S4 removes the BMS protection FETs from the circuit.

**Action:** label clearly on the silkscreen and in the assembly notes. Consider replacing them with solder jumpers (normally open) so they cannot be closed accidentally in the field.

### M-8 — RF band must be confirmed against the system

The Node's LoRa radio is a **2.4 GHz** E28-2G4M27SX (SX1281). The Gateway documentation specifies a **900 MHz** E22-900M30S. **These two radios cannot communicate.** If the Node is intended to reach the Gateway over LoRa, this is a system-level blocker.

Two possibilities:

1. The Node uses LTE as its only backhaul, and the 2.4 GHz radio is for a local sensor mesh with a different concentrator. In that case the design is coherent, but the Gateway is not the peer.
2. The Node is meant to be a Gateway peer, and the wrong module was placed.

**Action:** confirm the intended network topology. If peer-to-peer with the Gateway is required, change the module to an E22-900M-series part (and re-tune the antenna and matching).

### M-9 — 2.4 GHz output power exceeds most regulatory limits

The E28-2G4M27SX is capable of +27 dBm (500 mW) conducted. In Algeria and under ETSI EN 300 328, the 2.4 GHz band is limited to **+20 dBm EIRP** (100 mW). Even accounting for cable loss, +27 dBm conducted plus any antenna gain is well over the limit.

**Action:** configure the SX1281 for ≤ +18 dBm conducted (leaving headroom for a 2 dBi antenna to stay under 20 dBm EIRP), and document the regulatory limit in the firmware configuration. Note that this also cuts the PA current significantly, which helps the power budget.

## 11.3 Low Severity

### L-1 — U10 power-good is grounded

R4 (0 Ω) ties U10's PG pin to GND. PG is open-drain so this is electrically harmless, but it wastes the ability to sense when `+3.3V` is actually valid.

**Action:** route PG to a spare GPIO so firmware can wait for a real power-good rather than a fixed delay. The only free pins are **IO45 and IO46**, and both must be **low at reset** (IO45 selects `VDD_SPI`, IO46 is a boot-mode strap) — so **do not** fit an external pull-up on either. Instead wire PG (open-drain) directly to **IO46**, which is already marked *no-connect* in the 9 Dec 2026 artwork, and enable the ESP32-S3's **internal pull-up in firmware after boot**. At reset the pin stays low because nothing drives it and the internal pull-down dominates; once the application runs, the internal pull-up lets PG read high. Requires a schematic change.

### L-2 — Schematic notes are stale

- Note [25]: *"D_SEL connected to the ground = SPI activated"* — but `D_SEL` is pulled **up** for I2C.
- Note [4]: *"backup plan (J9, J10) in case of BMS failure"* — the actual bypass is S3/S4; J9/J10 do not exist on this board.
- Note [23]: *"GPIO0, 3, 45, or 46"* — this is a strapping-pin reminder. IO45 and IO46 are indeed both floating in the current artwork; IO46 carries the sensor enable only on the hand-reworked prototype.

**Action:** correct the notes; they will mislead the next engineer.

### L-3 — GNSS PPS is not routed

`TIMEPULSE` is unconnected. Without PPS the node cannot discipline its clock to GNSS time, and without a 32.768 kHz crystal the RTC drifts.

**Action:** route PPS to a free GPIO in the next revision. **IO46** is the best candidate: it is free and already *no-connect* in the current artwork, and PPS comes from a module whose rail (`VCC_GPS_SW`) is off at reset, so the line is low through the boot strap — exactly the level IO46 requires. **IO45** also works but is the `VDD_SPI` strap, so it is the less attractive of the two. (On the hand-reworked prototype IO46 is taken by the sensor enable and IO47 is the spare; that does not matter, because the next revision follows the artwork, not the prototype.)

### L-4 — EN RC is short

C5 + C10 = 20 nF with R7 10 kΩ gives τ = 0.2 ms (≈1 ms to 99 %). Espressif's reference uses 1 µF for ~10 ms of supply settling.

**Action:** increase C5 to 1 µF if you observe flaky boot behaviour, especially at low temperature or low battery.

### L-5 — `RESET_N` has no external pull-up

U19 pin 17 relies on the module's internal pull-up. Verify on the bench that the reset line idles at 1.8 V. If not, add a 10 kΩ to `VDD_EXT`.

### L-6 — `PWRKEY` tied low

R51 220 Ω to GND means the module auto-boots with `+3V8` and cannot be powered down via PWRKEY. Use `AT+QPOWD` followed by dropping `EN_LTE`.

### L-7 — Unused strapping pins are floating

In the current artwork **both IO45 and IO46 are unconnected**. They have internal pulls, but adding 10 kΩ to the default level costs nothing and removes a class of boot-mode surprises in a humid, noisy agricultural enclosure. On the hand-reworked prototype IO46 is already held low by R53 (it carries the sensor enable there), so only IO45 needs the resistor on that board.

### L-8 — Module variant unspecified

See §6.2. The ESP32-S3-WROOM-1 ordering code must be fixed, and the octal-PSRAM conflict with IO37 must be checked.

### L-9 — GNSS backup cell is drained during every sleep

**Refs:** D6, B4

`V_BCKP` is diode-OR'd from the **gated** `+3.3V` rail and the backup cell, so the cell supplies the NEO-M9N backup domain for the entire sleep period (15–30 µA), not just when the main pack is disconnected. A CR2032-class cell lasts roughly a year under that duty cycle, making it a consumable on a node expected to sleep for months.

**Action:** move D6's `+3.3V` anode to `+3.3V_ESP` (always on) so the cell is only used when the main pack is removed. The backup domain then draws ~25 µA from the main pack during sleep — about 7 % on top of the 330 µA budget, and far cheaper than an annual cell swap. Alternatively fit a rechargeable ML-series cell and trickle-charge it from `+3.3V`.

## 11.4 Informational

| # | Observation |
|---|---|
| I-1 | USB-C CC pulldowns are 5.5 kΩ instead of 5.1 kΩ. Within the ±20 % tolerance, but slightly high. |
| I-2 | TP19's value field says `+3.3V_GPS` while the net is `VCC_GPS_SW`; TP22 duplicates TP19 on the same net. |
| I-3 | TP26, TP27, and TP28 all measure `+3V8`. |
| I-4 | Silkscreen says "Node Board V2." for a V1.2 design. |
| I-5 | Q1/Q2 are SS8050 on BC847/BC846 footprints; D14 is SS54 on an SS34 footprint. Electrically fine, but the BOM and footprint families disagree. |
| I-6 | D1 (power LED) is on the gated `+3.3V` rail, so it doubles as a sleep indicator. Nice touch. |
| I-7 | R3 (10 kΩ) is a permanent bleeder on `+3V8` — 0.38 mA whenever LTE is powered. It ensures a clean power-down; keep it, but be aware of the cost. |
| I-8 | 33 pF caps on three SIM lines (C59–C61) eat into the ISO 7816 50 pF load budget. |
| I-9 | RS-485 failsafe bias (47 kΩ/47 kΩ) is weak (~4 mV differential). Adequate for short buses; increase for long ones. |
| I-10 | RS-485 TVS diodes (D7, D8, D9) have no assigned part number and use a generic `D_TVS_Small` symbol — as do D17/D18 (debug UART) and D19 (`VDD_EXT`). Specify parts with appropriate standoff voltages; SM712 is the usual choice for RS-485. |
| I-11 | `Battery_Level` has no filter capacitor. |
| I-12 | Title block is empty in both the schematic and the PCB. |

---

# 12. Bring-Up Checklist

Ordered so that no step damages the next.

## 12.1 Before Power

1. **Do not populate C66, C67, C80, C81** (Finding H-1). If the boards are already assembled, remove them.
2. **U1 can now be populated.** The data wires are correct in both the artwork and the prototype, so the default SPI2 mapping applies and no pin override is needed. Only an original V1.2 board (pre-9 Dec 2026) still needs the corrected assignment from Finding H-2. IO11/IO13 are inputs from reset, so an unconfigured bus is harmless; the danger is demo firmware that initialises SPI with the wrong pin roles.
3. Inspect for solder bridges on the 0.5 mm-pitch EG915U and the ESP32 module.
4. Verify no short from `+12V_BAT` to GND, `+3.3V` to GND, `+3.3V_ESP` to GND, `+3V8` to GND.
5. Set **SW2 = OFF**, **S2 = TEST**, **S3 = OPEN**, **S4 = OPEN**.

## 12.2 First Power (Bench Supply, Current-Limited)

6. Connect a **current-limited 12.0 V supply** (limit 300 mA) to `+12V_BAT` with SW2 off. Verify < 1 mA (BMS quiescent only).
7. Switch **SW2 = ON**. With S2 = TEST, expect the board to come up fully.
8. Measure in order:
   - `TPS_PWR` ≈ 12.0 V (minus D2 drop, so ~11.7 V)
   - `+3.3V_ESP` = 3.31 V ± 2 % (TP15)
   - `+3.3V` = 3.31 V ± 2 % (TP20)
   - `+3V8` = 3.80 V ± 3 % (TP26/27/28)
   - `VDD_EXT` = 1.8 V (TP25) once the LTE module boots
   - `VCC_LORA`, `VCC_GPS_SW`, `VCC_MAX_SW` ≈ 3.3 V
   - `VCC_MT3608` ≈ 12 V; `VCC_SENSOR1` = the configured boost setpoint
9. Check current draw: with everything idle but powered, expect 100–250 mA (LTE registered, GNSS acquiring).

## 12.3 Flashing

10. Connect a **5 V** USB-UART adapter to J12 (or use USB-C for native USB).
11. Verify auto-reset: esptool should reset the chip without pressing buttons.
12. Flash a minimal blink sketch. Confirm the board enumerates on USB-C as a CDC device.

## 12.4 Deep-Sleep Validation

13. Set **S2 = ESP**.
14. Flash the sleep firmware from §5.5.
15. Confirm that after `esp_deep_sleep_start()`:
    - TP14 (`/EN_TPS`) = 0 V
    - TP20 (`+3.3V`) falls to 0 V (allow ~200 ms for the 220 µF to discharge)
    - TP15 (`+3.3V_ESP`) stays at 3.31 V
    - TP26/27/28 (`+3V8`) fall to 0 V
    - D1 (Power LED) is **off**
16. Measure supply current. Expected: **≈ 330 µA** regardless of S1 position (the divider dominates; S1's resistors carry no current into a high-Z input). If you read ~60 µA extra, an internal pull is enabled on IO1 against the selected rail.
17. Toggle S1. Confirm the board wakes and that `esp_sleep_get_wakeup_cause()` returns `ESP_SLEEP_WAKEUP_EXT1` and `gpio_get_level(IO1)` matches the switch position.
18. Confirm that on wake, `+3.3V` comes back up within 10 ms of IO7 going high.

## 12.5 Radio Validation

19. **GNSS:** connect an **active** GNSS antenna to J3 and confirm I2C communication on IO8/IO9 at address 0x42 and a fix within 60 s outdoors. Measure the bias at the J3 centre pin (should be ~3.3 V through R22) and confirm the antenna draws its specified bias current. A passive antenna will also work, but the bias voltage remains present on the coax.
20. **LTE:** insert a SIM, power the board from a battery (not USB — see M-4), and confirm `AT` responds on IO4/IO5 at 115200 baud. Check `STATUS` on IO37 with a scope for a clean 0/1.8 V waveform — if it sits mid-rail, apply Finding M-1.
21. **RS-485:** connect a known-good sensor on J4, enable `VCC_MAX_SW`, and confirm bidirectional traffic at the sensor's baud rate.
22. **LoRa:** continuity-check the data pair first (U1-3 → IO13, U1-4 → IO11, and no cross-connection), then build with the **default** SPI2 mapping — no H-2 override. Confirm `BUSY` deasserts, read the SX1281 `GetStatus` register at ≤ 10 MHz, then verify a TX/RX exchange. The LoRa antenna is **not** brought out to an SMA — U1 has no antenna pin in the netlist, so it uses the module's own U.FL/IPEX connector. Verify at the module, not at J3/J5/J6.

## 12.6 Battery

23. With a fully charged pack, measure the divider midpoint with a DMM (expect ≈ 3.15 V at 12.6 V). The tap is on **IO2 / ADC1_CH1** in both the artwork and the prototype, so read it with the ADC (12 dB attenuation) and compare against the DMM. A full pack sits at the top of the 12 dB range and may clip; change R21 to 33 kΩ when convenient (H-3). Only an original V1.2 board (pre-9 Dec 2026) has the tap on IO47, which has no ADC — there the external ADC or comparator options in H-3 apply.
24. Confirm which pin drives the sensor boost on the board in hand: **IO47** on the artwork, **IO46** on the hand-reworked prototype (TP21 is the probe on both). With the boost off, `VCC_SENSOR1` must be 0 V; drive the pin high and confirm the rail comes up.
25. Disconnect the pack, connect USB-C, and confirm the board runs (with the M-4 caveat for LTE).
26. Verify that with the pack connected and USB plugged in, no current flows *into* the pack (D2 should be reverse-biased).

---

# 13. Revision History

| Rev | Date | Changes |
|---|---|---|
| V1.2 | — | Current design. 4-layer, ESP32-S3, EG915U LTE, NEO-M9N, E28 2.4 GHz LoRa, MAX3485 RS-485, ESP-gated 3.3 V peripheral rail. Artwork as originally issued: `Battery_Level` on IO47 (no ADC), SPI data pair crossed at the module, `ESP_to_SENSOR1` on IO2. |
| V1.2-R | Dec 2026 | **Prototype rework — hand modification.** LoRa SPI data pair swapped at the module end (U1 pin 3 → IO13, U1 pin 4 → IO11); `Battery_Level` moved from IO47 to IO2 (ADC1_CH1); `ESP_to_SENSOR1` moved from IO2 to **IO46**. Details in §6.3; findings H-2 and H-3. |
| V1.2 rev B | 9 Dec 2026 | **Rework folded into the artwork and re-routed.** Schematic and PCB re-saved: `Battery_Level` → **IO2**, `ESP_to_SENSOR1` → **IO47**, LoRa data pair untangled at the module (`MISO_TX` → IO13, `MOSI_RX` → IO11). IO46 marked *no-connect*. 1,829 tracks / 399 vias. The prototype still differs in one pin (sensor enable on IO46). Details in §6.3. |
| V1.1 | — | (Not documented in this file.) |
| V1.0 | — | (Not documented in this file.) |

> The design files contain no revision history or change log. Recommend adding one to the schematic title block.

---

# 14. References

| Component | Datasheet |
|---|---|
| ESP32-S3-WROOM-1 | https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf |
| ESP32-S3 TRM | https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf |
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
| ESP-IDF GPIO & RTC GPIO | https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/gpio.html |
| ESP-IDF ADC oneshot API | https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/adc/adc_oneshot.html |

---

*End of document.*
