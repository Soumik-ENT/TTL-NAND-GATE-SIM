# 2-Input TTL NAND Gate (Transistor-Level Simulation)

## Overview
Transistor-level simulation of a 2-input TTL-style NAND gate powered from a `5 V` supply (`Vth = 2.5 V`), featuring input switching transistors, a phase splitter, and a totem-pole output stage.

## Circuit & Truth Table Notes
- **Components:** `R1 = 4 kΩ`, `R2 = 1.6 kΩ`, `R3 = 1 kΩ`, `R4 = 100 Ω`, transistors `T1`–`T5`, diode `D2`, and `5 V` supply.
- **Captured State:** Both inputs at `H` (High) produce an output of `L` (Low).
- **Full NAND Truth Table:**
  - `L, L` → `H`
  - `L, H` → `H`
  - `H, L` → `H`
  - `H, H` → `L`

## Simulation Screenshot
![2-Input TTL NAND Gate Simulation](Screenshot_20261216-233323.jpg)
LINK : https://www.protosimulator.com/share?circuit-v2=TTL_NAND_1797443010574
