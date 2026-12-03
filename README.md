# Floating-Point SRAM Compute-in-Memory Macro (28 nm)

🗃️ Shiftable 9T/10T SRAM CIM macro with in-array exponent normalization and mantissa alignment | Cadence Virtuoso, Spectre, UMC 28 nm HPC CMOS PDK
📌 Prof. Joycee Mekie, IIT Gandhinagar
🗓️ Oct '26 – Nov '26
📄 Reference paper [1]: [Q. Zhao et al., IEEE TVLSI 2026](https://doi.org/10.1109/TVLSI.2026.3731472) | [Project presentation (PDF)](docs/FP_SRAM_CIM_Presentation.pdf)

Transistor-level replication of the **28 nm BF16 Compute-in-Memory (CIM) SRAM macro** proposed by Zhao et al. [1]. The architecture, the shiftable 9T/10T SRAM cells, the in-array shifting scheme, the exponent-midrange alignment and the maximum-search circuits are taken from [1], and each is credited below with the figure of [1] it comes from. Our work is the transistor-level implementation of these circuits in UMC 28 nm, the additional peripheral circuits needed to complete a working bank, the fix of the CAN leakage failure, and the verification across PVT.

Team: Ineesha Sankar and Anuj Choithani (all design, simulation and verification done jointly).

All schematics and waveforms in this README are our own Cadence Virtuoso schematics and Spectre simulations. Figures of [1] are not reproduced here; they are referred to by number.

## Highlights

- Replicated a **28 nm BF16 CIM SRAM macro** [1] at transistor level as a 4-row bank, integrating **shiftable 9T/10T SRAM cell arrays** for in-memory exponent normalization and bidirectional mantissa alignment.
- Verified the shiftable 9T/10T SRAM cells [1, Fig. 3] (**contention-free write**, 3-phase charge-transfer shift, **HSNM 335 mV**), the weight-exponent array, the exponent-sum array written only by in-array shifting, and the **maximum exponent-sum search** circuit [1, Figs. 10, 11] (bit-serial adder, ping-pong LIFO unit, precharged CAN/comparator dynamic node).
- Designed the subtraction and **shift-control circuits**, using the reference exponent MID = MAX − 4 [1] to limit mantissa alignment to **4 shift cycles**.
- Fixed a CAN dynamic-node **leakage failure** with a buffer and a weak PMOS keeper (W = 100 nm, L = 60 nm).
- Verified the full macro at TT/FF/SS/FS from −40 to 125 °C at 150 MHz and up to 1 GHz at TT, and traced the SF-corner failure to the CAN discharge path.

## Background

A neural-network layer is dominated by multiply-accumulate (MAC) operations. In a von Neumann system the weights move between memory and a separate processing unit, and this data movement limits speed and dominates energy [1]. In compute-in-memory, the SRAM array that stores the weights also forms the products and their sum. Integer CIM adds the products of a column directly, since all of them share one scale. In floating point every product carries its own exponent, so the products must be aligned before they are added, and providing this alignment at low area cost is the purpose of FP-CIM [1, Fig. 1].

The following ideas are the contributions of [1].

- **SIMENP** (shifting-in-memory exponent normalization). 9T cells shift the weight exponents inside the array into bit-serial exponent adders, and the sums are stored in another array of 9T cells.
- **SIMMAP** (shifting-in-memory mantissa alignment). 10T cells shift the mantissas left or right inside the array.
- **Midrange reference**. Aligning to the maximum exponent sum minus 4, instead of the maximum, halves the alignment cycles from 8 to 4.

## Macro Architecture

The organisation follows the macro of [1, Fig. 2], reduced to one bank of 4 rows.

| Block | [1] | This implementation |
|---|---|---|
| Organisation | 16 banks, each 64 rows × 36 columns | 1 bank, 4 rows × 28 columns |
| WEA (weight exponents) | 8 columns, 9T | `WEA_4X8_Array`, 4 × 8 right-shiftable 9T |
| SESA (exponent sums) | 8 columns, 9T | `SESA_4x8`, 4 × 8 right-shiftable 9T, written only by shifting |
| MSA + MSRA (mantissas) | 8 columns 10T + 4 columns 9T | 8 columns 10T + 4 columns left-shiftable 9T |
| WMSA (mantissa product) | Product formed in the array | Not used, the 8-bit product is precomputed and written into the MSA, as instructed by the course instructor |
| Exponent normalizer | Midrange search and subtraction counter | Maximum search, MAX register, bit-serial subtractor, shift counter per row |
| Adder tree | Adds 64 aligned 12-bit mantissas | Adds 4 aligned 12-bit mantissas into a 14-bit ACC |
| Process and clock | 28 nm, 150–730 MHz | UMC 28 nm HPC, 0.9 V, 150 MHz nominal |

## Computation Flow

The MAC of [1, Fig. 8(a)] has five steps: exponent addition, maximum and midrange search, mantissa multiplication, mantissa alignment and accumulation. In this implementation it runs as follows.

1. **Write.** The weight exponent WE_r is written into WEA row r, and the mantissa product M_r (8 bits, MSRA cleared) into MSA row r.
2. **Carry clear.** One cycle with ADDEN = 0 and IE = 0.
3. **Exponent addition (8 cycles).** ES_r = IE_r + WE_r is formed bit-serially, LSB first. The WEA shifts WE out of Q0, and each sum bit passes through the ping-pong unit and is shifted into the SESA, with no bitline read.
4. **Maximum search (8 cycles).** MSB first, the OR output of the CAN cells gives each bit of MAX, which is stored in the MAX register.
5. **Alignment load (8 cycles).** MAX is replayed LSB first, and MID = MAX − 4 and d_r = ES_r − MID are computed serially while the SESA shifts ES out.
6. **Shift (4 cycles).** Rows with d > 0 shift left into the MSRA, rows with d < 0 shift right. |d| is capped at 4, and d < −4 sets the ZERO flag, which masks the row.
7. **Accumulate.** The adder tree sums the aligned mantissas into a 14-bit ACC, and the result is ACC × 2^MID.

Exponent addition (8 cycles) and alignment (4 cycles) take the same number of cycles as in [1]. The pipelining of [1, Fig. 8(b)] is not implemented; the maximum search and the difference computation here are bit-serial and sequential, so one MAC takes 29 cycles after the writes.

## Circuits from the Paper

Each circuit in this section is defined in [1]. The schematic shown is our transistor-level implementation in Cadence Virtuoso.

### 10T shiftable SRAM cell [1, Fig. 3(b)]

![Our 10T cell schematic](images/cadence/10t_cell.png)

- **Storage core.** Inverter M1/M7 has input QB' and output Q; inverter M2/M8 has input Q' and output QB.
- **Intracell switches.** M3 (gate SW1) connects Q to Q', and M4 (gate SW2) connects QB to QB'. With both on, the loop is closed and the cell holds its data.
- **Write access.** M5 connects BL to Q' and M6 connects BLB to QB' when WL is high. The loop is opened (SW1, SW2 off) while the bitlines set Q' and QB', so the write is contention-free [1].
- **Intercell switches.** M10 (gate LWL) between Q and LOUT, and M9 (gate RWL) between QB and ROUT, so data can be moved in either direction. Used in the MSA.
- **Shift.** Each shift is a 3-phase charge transfer [1, Fig. 6] driven by the global phases GA, GB and GSH.

Write timing, following the sequence of [1, Fig. 5]: write 1, keep 1, write 0, keep 0. Q' and QB' settle before SW1 and SW2 close, and no node is disturbed in the keep cycles.

![Our 10T write simulation](images/cadence/10t_write_sim.png)

Shift timing, following [1, Fig. 6(c), (d)]. Each cycle moves every bit by one position, and the stored word 10101010 (Q<7>…Q<0>) is restored after 8 cycles.

![Our 10T shift simulation, first direction](images/cadence/10t_shift_sim_a.png)
![Our 10T shift simulation, second direction](images/cadence/10t_shift_sim_b.png)

### 9T shiftable SRAM cell [1, Fig. 3(a)]

![Our 9T cell schematic](images/cadence/9t_cell.png)

The storage core, intracell switches and write access are identical to the 10T cell. A single intercell transistor, M9 (gate RWL), generates ROUT, so data moves in one direction only. The 9T cell is used in the WEA, SESA and MSRA, where one shift direction is enough. These cells are only written, held and shifted, and are never read through the bitlines.

One 8-bit row used for the WEA and SESA, with right-shiftable 9T cells and write drivers. The write driver circuit was provided by the course TAs.

![Our 9T row with write drivers](images/cadence/9t_row_with_write_driver.png)

Write and right-shift timing, with the same four-step write as the 10T cell and the same three shift phases.

![Our 9T write and shift simulation](images/cadence/9t_write_shift_sim.png)

### Hold static noise margin

Butterfly curves of our 9T and 10T cells at TT, 0.9 V. HSNM = 335.3 mV for the 9T cell and 335.9 mV for the 10T cell, against 321.1 mV (10T, Monte Carlo mean) reported in [1].

| 9T | 10T |
|---|---|
| ![9T butterfly](images/cadence/9t_butterfly.png) | ![10T butterfly](images/cadence/10t_butterfly.png) |

### CAN unit of the maximum and midrange search circuit [1, Fig. 10(a)]

![Our CAN unit with the buffer and keeper](images/cadence/can_unit_with_keeper.png)

- **Inputs.** Exponent sums read MSB first from the ping-pong units.
- **Comparing unit.** A precharged line (PRE) on which every candidate row applies its current bit (LOG) through EN-controlled transistors.
- **Exclusion.** When 1 and 0 both occur at a bit position, the rows with 0 are excluded (CAN = 0) [1, Fig. 10(b)].
- **Output.** The maximum exponent sum, MAX.

**Leakage failure and our fix.** The LOG node of each row is left floating until all 8 bits of that row have been compared. Because it is not held at VDD it slowly discharges, and once it falls below the threshold of the AND gate it forces CAN = 0, which eliminates a row too early and gives a wrong MAX. We added a buffer (two inverters) and a weak PMOS keeper (W = 100 nm, L = 60 nm) to hold the node. This modification is ours and is not part of [1].

| Without keeper: LOG discharges, CAN = 0 from 50 to 60 ns instead of 1 | With keeper: no discharge, CAN = 1 from 50 to 60 ns |
|---|---|
| ![Before fix](images/cadence/can_waveform_before_fix.png) | ![After fix](images/cadence/can_waveform_after_fix.png) |

### Ping-pong unit [1, Fig. 11(a)]

A LIFO register pair that receives each exponent-sum bit LSB first and returns it MSB first for the search.

![Our ping-pong unit](images/cadence/ping_pong.png)
![Our ping-pong verification](images/cadence/ping_pong_sim.png)

### Maximum exponent-sum search circuit [1, Fig. 10(a)]

One row (the "normalizer"), consisting of the bit-serial full adder, the ping-pong unit and the CAN unit:

![Our maximum search circuit, one row](images/cadence/max_search_row.png)

One block of 4 rows:

![Our maximum search circuit, 4 rows](images/cadence/max_search_4rows.png)

Verification with the search process of [1, Fig. 10(b)]. Inputs SUM0 = 1011, SUM1 = 0111, SUM2 = 1011, SUM3 = 1010. SUM1 is excluded in cycle 2 and SUM3 in cycle 5, giving MAX = 1011.

![Our maximum search simulation](images/cadence/max_search_sim.png)

### Mantissa shift array (MSA) and MSRA [1, Fig. 2]

Bits 0–7 are 10T cells and bits 8–11 are left-shiftable 9T MSRA cells (LWL passes Q to LOUT, left shift only). The left chain runs from L_shift of bit k to G1 of bit k + 1 and continues into the MSRA, and the right chain runs from R_shift of bit k + 1 to G2 of bit k. Each column has a write driver, and the write enable is the OR of the word lines.

![Our MSA with MSRA](images/cadence/msa_msra.png)
![Our MSA write-enable logic](images/cadence/msa_wen.png)

| MSA write | MSA shift |
|---|---|
| ![MSA write simulation](images/cadence/msa_write_sim.png) | ![MSA shift simulation](images/cadence/msa_shift_sim.png) |

### Weight Exponent Array (`WEA_4X8_Array`) [1, Fig. 2]

4 rows × 8 bits of right-shiftable 9T cells with write drivers in each row. WE_r is written once through BL/BLB before the MAC. During exponent addition each row rotates right and Q0 feeds the adder LSB first, so after 8 shifts WE is back in its original cells.

| Full array | One row |
|---|---|
| ![WEA array](images/cadence/wea_array.png) | ![WEA row](images/cadence/wea_row.png) |

### Sum-of-Exponent Array (`SESA_4x8`) [1, Fig. 2]

Each row (`SESA_row`) is a right-shift chain of 8 9T cells, driven at its input end by `P3_SesaIn`. A new sum bit is shifted in every cycle, so after 8 cycles row r holds ES_r = IE_r + WE_r with no bitline write or read. During the alignment load the SESA shifts ES out LSB first into the row subtractor.

![Our SESA row](images/cadence/sesa_row.png)
![Our SESA, 4 rows](images/cadence/sesa_array.png)

## Circuits Added in This Implementation

[1] specifies the midrange subtraction, shift counting and accumulation at block level. The following circuits are our own transistor-level designs for these functions.

### MAX register and midrange (`P3_SerSub`)

- **MAX register.** A second ping-pong unit stores the MAX bits MSB first and replays them LSB first.
- **`P3_SerSub`.** Bit-serial subtractor, D = A − B one bit per cycle, LSB first; RST clears the borrow.
- **Midrange.** MID = MAX − 4, with B = 00000100 applied serially.
- **Per row.** d_r = ES_r − MID while the SESA shifts ES out; the sign and |d| go to the shift counter.

| Bit-serial subtractor | MAX register |
|---|---|
| ![Serial subtractor](images/cadence/serial_subtractor.png) | ![MAX register](images/cadence/max_register.png) |

### Per-row shift counter (`P3_ShiftCtl`)

`P3_CntBit` is a loadable down-counter bit and `P3_CntStage` chains them into a 3-bit count. |d| is loaded with a cap of 4; d > 0 sets ENL (left) and d < 0 sets ENR (right); d < −4 sets the ZERO flag. Each shift cycle decrements the count, and shifting stops for that row at 0.

| Shift counter | Counter stage |
|---|---|
| ![Shift counter](images/cadence/shift_counter.png) | ![Counter stage](images/cadence/counter_stage.png) |

### Alignment unit (`P3_ShDrv`, `P3_RowCtl`, `P3_AlignCtrl`)

`P3_ShDrv` turns ENL/ENR and the global phases GA, GB and GSH into the MSA RWL, LWL, SW1 and SW2 of one row (writes go through WS1/WS2). `P3_RowCtl` combines the subtractor, shift counter and shift driver of one row, and `P3_AlignCtrl` combines the midrange finder with four row controllers into the complete alignment unit.

A row more than 4 below the midrange is zeroed and left out of the sum, so every row shifts at most 4 places. An 8-bit mantissa becomes exactly zero only after 8 right shifts, so this is an approximation. The resulting error is small because the row with the largest exponent is always shifted left by 4 into the MSRA, which agrees with the statement in [1, p. 4] that a shift of at most 4 does not significantly degrade accuracy in such neural-network workloads.

### Masking and adder tree (`P3_Acc`)

`P3_Mask12` clears the aligned mantissa of a row whose ZERO flag is set. The adder tree adds (row 0 + row 1) and (row 2 + row 3) with 12-bit ripple-carry adders and combines them with a 13-bit adder into ACC13..0. Four 12-bit inputs need 14 output bits (maximum 4 × 4095 = 16380).

![Our adder tree](images/cadence/adder_tree.png)

### Full macro (`FP_CIM_Macro`)

The arrays sit in a row on top (WEA, SESA, MSA with MSRA) and the peripherals below (maximum search, MAX register, alignment control, adder tree), following the floor plan of [1, Fig. 2]. The inputs are the serial IE bits, the WE and M write data, the clock and the global phases GA, GB and GSH. The outputs are MAX, MID, the ZERO flag of each row and ACC13..0.

![Our full macro, arrays](images/cadence/full_macro_top.png)
![Our full macro, peripherals](images/cadence/full_macro_bottom.png)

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

Exponent addition, SESA write-back and midrange:

![Exponent addition and midrange simulation](images/cadence/exp_add_midrange_sim.png)

| Alignment control | Adder tree |
|---|---|
| ![Alignment control simulation](images/cadence/align_ctrl_sim.png) | ![Adder tree simulation](images/cadence/adder_tree_sim.png) |

### Full chain (`TB_FP_CIM_Macro`)

Worked example, case 1. MAX = 120 and MID = 116. Row 0 (d = +4) shifts left by 4, so 200 becomes 3200, which needs 12 bits and is why the 4 MSRA cells are added above bit 7. Row 1 (d = 0) is unchanged at 255. Row 2 (d = −4) shifts right by 4, so 129 becomes 8 and its 4 low bits are lost, as in [1]. Row 3 (d = −12) is masked. ACC = 3200 + 255 + 8 = 3463.

| Case | IE (r0..r3) | WE (r0..r3) | M (r0..r3) | MAX / MID | d (r0..r3) | Expected ACC | Obtained ACC |
|---|---|---|---|---|---|---|---|
| 1 | 60, 58, 56, 52 | 60, 58, 56, 52 | 200, 255, 129, 77 | 120 / 116 | 4, 0, −4, ZERO | 3463 | 3463 |
| 2 | 30, 30, 28, 27 | 30, 29, 29, 28 | 171, 99, 254, 144 | 60 / 56 | 4, 3, 1, −1 | 4108 | 4108 |
| 3 | 100, 99, 97, 96 | 100, 99, 97, 97 | 130, 66, 251, 197 | 200 / 196 | 4, 2, −2, −3 | 2430 | 2430 |

![Full-chain simulation](images/cadence/full_chain_case1.png)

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
- **SF corner.** The exponent sums in the SESA are correct but MAX is wrong at every temperature and also at 50 MHz, so the failure is not a timing problem. It was traced to the CAN discharge path, which is too slow with the weak NMOS of this corner.

## Comparison with [1]

| Parameter | Zhao et al. [1] | This work |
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
| Hold SNM | 321.1 mV (10T, Monte Carlo mean) | 335.3 mV (9T), 335.9 mV (10T), nominal |

The values in the column of [1] are as reported in [1]; the values in the last column are from our simulations.

## Observations

- Dynamic nodes such as the CAN LOG node leak within a few cycles and need a keeper.
- Right shifts lose the low bits, and rows more than 4 below the midrange are dropped. The error is small because the maximum-exponent rows dominate the sum.
- Across PVT, the SF corner breaks the maximum search, the low-voltage limit is set by the SESA shift-in, and the speed limit by the MSA shift pulse width.

## Credits

- The macro architecture, the 9T/10T shiftable cells, the SIMENP and SIMMAP schemes, the exponent-midrange alignment, the maximum-search circuit and the ping-pong unit are from [1].
- The write driver circuit was provided by the course TAs.
- The project presentation in `docs/` reproduces figures of [1] for comparison, each credited on its slide.

## References

[1] Q. Zhao, F. Jiang, Y. Yang, J. Ge, M. Long, C. Duan and Z. Lin, "A 28-nm Floating-Point SRAM-CIM Macro With In-Array Shifting for Exponent Normalization and Mantissa Alignment Based on Exponent Midrange," *IEEE Transactions on Very Large Scale Integration (VLSI) Systems*, 2026. [doi:10.1109/TVLSI.2026.3731472](https://doi.org/10.1109/TVLSI.2026.3731472)
