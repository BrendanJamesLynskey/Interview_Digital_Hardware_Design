# FPGA Architecture

## Overview

Field-Programmable Gate Arrays (FPGAs) are integrated circuits whose logic function can
be configured after manufacture. Understanding FPGA architecture — not just at the
"it has LUTs" level but at the structural level — is a prerequisite for effective FPGA
design and is heavily tested in interviews at companies that ship FPGA-based products
or have FPGA prototyping flows.

---

## Concept Reference

### FPGA Family Overview

| Vendor   | Family       | Process   | Key Features |
|----------|-------------|-----------|--------------|
| Xilinx/AMD | UltraScale+ | TSMC 16nm | 6-input LUT, DSP48E2, UltraRAM |
| Xilinx/AMD | Versal      | TSMC 7nm  | AI Engines, CIPS, NoC |
| Intel/Altera | Stratix 10 | Intel 14nm | HyperFlex, Hyperflex fabric |
| Intel/Altera | Agilex     | Intel 10nm | DSP-in-fabric, PCIe 5.0 |
| Lattice  | CrossLink-NX | 28nm      | Low power, vision |
| Microchip | PolarFire   | TSMC 28nm | Low power, security |

### CLB / LAB Structure

The fundamental unit of FPGA logic. Xilinx calls it a CLB (Configurable Logic Block),
Intel calls it a LAB (Logic Array Block).

```
Xilinx UltraScale CLB:
+-----------+
|  CLB      |
|  +------+ |
|  |  LE  | |  <- 8 Logic Elements (LEs) per CLB
|  |  LE  | |
|  |  LE  | |
|  |  LE  | |
|  +------+ |
+-----------+

Each Logic Element contains:
  - 6-input LUT (implements any 6-variable Boolean function)
  - Carry chain logic (dedicated fast-carry for arithmetic)
  - Flip-flop (D-type, with CE, SR, configurable clock polarity)
  - Output MUX (select LUT output, FF output, or carry)
```

### Lookup Table (LUT)

An N-input LUT is a 2^N-entry SRAM. Each entry stores one bit of the truth table.
The input combination selects which SRAM bit is the output.

```
4-input LUT implementing F = A AND B:

SRAM contents (16 entries):
A B C D | F
0 0 0 0 | 0   <- entry 0
0 0 0 1 | 0
...
1 1 0 0 | 1   <- entry 12: A=1, B=1, C=0, D=0 -> F=1
1 1 0 1 | 1
1 1 1 0 | 1
1 1 1 1 | 1

Address = {A, B, C, D}; output = SRAM[address]
```

A 6-input LUT implements ANY Boolean function of up to 6 variables.
Two 5-input functions sharing inputs can be implemented by splitting the 6-LUT into two 5-LUTs
(O5 and O6 outputs on Xilinx).

### Block RAM (BRAM)

Dedicated memory blocks built into the FPGA fabric. Not implemented using LUTs.

```
Xilinx 36Kb BRAM:
- 36 Kbits of memory
- Configurable as 32Kx1, 16Kx2, 8Kx4, 4Kx9, 2Kx18, or 1Kx36
- True dual-port: two independent read/write ports
- Output register (pipeline register): adds 1 cycle latency, increases clock frequency
- ECC support on wide configurations
- SDP (Simple Dual Port) mode: one read, one write port (full width)
```

### DSP Block (DSP48E2)

A hardened multiply-accumulate block. Avoids using LUTs for arithmetic.

```
DSP48E2 structure:
A[29:0] ---+                        +--> ACOUT (cascade to next DSP)
            |  [Pre-adder]           |
B[17:0] ---+-->[A±D] --> [27×18 Mult] --> [P-reg] --> P[47:0]
                              |
D[26:0] ---> [Pre-adder] ----+
                              |
C[47:0] ---> [Post-adder: Mult + C] --> P[47:0]

Operations: P = A*B, P = A*B+C, P = A*B+D, P = P + A*B (accumulate)
Cascade: chain multiple DSPs for wider multiplications (e.g., 48-bit × 48-bit)
```

### PLL / MMCM (Clock Management)

- **PLL (Phase-Locked Loop):** Multiplies/divides the input clock, adjusts phase.
  One or two output clocks. Limited phase shift resolution.
- **MMCM (Mixed-Mode Clock Manager, Xilinx UltraScale):** Up to 7 output clocks,
  fractional division, fine phase shift, spread-spectrum.

```
Ref Clock (e.g., 100 MHz) --> [MMCM] --> CLK_OUT0: 200 MHz
                                      --> CLK_OUT1: 125 MHz
                                      --> CLK_OUT2: 100 MHz shifted 90°
                                      --> CLK_OUT3: 50 MHz
```

**Lock indicator:** The `LOCKED` output from the PLL/MMCM goes high when the output
clock is stable and phase-locked. Always use `LOCKED` to hold the design in reset
until the clocks are stable.

### I/O Banks

FPGA I/O pins are grouped into banks. Each bank:
- Shares a VCCIO supply (determines I/O voltage standard: 3.3V, 2.5V, 1.8V, 1.2V).
- Has dedicated IOSERDES: serializer/deserializer for high-speed I/O.
- Has input delay elements (IDELAY): calibrate setup/hold margins for source-synchronous interfaces.
- HP (High-Performance) banks: low voltage (< 1.8V), high speed.
- HR (High-Range) banks: support up to 3.3V, moderate speed.

### Configuration

FPGAs are configured by loading a **bitstream** into internal SRAM at power-up:
- JTAG: direct programming via IEEE 1149.1 TAP (used in lab, not production boot).
- SPI Flash: FPGA loads bitstream from an external flash on power-up (most common).
- SelectMAP/BPI: parallel configuration for faster load times.
- PCIe: streaming bitstream from host PC (dynamic reconfiguration).

**Partial Reconfiguration (PR):**
A defined region of the FPGA (Reconfigurable Partition) can be reprogrammed at runtime
without affecting the rest of the design. Used for:
- Swapping functions (e.g., different codec algorithms in a video chip).
- Reducing total resource usage (time-multiplex functions).
- Remote field updates (swap protocol stacks without system downtime).

---

## Tier 1 — Fundamentals

### Q1. What is a LUT and how does it implement arbitrary Boolean functions?

**Answer:**

A Look-Up Table (LUT) is a small SRAM that implements Boolean logic. An N-input LUT
contains 2^N one-bit memory cells. The N input signals act as an address to select one
of the memory cells. The selected cell's stored value is the output.

For a 6-input LUT: 2^6 = 64 configuration bits. These 64 bits can be set to implement
ANY Boolean function of the 6 inputs. If the desired function has 1 in a particular
row of its truth table, the corresponding LUT cell is programmed to 1.

**Example:** Implement F = (A AND B) OR (C AND D):

| A | B | C | D | E | F (unused=0) | F |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| ... | | | | | | |
| 1 | 1 | 0 | 0 | 0 | 0 | 1 |  (A=1, B=1 → 1)
| 0 | 0 | 1 | 1 | 0 | 0 | 1 |  (C=1, D=1 → 1)

These truth table values are loaded into the LUT's SRAM during configuration.
At runtime, {A,B,C,D,E,F_input} select the cell, which drives the output.

**Key implication:** FPGA synthesis maps logic to LUTs automatically. The tool partitions
the design into sub-functions of ≤ N inputs, maps each to a LUT, and places+routes the LUTs.
Multi-input functions that exceed one LUT's fan-in are split across multiple LUTs.

---

### Q2. What is the difference between block RAM and distributed RAM in an FPGA?

**Answer:**

**Block RAM (BRAM):** Dedicated, hardened memory macro located at fixed positions in
the FPGA fabric. Not connected to the routing fabric the same way LUTs are.

| Property | Block RAM | Distributed RAM (LUT RAM) |
|----------|-----------|--------------------------|
| Implemented by | Hardened SRAM macros | LUTs configured as SRAM |
| LUT consumption | None | 1 LUT per 16-64 bits |
| Size | 18Kb or 36Kb per block | ~32 bits per 6-LUT |
| Latency | 1-2 cycles (synchronous) | Asynchronous or 1 cycle |
| Clock frequency | Higher (dedicated paths) | Depends on LUT routing |
| Read ports | 2 (BRAM) | Up to 1 write, N reads |
| Suitable for | FIFOs, large arrays (>1Kb) | Small lookup tables, shift registers |
| Power | Higher per bit (standby) | Lower for small memories |

**When to use BRAM:** Line buffers in image processing (hundreds of pixels), packet
buffers in networking, instruction cache/data cache in soft-core CPUs (MicroBlaze, NIOS II).

**When to use distributed RAM:** Small register files (8-16 entries), coefficient tables,
small FIFOs (< 512 bits), shift registers used as delay lines (SRL16E in Xilinx).

**Common mistake:** Using BRAM for a 16-entry register file. The BRAM is 18Kb but the
design only uses 16 × 32 = 512 bits. The rest is wasted, and BRAM initialization/reset
adds complexity. A 16-entry register file is far more efficiently implemented with LUTs
(16 × 32 = 512 bits → 512 / 64 = 8 LUTs as 64-bit SRL64).

---

### Q3. What is a DSP block and why should arithmetic be mapped to DSP blocks rather than LUTs?

**Answer:**

A DSP block (DSP48E2 in Xilinx UltraScale, DSP in Intel Agilex) is a hardened arithmetic
unit that efficiently implements multiply-accumulate (MAC) operations.

**Why DSP blocks instead of LUTs:**

1. **Speed:** A DSP48E2 computes a 27×18-bit multiplication in one pipeline stage.
   The same operation in LUTs requires a Wallace tree of carry-save adders (4-6 LUT levels
   of delay) — dramatically slower.

2. **Area:** A 27×18 multiplier in LUTs requires ~100+ LUTs. The DSP block uses none.

3. **Power:** Dedicated silicon is more power-efficient per operation than equivalent
   LUT-based logic.

4. **Cascade:** DSP blocks have dedicated cascade connections (ACOUT, BCOUT, PCOUT).
   Cascading 4 DSP48E2s implements a 54-bit × 36-bit multiplier without routing fabric,
   running at full clock speed.

**Inference vs instantiation:**
- Synthesis tools infer DSP usage from `*` operator: `product <= a * b;`
- Manual instantiation (`DSP48E2 inst (...)`) provides full control over pre-adder,
  post-adder, and accumulator modes.

**When LUT arithmetic is appropriate:**
- Very narrow operations (4-bit adder) — DSP block is overkill.
- Operations that don't fit DSP structure (bit reversals, parity).
- When all DSP blocks are already consumed.

---

### Q4. What is partial reconfiguration and what hardware mechanisms support it?

**Answer:**

**Partial reconfiguration (PR)** allows a region of the FPGA (a **Reconfigurable
Partition**, RP) to be reprogrammed at runtime without disturbing the static logic
(the rest of the design that continues operating).

**Hardware mechanisms:**

1. **Internal Configuration Access Port (ICAP):** A dedicated port that allows the
   FPGA fabric itself to read and write the configuration memory. A soft processor
   or DMA engine can stream a partial bitstream to ICAP without halting the device
   or using JTAG.

2. **PR Controller IP:** Xilinx provides a PR Controller soft IP that manages the
   ICAP interface, handles partial bitstream loading, and controls the handshake
   between the static and reconfigurable regions (using decoupling modules to
   prevent X-propagation into static logic during reconfiguration).

3. **Decoupler:** During PR, the partial region's outputs may be undefined
   (tri-stated or X). A decoupler module sits on the boundary between static and
   reconfigurable logic, holding outputs at safe constant values during reconfiguration.

4. **Configuration SRAM isolation:** The FPGA architecture ensures that the PR region's
   SRAM cells can be written (reconfigured) while the static region's SRAM cells are
   untouched.

**Design flow:**
1. Define RP boundaries in floorplan (Pblock in Xilinx Vivado).
2. Synthesize and implement the static design once.
3. For each configuration of the RP, synthesize and implement only the RP logic.
4. Generate partial bitstreams — one per RP configuration.
5. At runtime, load partial bitstreams via ICAP or PCIe.

**Practical constraint:** Partial bitstreams for a given device/platform are fixed.
You cannot PR a design from one FPGA family onto another device.

---

### Q5. What is the I/O delay element (IDELAY) and when is it used?

**Answer:**

IDELAY (Input Delay, also called ODELAY for output) is a calibratable delay element
in the FPGA's I/O block. It introduces a programmable delay (typically 0-1.25 ns in
512 steps) on an input or output signal.

**Use case: Source-synchronous interfaces (DDR, LVDS, SERDES):**

In a source-synchronous interface, the clock travels the same path as the data.
At the FPGA input, clock and data both have launch latency from the sending device.
To sample data correctly, the sampling clock and data must be aligned (data centered in
the clock cycle at the point of capture).

```
External device:
  CLK_out (from device) ----[PCB trace]----> FPGA CLK_in
  DATA_out (from device) ---[PCB trace]----> FPGA DATA_in

At FPGA input, DATA_in has a setup/hold window relative to CLK_in.
IDELAY shifts DATA_in by a known amount to center it in the window:

  CLK_in  ----+----+---- (no delay)
  DATA_in --[IDELAY]--- (delay adjusted to center data in clock window)
       FF samples DATA_in at CLK_in edge
```

**Calibration:** IDELAY is calibrated using a reference clock (IDELAYCTRL) that
provides a calibrated delay step size. Without calibration, the step size varies
significantly with voltage and temperature (PVT).

**IODELAY2 (Xilinx):** IDELAY in newer devices supports self-calibration with a
200 MHz reference clock, giving a step of ~5 ps. The calibration is invoked by
asserting the `IDELAYCTRL.RST` pin at power-up.

---

## Tier 2 — Intermediate

### Q6. Explain the difference between synchronous and asynchronous FIFO in the context of FPGA BRAM implementation.

**Answer:**

A **synchronous FIFO** has a single clock. Read and write operations share the same
clock domain. This is straightforward: a pointer counter and full/empty flags can use
simple binary arithmetic.

```verilog
// Synchronous FIFO using BRAM (conceptual)
always @(posedge clk) begin
    if (wr_en && !full)  begin mem[wr_ptr] <= wr_data; wr_ptr <= wr_ptr + 1; end
    if (rd_en && !empty) begin rd_data <= mem[rd_ptr]; rd_ptr <= rd_ptr + 1; end
end
full  = ((wr_ptr + 1) == rd_ptr);
empty = (wr_ptr == rd_ptr);
```

An **asynchronous FIFO** has separate read and write clocks. The read pointer (in read
clock domain) and write pointer (in write clock domain) must be compared to generate
full/empty flags. Directly comparing binary pointers across clock domains is unsafe
(multi-bit CDC). Solution:

1. Maintain binary pointers in their respective domains for address generation.
2. Convert to Gray code before synchronizing across domains.
3. Compare Gray-coded pointers to generate full/empty.

**BRAM-specific consideration for async FIFO:**
- BRAM read and write ports are in different clock domains (native BRAM dual-port feature).
- The address presented to BRAM is the binary pointer (no need to convert back from Gray
  for addressing — use the binary pointer directly for BRAM address).
- Full/empty logic uses the synchronized Gray-coded pointers.

**Output register mode:** BRAM has an optional pipeline register on the read data.
For async FIFOs, enable the output register to increase the achievable read clock
frequency. This adds one cycle of read latency — adjust rd_ptr timing accordingly.

---

### Q7. How does the FPGA carry chain improve adder performance? What is its limitation?

**Answer:**

**The problem:** A standard LUT-based adder for N bits requires N LUTs, and carry must
propagate through each LUT's routing delay. At 100-200 ps per LUT + routing segment,
a 32-bit adder could be 5-8 ns (insufficient for 500 MHz+).

**Carry chain solution:** FPGA devices include dedicated, hardwired carry chains (CARRY4
in Xilinx, a chain of carry-out to carry-in connections) that run vertically through the
CLB column with ~10-30 ps per stage — 10-20x faster than routing-based carry.

```
   CLB[0]: LUT computes P0, G0; carry chain computes C1 = G0 + P0*C0
   CLB[1]: LUT computes P1, G1; carry chain computes C2 = G1 + P1*C1
   ...
   CLB[N-1]: carry chain computes Cout
```

Each CARRY4 primitive handles 4 bits of carry. A 32-bit adder uses 8 CARRY4 instances
in a chain, with carry propagating along the dedicated fast path.

**Maximum useful chain length:**
Beyond 32-48 bits, the carry chain itself becomes the critical path (carry has to travel
a significant physical distance through the silicon). For 64-bit adders, the chain delay
may exceed one clock period at >500 MHz. Solutions:
- Use DSP cascade for the upper bits.
- Add a pipeline register at bit 32 (split into two 32-bit stages with registered carry).
- Use the FPGA's dedicated MAC operations if the design permits.

**Limitation on routing:** Carry chains are local to one column. A chain that needs to
continue through routing (because a column is full or a different module is placed in
between) incurs a routing penalty — the carry must traverse normal routing, negating the
carry chain benefit. The placer must be constrained to keep the adder in one column.

---

### Q8. What is SERDES and how is it used for high-speed I/O on FPGAs?

**Answer:**

**SERDES (Serializer/Deserializer)** converts between parallel data (processed at the
FPGA core frequency) and serial data (transmitted at a much higher line rate).

```
TX path (parallel to serial):
  Core: 32-bit parallel @ 250 MHz
  OSERDES: 32:1 serialization → 8 Gbps serial on I/O pin

RX path (serial to parallel):
  I/O pin: 8 Gbps serial
  ISERDES: 1:32 deserialization → 32-bit parallel @ 250 MHz to core
```

**FPGA SERDES types:**

1. **Soft SERDES (IOSERDES):** Built from ISERDES/OSERDES primitives in the I/O block.
   Rates: typically 1-1.6 Gbps per lane. Used for DDR memory interfaces (DDR4 @ 3200 MT/s
   = 1.6 Gbps/pin), LVDS camera links, UART at high baud rates.

2. **GTY/GTH/GTZ transceivers (Xilinx):** Full hardened multi-gigabit transceivers.
   Rates: 1-58 Gbps per lane (GTZ in UltraScale+). Include clock/data recovery (CDR),
   equalization, pre-emphasis, 8b/10b or 64b/66b encoding, FEC. Used for PCIe, 100GbE,
   SATA, USB 3.x.

**Clock data recovery (CDR):** At the receiver, there is no separate clock wire for
high-speed serial links. The CDR circuit extracts the clock from the incoming data stream
(using the data transitions) and uses it to sample the data bits.

---

## Tier 3 — Advanced

### Q9. Describe the FPGA place-and-route (P&R) flow. What are the key steps and what can cause timing closure failures?

**Answer:**

**FPGA implementation flow:**

```
RTL Code
    |
    v
[Synthesis]     -- Maps RTL to FPGA primitives (LUTs, FFs, BRAM, DSP)
    |               Tool: Vivado synthesis, Quartus synthesis
    v
[Optimization] -- Technology mapping, LUT packing, timing-driven opt
    |
    v
[Placement]    -- Assigns each primitive to a specific FPGA site (CLB, BRAM, DSP)
    |               Tool optimizes for timing and routability
    v
[Routing]      -- Connects placed primitives using FPGA routing resources
    |               (programmable interconnects)
    v
[Timing Analysis] -- Static timing analysis of all paths
    |               Reports setup/hold slack, Fmax
    v
[Bitstream Gen] -- Writes configuration SRAM values to .bit file
```

**Causes of timing closure failure:**

1. **Critical path too long:** Combinational logic exceeds the clock period minus setup time.
   Fix: pipeline the critical path (add registers), apply retiming, break compound conditions
   into registered pre-decode.

2. **Routing congestion:** Too many signals trying to use the same routing resources in
   a dense area. The router must use longer routes (more delay). Fix: floorplan to
   spread logic, reduce routing density in congested areas.

3. **High fanout nets:** A single net driving thousands of LUT inputs. Each additional
   LUT load adds capacitance, increasing drive delay. Fix: use synthesis replicate option
   to duplicate the driving LUT; or insert a buffer tree.

4. **DSP/BRAM cascade timing:** When DSPs or BRAMs are cascaded, the cascade path must
   fit within one clock period. Restriction: CASCADE signals have dedicated routing (fast)
   but cannot exceed the number of blocks in one column.

5. **Negative slack on hold paths:** Occurs for paths with very short combinational logic.
   Fix: the P&R tool usually auto-fixes hold with buffer insertion. If not, constrain the
   path with a minimum delay constraint.

**Timing closure strategies:**
- Apply Pblocks (floorplan constraints) to keep timing-critical modules local.
- Use `set_multicycle_path` for paths that legitimately take more than one cycle.
- Use `set_false_path` for paths that are never exercised simultaneously (truly asynchronous).
- Increase synthesis/implementation effort level (more runtime, better optimization).
- Pipeline high-frequency paths (retiming or manual register insertion).

---

### Q10. What is FPGA power consumption composed of? How do you reduce dynamic power?

**Answer:**

**FPGA power breakdown:**

| Component | Typical % | Description |
|-----------|-----------|-------------|
| Dynamic (switching) | 40-70% | LUT/FF toggling, routing capacitance |
| Static (leakage) | 20-50% | Transistor subthreshold leakage |
| I/O power | 5-20% | Driving off-chip loads |
| Block RAM standby | 5-15% | Idle BRAM banks draw current |
| DSP standby | 1-5% | Idle DSP blocks |
| PLL/MMCM | 1-5% | VCO power |

Dynamic power = C × V² × f × α (capacitance × voltage² × frequency × activity factor)

**Reduction techniques:**

1. **Clock gating:** Disable the clock to idle logic using enable signals on clock ports
   of FFs (`CE` input). Xilinx synthesis automatically inserts BUFGCE for gated clocks
   when using `always @(posedge clk) if (en) ...` — the CE of every FF driven by this
   always block is connected to `en`, saving the clock-edge propagation power.

2. **Lower clock frequency:** Power is linear in frequency. Use the minimum frequency
   that meets performance requirements.

3. **Reduce toggle rate:** Design FSMs to minimize unnecessary state changes. Use
   Gray-coded state encoding (only one bit changes per transition = half the toggling).

4. **Block RAM power gating:** Xilinx BRAMs have an output register (`DO_REG=1`) that
   can be clock-gated separately. When a BRAM is idle, gate its output register clock.

5. **Reduce voltage (VCC):** Lower core voltage reduces power quadratically. Some FPGAs
   support multiple voltage options for the core supply. But lower voltage reduces timing
   margin and performance.

6. **Resource sharing:** Sharing multipliers (time-multiplexing one DSP for multiple
   multiplications) reduces overall DSP count and thus standby power.

7. **Vivado power optimization:** Enables `power_opt_design` in the implementation flow,
   which automatically inserts fine-grained clock gating at FF enable inputs.

**Power estimation tool:** Xilinx Power Estimator (XPE) before implementation;
Vivado report_power after implementation (uses switching activity from simulation or
vectorless analysis).
