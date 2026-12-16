# Low-leakage 64-bit register file in 45 nm

A register file with 8 registers of 8 bits that cuts leakage when registers are idle. Taken from transistor schematic to a layout in a 40-pad frame. The idea comes from a published 32 nm design [1]; this project implements it with full layout in the Cadence GPDK 45 nm kit.

This page shows results and pictures only. It has no netlists, design files or process kit files.

## How it works

![Structure of the 11-transistor cell and its shared footer](images/cell_structure.png)

| Mode | What happens | Data |
| --- | --- | --- |
| Work | Normal read and write | Kept |
| Drowsy | A footer transistor turns off, so the cell ground rises and leakage falls | Kept |
| Dead | A short pulse clears the cell before the footer turns off | Cleared |

![Signals in work, drowsy and dead mode](images/three_modes.png)

## Results after layout

![Leakage savings from 1 to 64 bits, before and after layout](images/leakage_savings.png)

Conditions: 1.0 V, 27 C, typical corner.

| Quantity | Result |
| --- | --- |
| Leakage saving, drowsy mode, stored 1 | 27.9% |
| Leakage saving, dead mode, stored 1 | 55.4% |
| Wakeup time | 173 ps |
| Clear time | 13.7 ps |
| Retention margin | At least 0.42 V |
| Core | 729 transistors, 29.68 x 30.55 um |

## Layout

Bit cell, 11 transistors, 2.50 x 2.97 um:

![Bit cell schematic and layout](images/bit_cell_schematic_and_layout.png)

Four registers of 8 bits, 25.60 x 11.29 um:

![Layout of the 4x8 array](images/array_4x8_layout.png)

Full 64-bit core with write drivers, precharge and footer, 29.68 x 30.55 um:

![Layout of the 64-bit core](images/core_layout.png)

Core placed in the 40-pad frame, and a close view of its routing:

![Chip layout in the pad frame](images/chip_in_pad_frame.png)

![Core routed to the pads](images/core_routed_to_pads.png)

## Design flow

![Each block was checked before it was used in the next one](images/design_flow.png)

## What I learned

Layout slowed writes, wakeup and clearing, but changed the leakage savings by 3 percentage points or less. Total savings are below the published result because most leakage here flows through the read and precharge transistors, which the footer does not control.

## Limits

- One corner and one temperature; no Monte Carlo analysis.
- Checked by simulation, DRC and LVS. The chip was not fabricated.
- One DRC result inside a vendor pad cell was waived, and the chip-level LVS netlist was corrected for pad cell issues.

## Reference

[1] N. Gong, J. Wang, S. Jiang and R. Sridhar, "TM-RF: Aging-Aware Power-Efficient Register File Design for Modern Microprocessors," IEEE Transactions on VLSI Systems, 2015.
