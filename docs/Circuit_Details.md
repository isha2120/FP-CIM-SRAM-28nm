# Circuit Details

Extension of the [README](../README.md) of the FP-CIM replication. This document gives the schematic, operation and verification waveform of every block, in the order of the signal path. The README has the summary and results, and the [presentation](FP_SRAM_CIM_Presentation.pdf) places each schematic next to the corresponding figure of [1].

Every schematic and waveform here is our own Cadence Virtuoso schematic or Spectre simulation. Circuits defined in [1] are marked with the figure of [1] they implement; figures of [1] are not reproduced.

## Circuits from [1]

Each circuit in this section is defined in [1]. The schematic shown is our transistor-level implementation in Cadence Virtuoso.

### 10T shiftable SRAM cell [1, Fig. 3(b)]

<img src="../images/cadence/10t_cell.png" alt="Our 10T cell schematic" width="560">

- **Storage core.** Inverter M1/M7 has input QB' and output Q; inverter M2/M8 has input Q' and output QB.
- **Intracell switches.** M3 (gate SW1) connects Q to Q', and M4 (gate SW2) connects QB to QB'. With both on, the loop is closed and the cell holds its data.
- **Write access.** M5 connects BL to Q' and M6 connects BLB to QB' when WL is high. The loop is opened (SW1, SW2 off) while the bitlines set Q' and QB', so the write is contention-free [1].
- **Intercell switches.** M10 (gate LWL) between Q and LOUT, and M9 (gate RWL) between QB and ROUT, so data can be moved in either direction. Used in the MSA.
- **Shift.** Each shift is a 3-phase charge transfer [1, Fig. 6] driven by the global phases GA, GB and GSH.

Write timing, following the sequence of [1, Fig. 5]: write 1, keep 1, write 0, keep 0. Q' and QB' settle before SW1 and SW2 close, and no node is disturbed in the keep cycles.

<img src="../images/cadence/10t_write_sim.png" alt="Our 10T write simulation" width="560">

Shift timing, following [1, Fig. 6(c), (d)]. Each cycle moves every bit by one position, and the stored word 10101010 (Q<7>…Q<0>) is restored after 8 cycles.

<img src="../images/cadence/10t_shift_sim_a.png" alt="Our 10T shift simulation, first direction" width="560">
<img src="../images/cadence/10t_shift_sim_b.png" alt="Our 10T shift simulation, second direction" width="560">

### 9T shiftable SRAM cell [1, Fig. 3(a)]

<img src="../images/cadence/9t_cell.png" alt="Our 9T cell schematic" width="560">

The storage core, intracell switches and write access are identical to the 10T cell. A single intercell transistor, M9 (gate RWL), generates ROUT, so data moves in one direction only. The 9T cell is used in the WEA, SESA and MSRA, where one shift direction is enough. These cells are only written, held and shifted, and are never read through the bitlines.

One 8-bit row used for the WEA and SESA, with right-shiftable 9T cells and write drivers. The write driver circuit was provided by the course TAs.

<img src="../images/cadence/9t_row_with_write_driver.png" alt="Our 9T row with write drivers" width="560">

Write and right-shift timing, with the same four-step write as the 10T cell and the same three shift phases.

<img src="../images/cadence/9t_write_shift_sim.png" alt="Our 9T write and shift simulation" width="560">

### Hold static noise margin

Butterfly curves of our 9T and 10T cells at TT, 0.9 V. HSNM = 335.3 mV for the 9T cell and 335.9 mV for the 10T cell, against 321.1 mV (10T, Monte Carlo mean) reported in [1].

| 9T | 10T |
|---|---|
| <img src="../images/cadence/9t_butterfly.png" alt="9T butterfly" width="400"> | <img src="../images/cadence/10t_butterfly.png" alt="10T butterfly" width="400"> |

### CAN unit of the maximum and midrange search circuit [1, Fig. 10(a)]

<img src="../images/cadence/can_unit_with_keeper.png" alt="Our CAN unit with the buffer and keeper" width="560">

- **Inputs.** Exponent sums read MSB first from the ping-pong units.
- **Comparing unit.** A precharged line (PRE) on which every candidate row applies its current bit (LOG) through EN-controlled transistors.
- **Exclusion.** When 1 and 0 both occur at a bit position, the rows with 0 are excluded (CAN = 0) [1, Fig. 10(b)].
- **Output.** The maximum exponent sum, MAX.

**Leakage failure and our fix.** The LOG node of each row is left floating until all 8 bits of that row have been compared. Because it is not held at VDD it slowly discharges, and once it falls below the threshold of the AND gate it forces CAN = 0, which eliminates a row too early and gives a wrong MAX. We added a buffer (two inverters) and a weak PMOS keeper (W = 100 nm, L = 60 nm) to hold the node. This modification is ours and is not part of [1].

| Without keeper: LOG discharges, CAN = 0 from 50 to 60 ns instead of 1 | With keeper: no discharge, CAN = 1 from 50 to 60 ns |
|---|---|
| <img src="../images/cadence/can_waveform_before_fix.png" alt="Before fix" width="400"> | <img src="../images/cadence/can_waveform_after_fix.png" alt="After fix" width="400"> |

### Ping-pong unit [1, Fig. 11(a)]

A LIFO register pair that receives each exponent-sum bit LSB first and returns it MSB first for the search.

<img src="../images/cadence/ping_pong.png" alt="Our ping-pong unit" width="560">
<img src="../images/cadence/ping_pong_sim.png" alt="Our ping-pong verification" width="560">

### Maximum exponent-sum search circuit [1, Fig. 10(a)]

One row (the "normalizer"), consisting of the bit-serial full adder, the ping-pong unit and the CAN unit:

<img src="../images/cadence/max_search_row.png" alt="Our maximum search circuit, one row" width="560">

One block of 4 rows:

<img src="../images/cadence/max_search_4rows.png" alt="Our maximum search circuit, 4 rows" width="560">

Verification with the search process of [1, Fig. 10(b)]. Inputs SUM0 = 1011, SUM1 = 0111, SUM2 = 1011, SUM3 = 1010. SUM1 is excluded in cycle 2 and SUM3 in cycle 5, giving MAX = 1011.

<img src="../images/cadence/max_search_sim.png" alt="Our maximum search simulation" width="560">

### Mantissa shift array (MSA) and MSRA [1, Fig. 2]

Bits 0–7 are 10T cells and bits 8–11 are left-shiftable 9T MSRA cells (LWL passes Q to LOUT, left shift only). The left chain runs from L_shift of bit k to G1 of bit k + 1 and continues into the MSRA, and the right chain runs from R_shift of bit k + 1 to G2 of bit k. Each column has a write driver, and the write enable is the OR of the word lines.

<img src="../images/cadence/msa_msra.png" alt="Our MSA with MSRA" width="560">
<img src="../images/cadence/msa_wen.png" alt="Our MSA write-enable logic" width="560">

| MSA write | MSA shift |
|---|---|
| <img src="../images/cadence/msa_write_sim.png" alt="MSA write simulation" width="400"> | <img src="../images/cadence/msa_shift_sim.png" alt="MSA shift simulation" width="400"> |

### Weight Exponent Array (`WEA_4X8_Array`) [1, Fig. 2]

4 rows × 8 bits of right-shiftable 9T cells with write drivers in each row. WE_r is written once through BL/BLB before the MAC. During exponent addition each row rotates right and Q0 feeds the adder LSB first, so after 8 shifts WE is back in its original cells.

| Full array | One row |
|---|---|
| <img src="../images/cadence/wea_array.png" alt="WEA array" width="400"> | <img src="../images/cadence/wea_row.png" alt="WEA row" width="400"> |

### Sum-of-Exponent Array (`SESA_4x8`) [1, Fig. 2]

Each row (`SESA_row`) is a right-shift chain of 8 9T cells, driven at its input end by `P3_SesaIn`. A new sum bit is shifted in every cycle, so after 8 cycles row r holds ES_r = IE_r + WE_r with no bitline write or read. During the alignment load the SESA shifts ES out LSB first into the row subtractor.

<img src="../images/cadence/sesa_row.png" alt="Our SESA row" width="560">
<img src="../images/cadence/sesa_array.png" alt="Our SESA, 4 rows" width="560">

## Circuits Added in This Implementation

[1] specifies the midrange subtraction, shift counting and accumulation at block level. The following circuits are our own transistor-level designs for these functions.

### MAX register and midrange (`P3_SerSub`)

- **MAX register.** A second ping-pong unit stores the MAX bits MSB first and replays them LSB first.
- **`P3_SerSub`.** Bit-serial subtractor, D = A − B one bit per cycle, LSB first; RST clears the borrow.
- **Midrange.** MID = MAX − 4, with B = 00000100 applied serially.
- **Per row.** d_r = ES_r − MID while the SESA shifts ES out; the sign and |d| go to the shift counter.

| Bit-serial subtractor | MAX register |
|---|---|
| <img src="../images/cadence/serial_subtractor.png" alt="Serial subtractor" width="400"> | <img src="../images/cadence/max_register.png" alt="MAX register" width="400"> |

### Per-row shift counter (`P3_ShiftCtl`)

`P3_CntBit` is a loadable down-counter bit and `P3_CntStage` chains them into a 3-bit count. |d| is loaded with a cap of 4; d > 0 sets ENL (left) and d < 0 sets ENR (right); d < −4 sets the ZERO flag. Each shift cycle decrements the count, and shifting stops for that row at 0.

| Shift counter | Counter stage |
|---|---|
| <img src="../images/cadence/shift_counter.png" alt="Shift counter" width="400"> | <img src="../images/cadence/counter_stage.png" alt="Counter stage" width="400"> |

### Alignment unit (`P3_ShDrv`, `P3_RowCtl`, `P3_AlignCtrl`)

`P3_ShDrv` turns ENL/ENR and the global phases GA, GB and GSH into the MSA RWL, LWL, SW1 and SW2 of one row (writes go through WS1/WS2). `P3_RowCtl` combines the subtractor, shift counter and shift driver of one row, and `P3_AlignCtrl` combines the midrange finder with four row controllers into the complete alignment unit.

A row more than 4 below the midrange is zeroed and left out of the sum, so every row shifts at most 4 places. An 8-bit mantissa becomes exactly zero only after 8 right shifts, so this is an approximation. The resulting error is small because the row with the largest exponent is always shifted left by 4 into the MSRA, which agrees with the statement in [1, p. 4] that a shift of at most 4 does not significantly degrade accuracy in such neural-network workloads.

### Masking and adder tree (`P3_Acc`)

`P3_Mask12` clears the aligned mantissa of a row whose ZERO flag is set. The adder tree adds (row 0 + row 1) and (row 2 + row 3) with 12-bit ripple-carry adders and combines them with a 13-bit adder into ACC13..0. Four 12-bit inputs need 14 output bits (maximum 4 × 4095 = 16380).

<img src="../images/cadence/adder_tree.png" alt="Our adder tree" width="560">

### Full macro (`FP_CIM_Macro`)

The arrays sit in a row on top (WEA, SESA, MSA with MSRA) and the peripherals below (maximum search, MAX register, alignment control, adder tree), following the floor plan of [1, Fig. 2]. The inputs are the serial IE bits, the WE and M write data, the clock and the global phases GA, GB and GSH. The outputs are MAX, MID, the ZERO flag of each row and ACC13..0.

<img src="../images/cadence/full_macro_top.png" alt="Our full macro, arrays" width="560">
<img src="../images/cadence/full_macro_bottom.png" alt="Our full macro, peripherals" width="560">

## Block-Level Verification

| Testbench | Cases | Result |
|---|---|---|
| 10T cell | Write 1, keep 1, write 0, keep 0; 8-cycle shift ring of 10101010 | Word restored after 8 shifts |
| 9T cell | Write and right shift | Pass |
| 9T / 10T hold SNM (TT, 0.9 V) | Butterfly curve | 335.3 mV / 335.9 mV |
| Maximum search | SUM = 1011, 0111, 1011, 1010 | SUM1 excluded in cycle 2, SUM3 in cycle 5, MAX = 1011 |
| `P3_AlignCtrl` | 5 cases (maximum, minimum and average shifts, ZERO) | 0 mismatches |
| `P3_Acc` | 8 input patterns | 8 / 8 correct |

Exponent addition, SESA write-back and midrange:

<img src="../images/cadence/exp_add_midrange_sim.png" alt="Exponent addition and midrange simulation" width="560">

| Alignment control | Adder tree |
|---|---|
| <img src="../images/cadence/align_ctrl_sim.png" alt="Alignment control simulation" width="400"> | <img src="../images/cadence/adder_tree_sim.png" alt="Adder tree simulation" width="400"> |


## Reference

[1] Q. Zhao, F. Jiang, Y. Yang, J. Ge, M. Long, C. Duan and Z. Lin, "A 28-nm Floating-Point SRAM-CIM Macro With In-Array Shifting for Exponent Normalization and Mantissa Alignment Based on Exponent Midrange," *IEEE Transactions on Very Large Scale Integration (VLSI) Systems*, 2026. [doi:10.1109/TVLSI.2026.3731472](https://doi.org/10.1109/TVLSI.2026.3731472)
