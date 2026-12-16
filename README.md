# Low-leakage 64-bit register file in 45 nm

A register file with 8 registers of 8 bits that cuts leakage when registers are idle. Taken from transistor schematic to a layout in a 40-pad frame. The idea comes from a published 32 nm design [1]; this project implements it with full layout in the Cadence GPDK 45 nm kit.

The process kit is licensed, so this page gives results only. It contains no schematics, layouts, netlists or kit files.

## How it works

| Mode | What happens | Data |
| --- | --- | --- |
| Work | Normal read and write | Kept |
| Drowsy | A footer transistor turns off, so the cell ground rises and leakage falls | Kept |
| Dead | A short pulse clears the cell before the footer turns off | Cleared |

## Results after layout

Conditions: 1.0 V, 27 C, typical corner.

| Quantity | Result |
| --- | --- |
| Leakage saving, drowsy mode, stored 1 | 27.9% |
| Leakage saving, dead mode, stored 1 | 55.4% |
| Wakeup time | 173 ps |
| Clear time | 13.7 ps |
| Retention margin | At least 0.42 V |
| Core | 729 transistors, 29.68 x 30.55 um |

## What I learned

Layout slowed writes, wakeup and clearing, but changed the leakage savings by 3 percentage points or less. Total savings are below the published result because most leakage here flows through the read and precharge transistors, which the footer does not control.

## Limits

- One corner and one temperature; no Monte Carlo analysis.
- Checked by simulation, DRC and LVS. The chip was not fabricated.
- One DRC result inside a vendor pad cell was waived, and the chip-level LVS netlist was corrected for pad cell issues.

## Reference

[1] N. Gong, J. Wang, S. Jiang and R. Sridhar, "TM-RF: Aging-Aware Power-Efficient Register File Design for Modern Microprocessors," IEEE Transactions on VLSI Systems, 2015.
