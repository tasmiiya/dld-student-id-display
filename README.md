# Digital Logic Circuit — Proteus ISIS Project

A digital electronics simulation built in **Proteus ISIS**, implementing a combinational and sequential logic circuit using standard TTL 74-series ICs. The schematic includes real-time simulation with virtual test instruments and animated LED output indicators.

---

## Project File

| File | Description |
|------|-------------|
| `FINALDONEEEE__1_.pdsprj` | Proteus ISIS project file (schematic + simulation config) |

> Requires **Proteus Design Suite** (ISIS schematic editor) to open and run.

---

## Components Used

### ICs / Logic Gates
| Component | Part Number | Description |
|-----------|-------------|-------------|
| JK Flip-Flop | 74LS76 | Dual JK Flip-Flops with Set and Reset |
| AND Gate | 74LS08 | Quadruple 2-Input Positive-AND Gates |
| OR Gate | 74LS32 | Quad 2-Input Positive-OR Gates |
| AND (primitive) | AND | Simple 2-Input AND Gate |
| OR (primitive) | OR | Simple 2-Input OR Gate |
| NOT (primitive) | NOT | Simple Digital Inverter |
| XOR (primitive) | XOR | Simple 2-Input XOR Gate |

### Output Indicators
- **8× Red LEDs** (`LED_RED_0` through `LED_RED_7`) — animated digital output display

### Virtual Instruments
- Oscilloscope
- Logic Analyser
- Pattern Generator
- Signal Generator
- DC Voltmeter & DC Ammeter
- AC Voltmeter & AC Ammeter
- Counter/Timer

---

## How to Open & Simulate

1. Open **Proteus ISIS** (version 8.x or later recommended).
2. Go to **File → Open Project** and select `FINALDONEEEE__1_.pdsprj`.
3. The schematic will load on the `ROOT` sheet.
4. Click the **Play (▶)** button at the bottom-left to start the simulation.
5. Observe the LED outputs and use the virtual instruments to probe signals.

---

## Circuit Overview

The circuit combines **combinational logic** (AND, OR, NOT, XOR gates) with **sequential logic** (JK flip-flops) to produce a clocked digital system. The 8 LEDs provide a visual binary readout of the circuit's state or output.

A clock signal drives the JK flip-flop stages, with gate logic controlling the J and K inputs to define the sequence or logic function implemented.

---

## Notes

- Power rails: **VCC (Pin 14 / Pin 5)** and **GND (Pin 13 / Pin 7)** per TTL standard pinouts.
- Clock frequency is configured in the simulation properties.
- All simulation data (probes, instrument settings) is embedded in the project file.
