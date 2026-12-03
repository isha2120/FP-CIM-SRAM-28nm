# Floating-Point SRAM Compute-in-Memory Macro (28 nm)

🗃️ Shiftable 9T/10T SRAM CIM macro with in-array exponent normalization and mantissa alignment | Cadence Virtuoso, Spectre, UMC 28 nm HPC CMOS<br>
📌 Prof. Joycee Mekie, IIT Gandhinagar<br>
🗓️ Oct '26 – Nov '26<br>
📄 [Reference paper [1]](https://doi.org/10.1109/TVLSI.2026.3731472), Zhao et al., IEEE TVLSI 2026<br>
🔍 [Circuit details](docs/Circuit_Details.md) for the schematic, operation and waveform of every block<br>
📊 [Project presentation (PDF)](docs/FP_SRAM_CIM_Presentation.pdf) for each of our schematics side by side with the figure of [1] it implements

Transistor-level replication of the 28 nm BF16 floating-point compute-in-memory (CIM) SRAM macro of Zhao et al. [1], built as a 4-row bank in UMC 28 nm. Done by Ineesha Sankar and Anuj Choithani; all design, simulation and verification were done jointly.

## Reading Guide

- **This README** gives the summary. It covers what was taken from [1] and what is our own, the architecture of our bank, the key debugging result, the full-chain and PVT results, and the comparison with [1].
- **[Circuit details](docs/Circuit_Details.md)** has one section per block, each with our schematic, how it operates and its verification waveform.
- **[The presentation](docs/FP_SRAM_CIM_Presentation.pdf)** places each schematic next to the figure of [1] it implements, and shows every simulation at full size. The slide index at the end of this README lists where each topic is.

## What Is from [1] and What Is Ours

**From [1].** The macro architecture [1, Fig. 2], the shiftable 9T/10T SRAM cells [1, Fig. 3], in-array exponent normalization (SIMENP) and mantissa alignment (SIMMAP), alignment to the exponent midrange MAX − 4 instead of MAX, which halves the alignment cycles from 8 to 4, the maximum-search circuit with its CAN unit [1, Fig. 10] and the ping-pong unit [1, Fig. 11].

**Ours.** The transistor-level implementation of all of the above in UMC 28 nm; the circuits that [1] specifies only at block level (the bit-serial subtractor for MID and the per-row differences, the per-row shift counters and shift drivers, the masking and adder tree); the integration and control sequence of the full bank; the keeper fix for the CAN unit; and all verification. The write drivers were provided by the course TAs.

## Highlights

- Replicated a **28 nm BF16 CIM SRAM macro** [1] at transistor level, integrating **shiftable 9T/10T SRAM cell arrays** for in-memory exponent normalization and bidirectional mantissa alignment.
- Verified the shiftable 9T/10T cells (**contention-free write**, 3-phase charge-transfer shift, **HSNM 335 mV**), the weight-exponent array, the exponent-sum array written only by in-array shifting, and the **maximum exponent-sum search** circuit (bit-serial adder, ping-pong LIFO unit, precharged CAN/comparator dynamic node).
- Designed the subtraction and **shift-control circuits**, using the reference exponent MID = MAX − 4 to limit mantissa alignment to **4 shift cycles**.
- Fixed a CAN dynamic-node **leakage failure** with a buffer and a weak PMOS keeper (W = 100 nm, L = 60 nm).
- Verified the full macro at TT/FF/SS/FS from −40 to 125 °C at 150 MHz and up to 1 GHz at TT, and traced the SF-corner failure to the CAN discharge path.

## Our Bank

| Block | [1] | This implementation |
|---|---|---|
| Organisation | 16 banks, each 64 rows × 36 columns | 1 bank, 4 rows × 28 columns |
| Weight exponents (WEA) | 9T | 4 × 8 right-shiftable 9T |
| Exponent sums (SESA) | 9T | 4 × 8 right-shiftable 9T, written only by shifting |
| Mantissas (MSA + MSRA) | 8 columns 10T + 4 columns 9T | 8 columns 10T + 4 columns left-shiftable 9T |
| Mantissa product (WMSA) | Formed in the array | Not built; the 8-bit product is precomputed and written into the MSA, as instructed by the course instructor |
| Adder tree | 64 aligned 12-bit mantissas | 4 aligned 12-bit mantissas into a 14-bit ACC |
| Process and clock | 28 nm, 150–730 MHz | UMC 28 nm HPC, 0.9 V, 150 MHz nominal |

One MAC runs as follows. The weight exponents and mantissa products are written once. The exponent sums IE + WE are formed bit-serially in 8 cycles while the WEA shifts out and the SESA shifts in, with no bitline read. The maximum sum MAX is found MSB first in 8 cycles. MID = MAX − 4 and each row's difference d = ES − MID are computed in 8 cycles. Each mantissa is then shifted left (d > 0) or right (d < 0) by at most 4 places in 4 cycles, a row with d < −4 is masked, and the adder tree gives ACC, with the result ACC × 2<sup>MID</sup>. Exponent addition and alignment take the same cycles as in [1]; the pipelining of [1, Fig. 8(b)] is not implemented, so one MAC takes 29 cycles after the writes.

Masking rows with d < −4 is an approximation, since an 8-bit mantissa reaches zero only after 8 right shifts. The error is small because the row with the largest exponent is always shifted left by 4, which agrees with [1, p. 4].

<img src="images/cadence/full_macro_top.png" alt="Full macro, arrays" width="480">
<img src="images/cadence/full_macro_bottom.png" alt="Full macro, peripherals" width="640">

*Our full macro, with the arrays (WEA, SESA, MSA with MSRA) above and the peripherals (maximum search, MAX register, alignment control, adder tree) below.*

## Key Debugging Result: CAN Leakage

The LOG node of each row in the CAN unit [1, Fig. 10(a)] floats until all 8 bits of that row are compared. It slowly discharges, and once it falls below the threshold of the following AND gate it forces CAN = 0, which eliminates the row too early and gives a wrong MAX. We added a buffer and a weak PMOS keeper (W = 100 nm, L = 60 nm) to hold the node. This fix is ours and is not part of [1].

| Without keeper: CAN falls to 0 at 50–60 ns | With keeper: CAN stays at 1 |
|---|---|
| <img src="images/cadence/can_waveform_before_fix.png" alt="Before fix" width="400"> | <img src="images/cadence/can_waveform_after_fix.png" alt="After fix" width="400"> |

## Results

### Full chain at TT, 0.9 V, 150 MHz

| Case | IE (r0..r3) | WE (r0..r3) | M (r0..r3) | MAX / MID | d (r0..r3) | Expected ACC | Obtained ACC |
|---|---|---|---|---|---|---|---|
| 1 | 60, 58, 56, 52 | 60, 58, 56, 52 | 200, 255, 129, 77 | 120 / 116 | 4, 0, −4, masked | 3463 | 3463 |
| 2 | 30, 30, 28, 27 | 30, 29, 29, 28 | 171, 99, 254, 144 | 60 / 56 | 4, 3, 1, −1 | 4108 | 4108 |
| 3 | 100, 99, 97, 96 | 100, 99, 97, 97 | 130, 66, 251, 197 | 200 / 196 | 4, 2, −2, −3 | 2430 | 2430 |

In case 1, row 0 shifts left by 4 (200 → 3200, which needs the 4 MSRA bits above bit 7), row 2 shifts right by 4 (129 → 8, losing its 4 low bits as in [1]) and row 3 is masked, so ACC = 3200 + 255 + 8 = 3463.

### PVT

All three cases were run at each point.

| Corner | Temperature (°C) | VDD (V) | Clock (MHz) | Result |
|---|---|---|---|---|
| TT | −40, 27, 125 | 0.9 | 150 | Pass; also passes up to 1 GHz at 27 °C |
| FF, FS | −40, 27, 125 | 0.9 | 150 | Pass; also passes at 700 MHz |
| SS | −40, 27, 125 | 0.9 | 150 | Pass (slowest passing corner) |
| SF | −40, 27, 125 | 0.9 | 150 and 50 | Fail, MAX = 124 instead of 120 |
| TT | 27 | 0.65 | 150 | Pass (0.6 V fails) |
| TT | 27 | 0.55 | 50 | Pass (fails at 100 and 150 MHz) |

FS = fast NMOS, slow PMOS; SF = slow NMOS, fast PMOS.

Each limit was traced to one circuit.

- **Speed.** At 1.1 GHz, MAX, MID and the masks are still correct, but the MSA shift pulse is too short to move the data.
- **Supply.** At 0.55 V and 150 MHz the SESA shift-in through the NMOS pass device is too slow, so the stored exponent sums read back as all 1s.
- **SF corner.** The SESA sums are correct but MAX is wrong at every temperature and also at 50 MHz, so the failure is not one of timing. It lies in the CAN discharge path, which is too slow with the weak NMOS of this corner.

### Comparison with [1]

| Parameter | Zhao et al. [1] (reported) | This work (simulated) |
|---|---|---|
| Technology | 28 nm | 28 nm (UMC HPC) |
| Supply voltage | 0.55–0.9 V | 0.9 V; 0.65 V at 150 MHz, 0.55 V at 50 MHz (TT) |
| Operating frequency | 150–730 MHz | 150 MHz across TT, FF, SS, FS and −40 to 125 °C; up to 1 GHz at TT |
| Macro size | 36 Kb | 112 b (4 rows × 28 cells) |
| Precision | BF16 in and out | 8-bit exponent and 8-bit mantissa product in; 8-bit exponent and 14-bit ACC out |
| Mantissa alignment | In-array shifting, 4 cycles, exponent midrange | In-array shifting, 4 cycles, exponent midrange |
| Hold SNM | 321.1 mV (10T, Monte Carlo mean) | 335.3 mV (9T), 335.9 mV (10T), nominal |

## Slide Index

| Topic | Slides |
|---|---|
| Motivation and summary of [1] | 2–3 |
| Architecture and MAC flow, [1] against ours | 4–5 |
| 10T and 9T cells, with [1, Fig. 3] | 6–7 |
| CAN unit and keeper fix, ping-pong, maximum search | 8–10 |
| Cell write, shift and SNM simulations | 11–14 |
| Maximum-search simulation, MSA write and shift | 15–17 |
| Blocks added for the final bank, full macro | 19–20 |
| WEA, SESA, MSA with MSRA | 21–23 |
| MAX register, subtractor, shift counter, alignment unit, adder tree | 24–26 |
| Block-level simulations | 27–28 |
| Worked example and full-chain verification | 29–32 |
| PVT and operating limits | 33–34 |
| Comparison with [1], observations, conclusion | 35–36 |

Slide numbers are page numbers of the PDF.

## Reference

[1] Q. Zhao, F. Jiang, Y. Yang, J. Ge, M. Long, C. Duan and Z. Lin, "A 28-nm Floating-Point SRAM-CIM Macro With In-Array Shifting for Exponent Normalization and Mantissa Alignment Based on Exponent Midrange," *IEEE Transactions on Very Large Scale Integration (VLSI) Systems*, 2026. [doi:10.1109/TVLSI.2026.3731472](https://doi.org/10.1109/TVLSI.2026.3731472)
