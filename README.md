# Floating-Point SRAM Compute-in-Memory Macro (28 nm)

🗃️ Shiftable 9T/10T SRAM CIM macro with in-array exponent normalization and mantissa alignment | Cadence Virtuoso, Spectre, UMC 28 nm HPC CMOS PDK
📌 Prof. Joycee Mekie, IIT Gandhinagar
🗓️ Oct '26 – Nov '26
📄 Reference paper: [Q. Zhao et al., IEEE TVLSI 2026](https://doi.org/10.1109/TVLSI.2026.3731472) | [Project presentation (PDF)](docs/FP_SRAM_CIM_Presentation.pdf)

Transistor-level replication of a **28 nm BF16 Compute-in-Memory (CIM) SRAM macro**, based on *"A 28-nm Floating-Point SRAM-CIM Macro With In-Array Shifting for Exponent Normalization and Mantissa Alignment Based on Exponent Midrange"* (Q. Zhao, F. Jiang, Y. Yang, J. Ge, M. Long, C. Duan, Z. Lin, IEEE TVLSI 2026). The macro integrates **shiftable 9T/10T SRAM cell arrays** for in-memory exponent normalization and bidirectional mantissa alignment, so that no DFFs or shift registers are needed to move data.

Team: Ineesha Sankar and Anuj Choithani (all design, simulation and verification done jointly).

## Highlights

- Replicated a **28 nm BF16 CIM SRAM macro** (IEEE TVLSI 2026) at transistor level as a 4-row bank, integrating **shiftable 9T/10T SRAM cell arrays** for in-memory exponent normalization and bidirectional mantissa alignment.
- Verified the shiftable 9T/10T SRAM cells (**contention-free write**, 3-phase charge-transfer shift, **HSNM 335 mV**), the weight-exponent array, the exponent-sum array written only by in-array shifting, and the **maximum exponent-sum search** circuit (bit-serial adder, ping-pong LIFO unit, precharged CAN/comparator dynamic node).
- Designed the subtraction and **shift-control circuits**, using the reference exponent MID = MAX − 4 to limit mantissa alignment to **4 shift cycles**.
- Fixed a CAN dynamic-node **leakage failure** with a buffer and a weak PMOS keeper (W = 100 nm, L = 60 nm).
- Verified the full macro at TT/FF/SS/FS from −40 to 125 °C at 150 MHz and up to 1 GHz at TT, and traced the SF-corner failure to the CAN discharge path.

## Background

A neural-network layer is dominated by multiply-accumulate (MAC) operations. In a von Neumann system the weights move between memory and a separate processing unit, and this data movement limits speed and dominates energy. In compute-in-memory, the SRAM array that stores the weights also forms the products and their sum. Integer CIM adds the products of a column directly, since all of them share one scale. In floating point every product carries its own exponent, so the products must be aligned before they are added, and providing this alignment at low area cost is the purpose of FP-CIM.

The paper introduces three ideas.

- **SIMENP** (shifting-in-memory exponent normalization). 9T cells shift the weight exponents inside the array into bit-serial exponent adders, and the sums are stored in another array of 9T cells.
- **SIMMAP** (shifting-in-memory mantissa alignment). 10T cells shift the mantissas left or right inside the array.
- **Midrange reference**. Aligning to the maximum exponent sum minus 4, instead of the maximum, halves the alignment cycles from 8 to 4.

## Macro Architecture

![Macro architecture, paper and our implementation](images/architecture.jpg)

| Block | Paper | This implementation |
|---|---|---|
| Organisation | 16 banks, each 64 rows × 36 columns | 1 bank, 4 rows × 28 columns |
| WEA (weight exponents) | 8 columns, 9T | `WEA_4X8_Array`, 4 × 8 right-shiftable 9T |
| SESA (exponent sums) | 8 columns, 9T | `SESA_4x8`, 4 × 8 right-shiftable 9T, written only by shifting |
| MSA + MSRA (mantissas) | 8 columns 10T + 4 columns 9T | 8 columns 10T + 4 columns left-shiftable 9T |
| WMSA (mantissa product) | Product formed in the array | Not used, the 8-bit product is precomputed and written into the MSA |
| Exponent normalizer | Midrange search and subtraction counter | Maximum search, MAX register, bit-serial subtractor, shift counter per row |
| Adder tree | Adds 64 aligned 12-bit mantissas | Adds 4 aligned 12-bit mantissas into a 14-bit ACC |
| Process and clock | 28 nm, 150–730 MHz | UMC 28 nm HPC, 0.9 V, 150 MHz nominal |

## Computation Flow

1. **Write.** The weight exponent WE_r is written into WEA row r, and the mantissa product M_r (8 bits, MSRA cleared) into MSA row r.
2. **Carry clear.** One cycle with ADDEN = 0 and IE = 0.
3. **Exponent addition (8 cycles).** ES_r = IE_r + WE_r is formed bit-serially, LSB first. The WEA shifts WE out of Q0, and each sum bit passes through the ping-pong unit and is shifted into the SESA, with no bitline read.
4. **Maximum search (8 cycles).** MSB first, the OR output of the CAN cells gives each bit of MAX, which is stored in the MAX register.
5. **Alignment load (8 cycles).** MAX is replayed LSB first, and MID = MAX − 4 and d_r = ES_r − MID are computed serially while the SESA shifts ES out.
6. **Shift (4 cycles).** Rows with d > 0 shift left into the MSRA, rows with d < 0 shift right. |d| is capped at 4, and d < −4 sets the ZERO flag, which masks the row.
7. **Accumulate.** The adder tree sums the aligned mantissas into a 14-bit ACC, and the result is ACC × 2^MID.

Exponent addition (8 cycles) and alignment (4 cycles) take the same number of cycles as in the paper. The maximum search and the difference computation are bit-serial and not pipelined here, so one MAC takes 29 cycles after the writes.

## Circuits

### Shiftable SRAM cells

- **10T cell.** Two cross-coupled inverters whose loop is closed by the intracell switches M3 (SW1) and M4 (SW2), write access transistors M5 and M6 on BL/BLB, and two intercell switches, M10 (LWL) to LOUT and M9 (RWL) to ROUT, so data can move in either direction. Used in the MSA.
- **9T cell.** The same storage core and write access, with a single intercell switch, so data moves in one direction only. Used in the WEA, SESA and MSRA, where one shift direction is enough. These cells are only written, held and shifted, and are never read through the bitlines.
- Each shift is a 3-phase charge transfer driven by the global phases GA, GB and GSH, and the write is contention-free because the inverter loop is opened (SW1, SW2 off) while the bitlines set Q' and QB'.

![Butterfly curves of the 9T and 10T cells](images/snm_butterfly.jpg)

### Arrays

- **Weight Exponent Array (`WEA_4X8_Array`).** 4 rows × 8 bits of right-shiftable 9T cells with write drivers. WE_r is written once through BL/BLB; during exponent addition each row rotates right and Q0 feeds the adder LSB first, so after 8 shifts WE is back in its original cells.
- **Sum-of-Exponent Array (`SESA_4x8`).** Each row is a right-shift chain of 8 9T cells driven at its input end by `P3_SesaIn`. A new sum bit is shifted in every cycle, so after 8 cycles row r holds ES_r with no bitline write or read. During the alignment load the SESA shifts ES out LSB first into the row subtractor.
- **Mantissa Shift Array with MSRA (4 × 12).** Bits 0–7 are 10T cells and bits 8–11 are left-shiftable 9T MSRA cells. The left chain continues from bit 7 into the MSRA, which holds the bits of a mantissa shifted left by up to 4 places.

### Maximum and midrange search

- **CAN unit.** A precharged comparing line on which every candidate row applies its current exponent-sum bit, MSB first. When both 1 and 0 occur at a bit position, the rows with 0 are excluded (CAN = 0), and the surviving rows give MAX.
- **Ping-pong unit.** A LIFO register pair that receives each exponent-sum bit LSB first and returns it MSB first for the search. A second ping-pong unit is used as the MAX register, storing MAX MSB first and replaying it LSB first.

![CAN unit with the keeper fix and waveforms before and after](images/can_keeper_fix.jpg)

**Leakage failure and fix.** The LOG node of each row is left floating until all 8 bits of that row have been compared. Because it is not held at VDD it slowly discharges, and once it falls below the threshold of the AND gate it forces CAN = 0, which eliminates a row too early and gives a wrong MAX. A buffer (two inverters) and a weak PMOS keeper (W = 100 nm, L = 60 nm) hold the node, and CAN then stays at 1 for the full comparison.

### Midrange and shift control

- **`P3_SerSub`.** Bit-serial subtractor, one bit per cycle, LSB first. It forms MID = MAX − 4 and, for each row, d_r = ES_r − MID while the SESA shifts ES out.
- **`P3_ShiftCtl`.** Per-row loadable 3-bit down-counter (`P3_CntBit`, `P3_CntStage`). |d| is loaded with a cap of 4, d > 0 sets ENL (left) and d < 0 sets ENR (right), and d < −4 sets the ZERO flag. The count decrements every shift cycle and shifting stops for that row at 0.
- **`P3_ShDrv`, `P3_RowCtl`, `P3_AlignCtrl`.** Convert ENL/ENR and the global phases into the MSA RWL, LWL, SW1 and SW2 of each row, and combine the midrange finder with four row controllers into the complete alignment unit.

A row more than 4 below the midrange is zeroed and left out of the sum, so every row shifts at most 4 places. An 8-bit mantissa becomes exactly zero only after 8 right shifts, so this is an approximation. The resulting error is small because the row with the largest exponent is always shifted left by 4 into the MSRA, which matches the paper's observation that a shift of at most 4 does not significantly degrade accuracy in such neural-network workloads.

### Accumulation

`P3_Mask12` clears the aligned mantissa of a row whose ZERO flag is set. The adder tree adds (row 0 + row 1) and (row 2 + row 3) with 12-bit ripple-carry adders and then combines them with a 13-bit adder into ACC13..0. Four 12-bit inputs need 14 output bits (maximum 4 × 4095 = 16380).

### Full macro (`FP_CIM_Macro`)

![Full macro schematic](images/full_macro.jpg)

The arrays sit in a row on top (WEA, SESA, MSA with MSRA) and the peripherals below (maximum search, MAX register, alignment control, adder tree), following Fig. 2 of the paper. The inputs are the serial IE bits, the WE and M write data, the clock and the global phases GA, GB and GSH. The outputs are MAX, MID, the ZERO flag of each row and ACC13..0.

## Verification

### Block level

| Testbench | Cases | Result |
|---|---|---|
| 10T cell | Write 1, keep 1, write 0, keep 0; 8-cycle shift ring of 10101010 | Word restored after 8 shifts |
| 9T cell | Write and right shift | Pass |
| 9T / 10T hold SNM (TT, 0.9 V) | Butterfly curve | 335.3 mV / 335.9 mV |
| Maximum search | SUM = 1011, 0111, 1011, 1010 | SUM1 excluded in cycle 2, SUM3 in cycle 5, MAX = 1011 |
| `P3_AlignCtrl` | 5 cases (maximum, minimum and average shifts, ZERO) | 0 mismatches |
| `P3_Acc` | 8 input patterns | 8 / 8 correct |

### Full chain (`TB_FP_CIM_Macro`)

![Worked example, test case 1](images/worked_example.jpg)

| Case | IE (r0..r3) | WE (r0..r3) | M (r0..r3) | MAX / MID | d (r0..r3) | Expected ACC | Obtained ACC |
|---|---|---|---|---|---|---|---|
| 1 | 60, 58, 56, 52 | 60, 58, 56, 52 | 200, 255, 129, 77 | 120 / 116 | 4, 0, −4, ZERO | 3463 | 3463 |
| 2 | 30, 30, 28, 27 | 30, 29, 29, 28 | 171, 99, 254, 144 | 60 / 56 | 4, 3, 1, −1 | 4108 | 4108 |
| 3 | 100, 99, 97, 96 | 100, 99, 97, 97 | 130, 66, 251, 197 | 200 / 196 | 4, 2, −2, −3 | 2430 | 2430 |

![Full-chain simulation](images/full_chain_simulation.jpg)

### PVT

| Corner | Temperature (°C) | VDD (V) | Clock (MHz) | MAX / MID correct | ACC correct (3 cases) | Notes |
|---|---|---|---|---|---|---|
| TT | −40 / 27 / 125 | 0.9 | 150 | Yes | Yes | Correct up to 1 GHz at 27 °C |
| FF | −40 / 27 / 125 | 0.9 | 150 | Yes | Yes | Also correct at 700 MHz |
| SS | −40 / 27 / 125 | 0.9 | 150 | Yes | Yes | Slowest passing corner |
| FS | −40 / 27 / 125 | 0.9 | 150 | Yes | Yes | Also correct at 700 MHz |
| SF | −40 / 27 / 125 | 0.9 | 150 | No | No (0 / 3) | MAX = 124 instead of 120, also fails at 50 MHz |
| TT | 27 | 0.65 | 150 | Yes | Yes | Lowest supply at 150 MHz (0.6 V fails) |
| TT | 27 | 0.55 | 50 | Yes | Yes | Fails at 100 and 150 MHz |

FS = fast NMOS, slow PMOS; SF = slow NMOS, fast PMOS.

- **Speed.** Correct up to 1 GHz at TT. At 1.1 GHz MAX, MID and ZERO are still correct, but the MSA shift pulse is too short to move the data.
- **Supply.** 0.65 V at 150 MHz, and 0.55 V at 50 MHz at TT. At 0.55 V and 150 MHz the SESA shift-in through the NMOS pass device is too slow, so the stored exponent sums read back as all 1s.
- **SF corner.** The exponent sums in the SESA are correct but MAX is wrong at every temperature and also at 50 MHz, so the failure is not a timing problem. It was traced to the CAN discharge path, where the weak NMOS cannot pull the comparing line down correctly.

## Comparison with the Reference Paper

| Parameter | Paper (Zhao et al., TVLSI 2026) | This work |
|---|---|---|
| Technology | 28 nm | 28 nm (UMC HPC) |
| Supply voltage | 0.55–0.9 V | 0.9 V nominal, 0.65 V at 150 MHz, 0.55 V at 50 MHz (TT) |
| Operating frequency | 150–730 MHz | 150 MHz at TT, FF, SS, FS (−40 to 125 °C), up to 1 GHz at TT |
| Cell type | 9T/10T | 9T/10T |
| Macro size | 36 Kb | 112 b (4 rows × 28 cells) |
| Input precision | BF16 | 8-bit exponent + 8-bit mantissa product |
| Output precision | BF16 | 8-bit exponent + 14-bit ACC |
| Mantissa alignment | Shifting in the memory array, 4 cycles | Shifting in the memory array, 4 cycles |
| Exponent normalization | Exponent midrange | Exponent midrange |
| Hold SNM | 321.1 mV (10T, Monte Carlo mean) | 335.3 mV (9T), 335.9 mV (10T) |

## Observations

- Dynamic nodes such as the CAN LOG node leak within a few cycles and need a keeper.
- Right shifts lose the low bits, and rows more than 4 below the midrange are dropped. The error is small because the maximum-exponent rows dominate the sum.
- Across PVT, the SF corner breaks the maximum search, the low-voltage limit is set by the SESA shift-in, and the speed limit by the MSA shift pulse width.

## Reference

Q. Zhao, F. Jiang, Y. Yang, J. Ge, M. Long, C. Duan and Z. Lin, "A 28-nm Floating-Point SRAM-CIM Macro With In-Array Shifting for Exponent Normalization and Mantissa Alignment Based on Exponent Midrange," *IEEE Transactions on Very Large Scale Integration (VLSI) Systems*, 2026. [doi:10.1109/TVLSI.2026.3731472](https://doi.org/10.1109/TVLSI.2026.3731472)
