# SC2103 Digital System Design – Labs 2 and 3

Lab work for SC2103 (NTU) on the **Digilent Basys 3** board (Artix-7 `xc7a35tcpg236-1`) using **Xilinx Vivado**.

| Lab | Topic | Summary |
|-----|-------|---------|
| Lab 2 | Memory Primitives | A 64 x 8-bit LUT-based distributed RAM, simulated and then run on the board. |
| Lab 3 | Pipelining | A 6x6-bit 2's complement array multiplier, sped up from a 9 ns to a 5.5 ns clock by adding a pipeline register. |

> **Tip:** create every Vivado project on a **local drive**, not a network drive.

---

## Lab 2 – Memory Primitives

### Goal
Design, simulate and implement a distributed RAM circuit, and use the board's switches, buttons and seven-segment display to store and read back values.

### Files

| File | Source | Description |
|------|--------|-------------|
| `Lab2_top.v` | You write | Top module: RAM + 8-bit register + output mux. |
| `Lab2_mem` | Vivado IP | Distributed Memory Generator, single-port RAM, depth 64, width 8, unregistered I/O. |
| `Lab2_top_tb.v` | You write | Testbench with a 10-timestep clock. |
| `Lab2_imp.v` | Provided | Board-level top; instantiate `Lab2_top` and connect `d_out` to `tmp_data`. |
| `clkgen.v`, `seven_seg.v` | Provided | Clock generator and seven-segment driver. |
| `Lab2.xdc` | Provided (you edit) | Pin constraints. |

### Circuit (`Lab2_top`)

- **Inputs:** `clk`, `rst`, `write_en`, `save_data`, `show_reg` (1 bit each); `d_in[7:0]`
- **Output:** `d_out[7:0]`
- **Internal signals:** `reg_d[7:0]` (register), `mem_d[7:0]` (RAM output)

Behaviour:
- The RAM address is `d_in[5:0]`, the RAM data in is `reg_d`, and `write_en` is the write enable.
- `reg_d` resets to 0 on `rst`; otherwise it loads `d_in` when `save_data` is high.
- `d_out = show_reg ? mem_d : reg_d`

### Tasks

1. **Design.** Create the project, generate `Lab2_mem` from the IP Catalog, paste in the instantiation template from `Lab2_mem.veo` (rename the instance, e.g. `U1`), and write the register and mux logic. Synthesise, then check the utilisation report: which elements were inferred, how many LUTs and registers are used and for what, and where the memory sits. Check the elaborated schematic against the block diagram.
2. **Simulate.** Write `Lab2_top_tb` (inputs as `reg`, outputs as `wire`, all inputs 0 except `rst` = 1, clock toggling every 5). Apply the stimulus sequence from the manual (Fig. 2). Add `reg_d` and `mem_d` to the waveform. Expected `d_out` sequence: **0, 15, A3, 87, 15, 87**. You may need to restart and run the simulation a couple of times to populate `reg_d` and `mem_d`. **Keep the simulator window open for assessment.**
3. **Implement on the board.** Add `Lab2_top` to `Lab2_imp.v`, update `Lab2.xdc`, set your bench number in `seven_seg.v` (`benchNo_Hi` / `benchNo_Lo`, currently 95; you may be given an offset), then synthesise, implement, generate the bitstream and program the board.

### Pin mapping

| Signal | Board control | Pin |
|--------|---------------|-----|
| `d_in[7:0]` | SW7 – SW0 | add to `Lab2.xdc` |
| `show_reg` | btnL | W19 |
| `write_en` | btnC | U18 |
| `save_data` | btnR | T17 |
| `rst` | btnU | T18 (already connected) |
| `sel` | btnD | U17 (already connected) |
| `sClk` | LED7 | V14 (already connected) |

### Using the board
Set a value on the switches, then **press and hold** the button until the `sClk` LED flashes on, then release. To store a value at an address:

1. Set the data on SW7–SW0, press `save_data` (btnR).
2. Set the address on the switches, press `write_en` (btnC).
3. Set the address again and press `show_reg` (btnL) to read it back.

### Deliverables
- Show the Task 2 simulator window **and** the design running on the board to your lab supervisor.
- Complete the "Learn with AI Checkpoint" survey before leaving the lab (link in the manual).

---

## Lab 3 – Pipelining

### Goal
Analyse the timing of a non-pipelined 6x6-bit 2's complement (Baugh-Wooley) array multiplier, then split it into two pipeline stages to reach a **5.5 ns clock (181.8 MHz)**, versus 9 ns (111.1 MHz) for the original. This is about a 64% increase in clock frequency.

### Files

| File | Description |
|------|-------------|
| `AM_top.v` | Top module with input/output registers. You modify it in Task 3. |
| `array_mult_6Bit.v` | Non-pipelined 6-bit multiplier (matches Fig. 3 in the manual). |
| `multA.v` | Pipeline stage 1: first three partial products, produces 10-bit `Pa`. |
| `multB.v` | Pipeline stage 2: takes `a`, `b` and `Pin[9:0]`, produces the 12-bit product. |
| `AM_top_tb.v` | Testbench with a 10 ns clock (reused for Tasks 2 and 3). |
| `Lab3.xdc` | Constraints; you edit the clock period. |
| `array_mult_parameterised.v` | Optional: N-bit x N-bit version (set to 8x8). |

### Background
The multiplier uses the Baugh-Wooley algorithm, so no sign extension is needed. Ripple-carry adders are used because the FPGA carry chain makes them fast. The critical path is **15 full-adder delays**. Placing a register between the 3rd and 4th adder rows splits it into about **10** (top) and **9** (bottom).

### Tasks

**Task 1 – Non-pipelined timing (9 ns)**
1. Create the `Lab3` project and add `AM_top.v`, `array_mult_6Bit.v` and `Lab3.xdc`.
2. Set the clock constraint:
   ```
   create_clock -add -name sys_clk_pin -period 9 -waveform {0 4.5} [get_ports clk]
   ```
3. Run synthesis and confirm the resources: 2 x 6-bit registers, 1 x 12-bit register, 5 x 7-bit adders.
4. Run **Report Timing Summary** and check that the timing constraints are met. WNS and WHS should be a fraction of a ns. Longest path delay is about 9 ns minus WNS.
5. **Take a screenshot of the Design Timing Summary** for assessment.

**Task 2 – Simulation of the non-pipelined design**
1. Add `AM_top_tb.v` as a simulation source and run a behavioural simulation.
2. Add `a_r`, `b_r` (under `uut`) to the waveform and move `result[11:0]` to the bottom. Restart and run again, and set the radix to signed decimal.
3. Check the results are correct. The registered inputs are clock-aligned and the result is delayed by one clock cycle.

**Task 3 – Pipelined multiplier (5.5 ns)**
1. Create a new project and add `multA.v` and `multB.v` (`multA` does not use `a[5:4]`, `multB` does not use `a[3:0]`).
2. Edit `AM_top.v`:
   - Remove the `array_mult_6Bit` instance and instantiate `multA` and `multB`.
   - Add pipeline registers (`reg`) and module output wires: `a_r1`, `b_r1`, `a_r2`, `b_r2`, `Pin[9:0]`, plus wires `Pa[9:0]` and `Pb[11:0]`, and `result[11:0]`. Note that `multB` has the extra `Pin` input.
   - In the `always @(posedge clk)` block: on `rst`, reset all pipeline registers and `result` to 0; otherwise load the stage-1 registers from the inputs and shift stage 1 into stage 2.
3. Synthesise to catch errors, then change the clock constraint:
   ```
   create_clock -add -name sys_clk_pin -period 5.5 -waveform {0 2.75} [get_ports clk]
   ```
4. Synthesise again, open **Report Timing Summary** and confirm the constraints are met. **Take a screenshot of the Design Timing Summary.**
5. Re-run the Task 2 testbench. Add `a_r1`, `a_r2`, `b_r1`, `b_r2`, `Pin`, then a divider, then `Pa` and `Pb`, with `result[11:0]` at the bottom. Verify the results.
6. Answer: **why is `result` non-zero just after reset?** (Hint: think about the constant terms in the Baugh-Wooley partial-product array and what the combinational logic produces when its inputs are all zero.)

**Optional:** compare `array_mult_parameterised.v` (e.g. `array_mult #(.SIZE(6)) uut (.a(a), .b(b), .P(P));`) with the non-parameterised 6-bit version. They should use the same resources and give identical hardware.

### Deliverables
- Timing summary screenshots for both the 9 ns and 5.5 ns designs.
- Show the pipelined simulation to your lab supervisor.

### Warnings that can be ignored
- Task 1 synthesis: `[Constraints 18-5210] No constraints selected for write.`
- Task 3 synthesis: `[Synth 8-3331] design multB has unconnected port a[3]` (and 5 more like it), plus `[Constraints 18-5210]`.

---

## Notes

- **Lab 2 warnings that can be ignored:** unconnected-port messages from out-of-context IP runs; `[Timing 38-316]` clock period mismatch (20 ns vs 10 ns); `anode_L[3]` and `anode_L[2]` driven by constant 1 (the two MSBs are unused). Implementation and bitstream generation should produce **no** warnings.
- The Lab 2 manual refers to the "ATLYS board" in one place; the board used throughout is the **Basys 3**.
- The Verilog sources, `.xdc` files and testbenches are distributed in the module's zip files on NTUlearn. This README is based on the two lab manuals only, so file contents are described from the manuals rather than from the code itself.# SC2103 Digital System Design – Labs 2 and 3

Lab work for SC2103 (NTU) on the **Digilent Basys 3** board (Artix-7 `xc7a35tcpg236-1`) using **Xilinx Vivado**.

| Lab | Topic | Summary |
|-----|-------|---------|
| Lab 2 | Memory Primitives | A 64 x 8-bit LUT-based distributed RAM, simulated and then run on the board. |
| Lab 3 | Pipelining | A 6x6-bit 2's complement array multiplier, sped up from a 9 ns to a 5.5 ns clock by adding a pipeline register. |

> **Tip:** create every Vivado project on a **local drive**, not a network drive.

---

## Lab 2 – Memory Primitives

### Goal
Design, simulate and implement a distributed RAM circuit, and use the board's switches, buttons and seven-segment display to store and read back values.

### Files

| File | Source | Description |
|------|--------|-------------|
| `Lab2_top.v` | You write | Top module: RAM + 8-bit register + output mux. |
| `Lab2_mem` | Vivado IP | Distributed Memory Generator, single-port RAM, depth 64, width 8, unregistered I/O. |
| `Lab2_top_tb.v` | You write | Testbench with a 10-timestep clock. |
| `Lab2_imp.v` | Provided | Board-level top; instantiate `Lab2_top` and connect `d_out` to `tmp_data`. |
| `clkgen.v`, `seven_seg.v` | Provided | Clock generator and seven-segment driver. |
| `Lab2.xdc` | Provided (you edit) | Pin constraints. |

### Circuit (`Lab2_top`)

- **Inputs:** `clk`, `rst`, `write_en`, `save_data`, `show_reg` (1 bit each); `d_in[7:0]`
- **Output:** `d_out[7:0]`
- **Internal signals:** `reg_d[7:0]` (register), `mem_d[7:0]` (RAM output)

Behaviour:
- The RAM address is `d_in[5:0]`, the RAM data in is `reg_d`, and `write_en` is the write enable.
- `reg_d` resets to 0 on `rst`; otherwise it loads `d_in` when `save_data` is high.
- `d_out = show_reg ? mem_d : reg_d`

### Tasks

1. **Design.** Create the project, generate `Lab2_mem` from the IP Catalog, paste in the instantiation template from `Lab2_mem.veo` (rename the instance, e.g. `U1`), and write the register and mux logic. Synthesise, then check the utilisation report: which elements were inferred, how many LUTs and registers are used and for what, and where the memory sits. Check the elaborated schematic against the block diagram.
2. **Simulate.** Write `Lab2_top_tb` (inputs as `reg`, outputs as `wire`, all inputs 0 except `rst` = 1, clock toggling every 5). Apply the stimulus sequence from the manual (Fig. 2). Add `reg_d` and `mem_d` to the waveform. Expected `d_out` sequence: **0, 15, A3, 87, 15, 87**. You may need to restart and run the simulation a couple of times to populate `reg_d` and `mem_d`. **Keep the simulator window open for assessment.**
3. **Implement on the board.** Add `Lab2_top` to `Lab2_imp.v`, update `Lab2.xdc`, set your bench number in `seven_seg.v` (`benchNo_Hi` / `benchNo_Lo`, currently 95; you may be given an offset), then synthesise, implement, generate the bitstream and program the board.

### Pin mapping

| Signal | Board control | Pin |
|--------|---------------|-----|
| `d_in[7:0]` | SW7 – SW0 | add to `Lab2.xdc` |
| `show_reg` | btnL | W19 |
| `write_en` | btnC | U18 |
| `save_data` | btnR | T17 |
| `rst` | btnU | T18 (already connected) |
| `sel` | btnD | U17 (already connected) |
| `sClk` | LED7 | V14 (already connected) |

### Using the board
Set a value on the switches, then **press and hold** the button until the `sClk` LED flashes on, then release. To store a value at an address:

1. Set the data on SW7–SW0, press `save_data` (btnR).
2. Set the address on the switches, press `write_en` (btnC).
3. Set the address again and press `show_reg` (btnL) to read it back.

### Deliverables
- Show the Task 2 simulator window **and** the design running on the board to your lab supervisor.
- Complete the "Learn with AI Checkpoint" survey before leaving the lab (link in the manual).

---

## Lab 3 – Pipelining

### Goal
Analyse the timing of a non-pipelined 6x6-bit 2's complement (Baugh-Wooley) array multiplier, then split it into two pipeline stages to reach a **5.5 ns clock (181.8 MHz)**, versus 9 ns (111.1 MHz) for the original. This is about a 64% increase in clock frequency.

### Files

| File | Description |
|------|-------------|
| `AM_top.v` | Top module with input/output registers. You modify it in Task 3. |
| `array_mult_6Bit.v` | Non-pipelined 6-bit multiplier (matches Fig. 3 in the manual). |
| `multA.v` | Pipeline stage 1: first three partial products, produces 10-bit `Pa`. |
| `multB.v` | Pipeline stage 2: takes `a`, `b` and `Pin[9:0]`, produces the 12-bit product. |
| `AM_top_tb.v` | Testbench with a 10 ns clock (reused for Tasks 2 and 3). |
| `Lab3.xdc` | Constraints; you edit the clock period. |
| `array_mult_parameterised.v` | Optional: N-bit x N-bit version (set to 8x8). |

### Background
The multiplier uses the Baugh-Wooley algorithm, so no sign extension is needed. Ripple-carry adders are used because the FPGA carry chain makes them fast. The critical path is **15 full-adder delays**. Placing a register between the 3rd and 4th adder rows splits it into about **10** (top) and **9** (bottom).

### Tasks

**Task 1 – Non-pipelined timing (9 ns)**
1. Create the `Lab3` project and add `AM_top.v`, `array_mult_6Bit.v` and `Lab3.xdc`.
2. Set the clock constraint:
   ```
   create_clock -add -name sys_clk_pin -period 9 -waveform {0 4.5} [get_ports clk]
   ```
3. Run synthesis and confirm the resources: 2 x 6-bit registers, 1 x 12-bit register, 5 x 7-bit adders.
4. Run **Report Timing Summary** and check that the timing constraints are met. WNS and WHS should be a fraction of a ns. Longest path delay is about 9 ns minus WNS.
5. **Take a screenshot of the Design Timing Summary** for assessment.

**Task 2 – Simulation of the non-pipelined design**
1. Add `AM_top_tb.v` as a simulation source and run a behavioural simulation.
2. Add `a_r`, `b_r` (under `uut`) to the waveform and move `result[11:0]` to the bottom. Restart and run again, and set the radix to signed decimal.
3. Check the results are correct. The registered inputs are clock-aligned and the result is delayed by one clock cycle.

**Task 3 – Pipelined multiplier (5.5 ns)**
1. Create a new project and add `multA.v` and `multB.v` (`multA` does not use `a[5:4]`, `multB` does not use `a[3:0]`).
2. Edit `AM_top.v`:
   - Remove the `array_mult_6Bit` instance and instantiate `multA` and `multB`.
   - Add pipeline registers (`reg`) and module output wires: `a_r1`, `b_r1`, `a_r2`, `b_r2`, `Pin[9:0]`, plus wires `Pa[9:0]` and `Pb[11:0]`, and `result[11:0]`. Note that `multB` has the extra `Pin` input.
   - In the `always @(posedge clk)` block: on `rst`, reset all pipeline registers and `result` to 0; otherwise load the stage-1 registers from the inputs and shift stage 1 into stage 2.
3. Synthesise to catch errors, then change the clock constraint:
   ```
   create_clock -add -name sys_clk_pin -period 5.5 -waveform {0 2.75} [get_ports clk]
   ```
4. Synthesise again, open **Report Timing Summary** and confirm the constraints are met. **Take a screenshot of the Design Timing Summary.**
5. Re-run the Task 2 testbench. Add `a_r1`, `a_r2`, `b_r1`, `b_r2`, `Pin`, then a divider, then `Pa` and `Pb`, with `result[11:0]` at the bottom. Verify the results.
6. Answer: **why is `result` non-zero just after reset?** (Hint: think about the constant terms in the Baugh-Wooley partial-product array and what the combinational logic produces when its inputs are all zero.)

**Optional:** compare `array_mult_parameterised.v` (e.g. `array_mult #(.SIZE(6)) uut (.a(a), .b(b), .P(P));`) with the non-parameterised 6-bit version. They should use the same resources and give identical hardware.

### Deliverables
- Timing summary screenshots for both the 9 ns and 5.5 ns designs.
- Show the pipelined simulation to your lab supervisor.

### Warnings that can be ignored
- Task 1 synthesis: `[Constraints 18-5210] No constraints selected for write.`
- Task 3 synthesis: `[Synth 8-3331] design multB has unconnected port a[3]` (and 5 more like it), plus `[Constraints 18-5210]`.

---

## Notes

- **Lab 2 warnings that can be ignored:** unconnected-port messages from out-of-context IP runs; `[Timing 38-316]` clock period mismatch (20 ns vs 10 ns); `anode_L[3]` and `anode_L[2]` driven by constant 1 (the two MSBs are unused). Implementation and bitstream generation should produce **no** warnings.
- The Lab 2 manual refers to the "ATLYS board" in one place; the board used throughout is the **Basys 3**.
- The Verilog sources, `.xdc` files and testbenches are distributed in the module's zip files on NTUlearn. This README is based on the two lab manuals only, so file contents are described from the manuals rather than from the code itself.
