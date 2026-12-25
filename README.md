<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kk-hardware-dark.svg">
  <img width="100%" src="assets/kk-hardware-light.svg" alt="Karan Kumar — RTL design, verification, FPGA and ASIC physical design">
</picture>

I’m **Karan Kumar**, a final-year Electronics and Communication Engineering student at **IIIT Bhagalpur** (2027). I write RTL in Verilog and SystemVerilog. I used Verilog for an FPGA image encryption accelerator and SystemVerilog for a pipelined ALU and an AXI4-Stream FIFO.

My recent work includes a five-stage RISC-V processor on a ZCU104 and a pipelined ALU that I took from RTL to layout using Cadence and OpenROAD. I’m looking for internships and entry-level roles in RTL design, verification, FPGA development and ASIC physical design.

<a href="https://krnroyy.github.io/responsive-personal-portfolio/" title="Open my interactive portfolio"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/kk-portfolio-dark.svg"><img src="assets/kk-portfolio-light.svg" width="139" height="40" alt="Portfolio"></picture></a>
<a href="https://krnroyy.github.io/responsive-personal-portfolio/assets/karan-kumar-resume.pdf" title="Download my VLSI resume"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/kk-resume-dark.svg"><img src="assets/kk-resume-light.svg" width="139" height="40" alt="Resume PDF"></picture></a>
<a href="https://www.linkedin.com/in/krnroyy/" title="Connect with me on LinkedIn"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/kk-linkedin-dark.svg"><img src="assets/kk-linkedin-light.svg" width="139" height="40" alt="LinkedIn"></picture></a>

## Selected work

| Project | What I built and tested |
| --- | --- |
| [**Pipelined 8-bit ALU**](https://github.com/Krnroyy/pipelined-8bit-alu) | Implemented the same RTL in Cadence at 45 nm and OpenROAD on SKY130HD. PVS reported zero DRC violations and an LVS match for the 45 nm layout. |
| [**Five-stage RV32I subset processor**](https://github.com/Krnroyy/rv32i-pipelined-processor) | Built forwarding and hazard control, covered 37/37 instruction bins in UVM and ran a dependency test on a ZCU104. |
| [**AXI4-Stream FIFO**](https://github.com/Krnroyy/axi4-stream-fifo) | Caught an injected read-during-stall fault in both simulation and formal verification. |
| [**FPGA image encryption**](https://github.com/Krnroyy/fpga-aes128-gcm-image-encryption) | Integrated a Verilog AES-GCM core with AXI DMA. All 11 board tests matched the Python reference. |
| [**AXI4-Lite timer**](https://github.com/Krnroyy/axi-lite-timer) | Verified register writes, interrupts and recovery when reset interrupted a write. |
| [**CMOS full adder**](https://github.com/Krnroyy/cadence-cmos-full-adder) | Simulated all eight input states in Spectre and measured delay across output loads. |

## Results and evidence

<details>
<summary><b>Pipelined 8-bit ALU — RTL to layout</b></summary>

I checked 524,288 input combinations for each of five RTL variants. I used two implementation flows to answer different questions.

**Cadence, 45 nm** — I used Genus and Innovus for synthesis and physical implementation with a 3 ns clock constraint. Conformal matched 44/44 points. PVS reported zero DRC violations and an LVS match. Tempus reported +0.946 ns slow-corner setup slack and +0.022 ns fast-corner hold slack. Input-drive warnings and the missing reset input delay limit how far these timing results can be generalised.

**OpenROAD, SKY130HD** — Sharing ADD/SUB logic reduced estimated routed cell area from 3,615 to 3,401 µm² (5.9%). At a 3 ns target, worst slack fell from +0.20 to +0.13 ns. Yosys proved 43 equivalence points for this variant.

The libraries and extraction settings differ between flows. These are academic implementation results, with no claim of fabrication or production signoff.

[Repository](https://github.com/Krnroyy/pipelined-8bit-alu) · [45 nm layout explorer](https://krnroyy.github.io/responsive-personal-portfolio/#explorer) · [Architecture comparison](https://github.com/Krnroyy/pipelined-8bit-alu/blob/main/docs/PROJECT_COMPLETION.md)

</details>

<details>
<summary><b>Five-stage RV32I Subset Processor — ZCU104</b></summary>

32-bit in-order pipeline with forwarding, load-use interlocks, and branch/jump flushes.

- XSIM/UVM: three seeds, 225 retirements per seed, 37/37 instruction bins and 12/12 branch bins.
- Directed simulation and 40-step bounded formal safety checks; portable regression in GitHub Actions.
- Programmed ZCU104 demo produced the expected LED pattern `1101`.

Scope: RV32I subset; no full ISA compliance or unbounded architectural proof is claimed. The fixed-ROM board demo uses a 125 MHz clock target; routed timing is a tool estimate, not measured maximum frequency.

[Repository](https://github.com/Krnroyy/rv32i-pipelined-processor) · [Verification](https://github.com/Krnroyy/rv32i-pipelined-processor/blob/main/docs/test_plan.md) · [Board evidence](https://github.com/Krnroyy/rv32i-pipelined-processor/blob/main/docs/zcu104_demo.md) · [CI](https://github.com/Krnroyy/rv32i-pipelined-processor/actions/workflows/rtl-regression.yml)

</details>

<details>
<summary><b>AXI4-Stream FIFO — Simulation and Formal Verification</b></summary>

Parameterized SystemVerilog beat FIFO preserving TDATA, TKEEP, and TLAST, with scoreboard-based simulation and formal safety checks.

- 12 passing simulation runs across depths 1, 3, 4, and 16.
- Formal checks covered 15 assertions under three assumptions for an 8-bit, depth-4 configuration.
- Deliberately injected handshake bug detected by simulation and formal verification.
- Automated simulation and formal checks through GitHub Actions.

[Repository](https://github.com/Krnroyy/axi4-stream-fifo) · [Validation](https://github.com/Krnroyy/axi4-stream-fifo/blob/master/results/VALIDATION.md) · [Bug case study](https://github.com/Krnroyy/axi4-stream-fifo/blob/master/docs/BUG_CASE_STUDY.md)

[![FIFO CI](https://github.com/Krnroyy/axi4-stream-fifo/actions/workflows/verify.yml/badge.svg?branch=master)](https://github.com/Krnroyy/axi4-stream-fifo/actions/workflows/verify.yml)

</details>

<details>
<summary><b>AES-GCM Hardware Accelerator — ZCU104</b></summary>

Custom Verilog accelerator integrated with AXI DMA and Cortex-A53 software, with Python reference verification.

- Documented board tests: 11/11 ciphertext and authentication-tag matches against Python AESGCM.
- Modified ciphertext rejected in all 11 documented tamper tests.
- Compared CTR and GCM implementations for throughput, resource utilization, and timing.

[Repository](https://github.com/Krnroyy/fpga-aes128-gcm-image-encryption) · [Results](https://github.com/Krnroyy/fpga-aes128-gcm-image-encryption/blob/main/RESULTS.md) · [Build instructions](https://github.com/Krnroyy/fpga-aes128-gcm-image-encryption/blob/main/BUILD_AND_RUN.md)

</details>

<details>
<summary><b>AXI4-Lite Countdown Timer — UVM Verification</b></summary>

Memory-mapped SystemVerilog timer with independent AXI write channels, byte strobes, countdown, busy status and interrupts. UVM checks cover register behaviour, completion, interrupt clearing and reset recovery.

[Repository and verification](https://github.com/Krnroyy/axi-lite-timer)

</details>

<details>
<summary><b>CMOS Full Adder — Cadence Virtuoso</b></summary>

Hierarchical 1-bit full adder designed using gpdk180 and simulated with Spectre at 1.8 V.

- Functional simulation across all eight input combinations.
- Output-load characterization from 5 fF to 50 fF.
- Documented propagation-delay measurements, average supply power, schematics, and waveforms.

Scope: schematic-level simulation; physical layout, DRC, and LVS are not included.

[Repository and results](https://github.com/Krnroyy/cadence-cmos-full-adder)

</details>

## Tools I use

| Area | Tools and technologies |
| --- | --- |
| RTL and verification | Verilog, SystemVerilog, UVM 1.2, XSIM, Icarus Verilog, GTKWave |
| Formal verification | Yosys, SMTBMC, Z3 |
| ASIC implementation | Cadence Genus, Innovus, OpenROAD, ORFS |
| Timing, equivalence and physical verification | Tempus, Conformal, PVS |
| FPGA systems | Vivado, Vitis, ZCU104, AXI4-Stream, AXI4-Lite, AXI DMA |
| CMOS circuits | Virtuoso, Spectre, gpdk180 |
| Software and workflow | Python, C/C++, Git, GitHub Actions, Linux, WSL |

## Current focus

I’m studying how RTL choices affect routed area and timing, and how to check clock and input constraints before interpreting a timing report.

[Portfolio](https://krnroyy.github.io/responsive-personal-portfolio/) · [Resume PDF](https://krnroyy.github.io/responsive-personal-portfolio/assets/karan-kumar-resume.pdf) · [LinkedIn](https://www.linkedin.com/in/krnroyy/)
