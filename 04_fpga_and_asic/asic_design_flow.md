# ASIC Design Flow

## Overview

The RTL-to-GDSII flow transforms a behavioral hardware description into a physical
layout ready for semiconductor fabrication. Mastery of this flow — what each step
does, what can go wrong, and how decisions at one step affect subsequent steps — is
expected of senior ASIC design engineers. This file covers the full flow with emphasis
on the concepts most commonly tested in interviews.

---

## Concept Reference: RTL-to-GDSII Overview

```
Specification / Architecture
         |
         v
    [RTL Design]              <- Verilog/SystemVerilog, VHDL
         |
         v
    [Functional Verification] <- UVM testbenches, formal verification
         |
         v
    [Synthesis]               <- RTL -> gate-level netlist (Synopsys DC, Cadence Genus)
         |
         v
    [DFT Insertion]           <- Scan chain, BIST, boundary scan (Mentor Tessent, Synopsys DFT Compiler)
         |
         v
    [Floorplanning]           <- Die size, block placement, power grid, I/O ring
         |
         v
    [Placement]               <- Standard cell placement (Cadence Innovus, Synopsys ICC2)
         |
         v
    [Clock Tree Synthesis]    <- Build balanced clock distribution network
         |
         v
    [Routing]                 <- Global routing, detail routing, via optimization
         |
         v
    [Sign-Off]                <- STA (PrimeTime), LVS, DRC, power, IR drop
         |
         v
    [Tape-Out]                <- GDSII to foundry
         |
         v
    [Manufacturing & Test]    <- Wafer fabrication, dicing, ATE testing
```

---

## Tier 1 — Fundamentals

### Q1. What is logic synthesis? What are its inputs and outputs?

**Answer:**

**Logic synthesis** is the automated translation of RTL (Register Transfer Level) code
into a technology-specific gate-level netlist.

**Inputs:**
1. **RTL source files** (Verilog/SystemVerilog/VHDL).
2. **Technology library** (Liberty .lib files): describes standard cells with timing
   (cell delay, input slew, output load), power (leakage, dynamic), area, and function.
3. **Design constraints** (SDC - Synopsys Design Constraints): clock definitions,
   input/output delays, false paths, multicycle paths, maximum area.

**Output:**
1. **Gate-level netlist**: instantiations of standard cells from the library, connected
   by wires. No more behavioral constructs — only AND, OR, NOT, DFF, MUX, etc.
2. **Standard Delay Format (SDF)**: annotated timing information for gate-level simulation.
3. **Synthesis report**: timing slack, area, power estimate, design rule violations.

**Key synthesis steps:**
1. **Elaboration / parsing**: Read RTL, check syntax, build internal representation.
2. **Technology-independent optimization**: Boolean minimization, constant propagation,
   dead code elimination, sharing common subexpressions.
3. **Technology mapping**: Map the optimized logic to available standard cells (matching
   gates from the technology library).
4. **Technology-dependent optimization**: Resizing cells (drive strength), buffer insertion,
   restructuring to meet timing constraints.

**What synthesis cannot do:**
- Fix CDC (clock domain crossing) problems — it is not timing-aware between domains.
- Optimize across module boundaries if they are black-boxed.
- Guarantee timing closure — it provides a netlist estimate; P&R determines final timing.

---

### Q2. What is a standard cell library? What information does a Liberty (.lib) file contain?

**Answer:**

A **standard cell library** is a collection of pre-designed, pre-characterized logic
gates (AND, OR, DFF, MUX, etc.) for a specific process node and voltage/temperature corner.
A typical library contains hundreds to thousands of cells covering:
- All basic logic functions.
- Multiple drive strengths per function (X1, X2, X4, X8, X16).
- Special cells: clock buffers, tie cells, filler cells, endcaps, decaps.

**Liberty (.lib) file content:**

```
/* Excerpt: 2-input AND gate at typical corner */
cell (AND2X1) {
    area: 2.4;               /* area in library units (typically um^2) */
    cell_leakage_power: 0.12; /* nW at nominal Vdd */

    pin (A) {
        direction: input;
        capacitance: 0.015;  /* fF */
    }
    pin (B) {
        direction: input;
        capacitance: 0.015;
    }
    pin (Z) {
        direction: output;
        function: "A&B";     /* Boolean function */
        timing() {
            related_pin: "A";
            timing_sense: positive_unate;
            cell_rise(table_template_7x7) {
                /* Delay table indexed by input_slew x output_load */
                values("0.10, 0.12, ...",  /* row 1 */
                       "0.15, 0.18, ...", ...);
            }
            rise_transition(table_template_7x7) { ... }
            cell_fall(...) { ... }
            fall_transition(...) { ... }
        }
    }
}
```

**Corners:** A library is characterized at multiple PVT (Process-Voltage-Temperature)
corners:
- **SS (Slow-Slow):** Slow process, low voltage, high temperature — worst-case setup timing.
- **FF (Fast-Fast):** Fast process, high voltage, low temperature — worst-case hold timing.
- **TT (Typical-Typical):** Nominal conditions — used for power estimation.

Synthesis typically runs at the SS corner for setup, FF corner for hold.

---

### Q3. What is DFT? Describe the scan insertion flow.

**Answer:**

**DFT (Design for Testability)** is the set of techniques added to a design to make
manufacturing testing efficient and comprehensive. Without DFT, testing an ASIC requires
extremely complex input sequences to reach internal state and observe outputs — impractical
for large designs.

**Scan insertion flow:**

1. **Synthesis produces a functional netlist** with normal D flip-flops.

2. **DFT compiler reads the netlist** and replaces each D flip-flop with a scan flip-flop
   (which has the extra MUX: normal data input + scan input, controlled by Scan Enable).

3. **Scan chain stitching:** The DFT tool connects all scan flip-flops into one or more
   chains: scan_out of FF_k connects to scan_in of FF_{k+1}.

4. **Scan chain balancing:** The tool distributes FFs approximately equally across all
   chains to minimise test time (total test time = shift_time × num_patterns / num_chains).

5. **ATPG (Automatic Test Pattern Generation):** Using the scan chain structure and the
   gate-level netlist, the ATPG tool (e.g., Synopsys TetraMAX) generates test patterns
   targeting specific fault models (stuck-at, transition delay, bridge, path delay).

6. **DFT sign-off:** Fault coverage report shows what percentage of faults are detected.
   Typical target: > 99% stuck-at coverage.

**Test modes:**

| Mode | SE | Clk | Description |
|------|-----|-----|-------------|
| Functional | 0 | Normal | Normal operation |
| Scan shift | 1 | Slow (scan clock) | Load/unload patterns via scan chain |
| Scan capture | 0 | Fast (1 functional clock) | Apply one functional cycle; capture response |

**Types of scan tests:**
- **Stuck-at test:** Detects stuck-at-0 and stuck-at-1 faults on wires.
- **Transition delay test:** Detects slow-to-rise / slow-to-fall faults (timing defects).
- **Path delay test:** Tests critical timing paths end-to-end.
- **IDDQ test:** Measures supply current in a static state; elevated current indicates
  bridging faults.
- **Memory BIST:** Dedicated test for embedded SRAM arrays (march algorithms).

---

### Q4. Describe the floorplanning step in physical design. What decisions are made?

**Answer:**

**Floorplanning** is the first step of physical design. It defines the overall geometry
and topology of the chip before detailed placement. Decisions made during floorplanning
have a large impact on timing, routability, and area of the final chip.

**Key decisions:**

1. **Die size and aspect ratio:** Determined by cell count, expected utilization (typically
   60-80% to leave routing room), and package constraints. Rectangular die preferred
   (reduces edge effects and simplifies routing).

2. **I/O ring planning:** Placement of all I/O pads around the die perimeter. Must meet
   I/O protocol requirements (e.g., DDR4 interface requires specific pad groupings for
   signal integrity). I/O placement affects top-level routing congestion.

3. **Block placement (macro placement):** Hard macros (SRAMs, analog blocks, I/O cells,
   PLLs) must be placed before standard cells. SRAMs should be:
   - Close to the logic that accesses them (reduces wire length and routing delay).
   - Oriented with port access on one side (not blocked by other macros).
   - Kept away from edges (for routing channels and ESD).

4. **Power plan (power grid):** Design the VDD/VSS grid:
   - Determine metal layers for power straps (wider metals = lower resistance = less IR drop).
   - Calculate strap width based on expected current demand.
   - Add power rings around each block and the die perimeter.
   - Connect to I/O power pads.

5. **Partition assignment:** Assign sub-modules to specific regions (Pblocks). Keeps
   module signal routing local, reducing global routing congestion.

**Floor plan quality metrics:**
- **Utilization:** % of die area used by cells. Too high = routing congestion; too low = wasted area.
- **Timing budget:** Each block is given a timing budget based on expected wire lengths.
- **Congestion estimate:** Predicted routing congestion map — identifies areas that need to be spread out.

---

### Q5. What is the clock tree synthesis (CTS) step? What metrics does it optimize?

**Answer:**

**CTS** builds a hierarchical network of buffers (or inverter pairs) to distribute the
clock from its source (PLL output or I/O pad) to all flip-flop clock pins with minimum
skew and controlled insertion delay.

**Why CTS is needed:**
Without CTS, one clock driver would need to drive millions of FF clock pins. The wire
capacitance alone would be enormous (40 fF per FF × 1M FFs = 40 nF), requiring massive
current and causing slow clock edges. Different FFs would see different clock arrival
times (skew) ranging up to nanoseconds due to wire length differences.

**CTS optimization targets:**

| Metric | Typical Target | Description |
|--------|---------------|-------------|
| Skew | < 50-100 ps | Clock arrival time difference between any two FFs |
| Insertion delay | Minimized | Time from clock source to FF clock pin |
| Transition time | 40-200 ps | Slew rate of clock edge at FF input |
| Power | Minimized | Clock tree is typically 20-40% of total chip power |

**CTS algorithm:**
1. **Sink grouping:** Cluster FF clock pins by proximity.
2. **Tree construction:** Build a tree of buffers from the root (clock source) to leaves (FFs).
   Common algorithms: H-tree (for uniform layouts), clock mesh (for very large designs),
   binary tree with equalized wire lengths.
3. **Skew optimization:** Insert or resize buffers to equalize clock arrival time.
4. **Hold fix:** After CTS, some paths have hold violations (because the new clock tree
   changes the effective skew). The CTS tool adds delay cells on fast paths.

**Useful skew:** Sometimes the CTS tool intentionally adds positive skew (destination
clock arrives later) on timing-critical register-to-register paths, borrowing clock period
to help setup timing. This is called "useful skew" or "clock skew scheduling."

---

## Tier 2 — Intermediate

### Q6. What happens during sign-off? What are the key sign-off checks?

**Answer:**

Sign-off is the final verification step confirming the design meets all constraints before
GDSII is sent to the foundry. Failure to catch a sign-off violation before tape-out results
in a non-functional chip — a multi-million dollar mistake.

**Key sign-off checks:**

1. **STA (Static Timing Analysis) — PrimeTime (Synopsys) / Tempus (Cadence):**
   - Full-chip timing analysis at multiple PVT corners.
   - Setup check: all paths have positive setup slack at the slow corner.
   - Hold check: all paths have positive hold slack at the fast corner.
   - CPPR (Clock Path Pessimism Removal): removes over-pessimism from common clock path uncertainty.
   - OCV (On-Chip Variation): applies derating factors to account for process/voltage/temperature
     variation across the die.

2. **LVS (Layout vs Schematic) — Calibre LVS / Pegasus:**
   Verifies that the physical layout (GDSII) matches the gate-level netlist.
   Checks: all cells placed and connected correctly; no short circuits; no opens.

3. **DRC (Design Rule Check) — Calibre DRC / Pegasus:**
   Verifies that every polygon in the layout meets the foundry's manufacturing rules:
   minimum width, minimum spacing, enclosure rules, via density, antenna rules.
   A DRC violation means the foundry cannot fabricate the chip correctly.

4. **IR Drop Analysis — Redhawk / Voltus:**
   Simulates the resistive voltage drop across the power grid under worst-case switching conditions.
   If VDD drops too much at a cell's power pin, the cell's drive strength and timing degrade.
   Target: < 5-10% of VDD for standard logic (< 5-10 mV for 1V supply).

5. **Electromigration (EM) Analysis:**
   Checks that current density in every metal wire is below the foundry's EM limit.
   Exceeding the EM limit causes the wire to physically migrate over time, eventually failing.
   Fix: widen wires or add parallel routing.

6. **Antenna Check:**
   Large metal wires charge up during etching and can destroy the thin gate oxide of
   transistors connected to them. Fix: antenna diodes (bleed off charge), metal jumpers
   (break the antenna by connecting to a higher metal layer).

7. **ERC (Electrical Rule Check):**
   Checks for floating inputs, multiple drivers, incorrect power connections, ESD violations.

---

### Q7. What is multi-corner multi-mode (MCMM) analysis? Why is it necessary?

**Answer:**

A single timing analysis at one corner (one set of process, voltage, temperature conditions)
is insufficient because:

1. **Process variation:** Transistors on the same die can be "fast" in one corner and
   "slow" in another due to process fluctuations.
2. **Voltage variation:** Supply voltage changes with load current and power grid resistance.
   Lower voltage → slower gates (setup critical). Higher voltage → faster gates (hold critical).
3. **Temperature variation:** Higher temperature → slower PMOS, faster NMOS (complex).
   In older nodes (>28nm): hot = slow. In advanced nodes (7nm): temperature inversion.
4. **Mode variation:** The design may have multiple functional modes (active, low-power,
   scan test) with different path activation and different timing constraints.

**MCMM analysis applies STA at all combinations:**

| Corner | Process | Voltage | Temperature | Used for |
|--------|---------|---------|-------------|---------|
| SS (setup) | Slow | Low (0.9V nom → 0.81V) | Hot (125°C) | Worst-case setup |
| FF (hold)  | Fast | High (0.9V nom → 0.99V) | Cold (-40°C) | Worst-case hold |
| TT (power) | Typical | Nominal | 25°C | Power estimation |
| SSGNP (leakage) | Slow | Nominal | Hot | Leakage power |

**Why both setup AND hold must pass at their respective worst cases:**
- A path can have positive setup slack at SS but negative hold slack at FF.
- You cannot fix both by tuning a single corner.
- The MCMM sign-off ensures the design is correct across the full operating envelope.

**OCV (On-Chip Variation) derating:**
Within a single chip, different cells experience slightly different effective PVT due to
spatial variation across the die. OCV applies a derating factor:
- For setup: slow down the data path, speed up the clock path (pessimistic).
- For hold: speed up the data path, slow down the clock path (pessimistic for hold).
Advanced OCV (AOCV) and parametric OCV (POCV) use statistical models for more accurate
(less pessimistic) analysis.

---

### Q8. Describe the tape-out process. What does a design team deliver to the foundry?

**Answer:**

**Tape-out** historically referred to writing the design onto magnetic tape for delivery
to the mask shop. Today it means submitting the final design data to the foundry for
mask fabrication.

**Deliverables to the foundry:**

1. **GDSII (or OASIS) file:** The complete hierarchical layout database in the industry-
   standard format. Contains all polygon geometries on every metal/poly/diffusion layer.

2. **Netlist (for reference):** The gate-level netlist from which the layout was derived.
   Used for LVS verification (the foundry sometimes re-runs LVS).

3. **DRC/LVS sign-off reports:** Showing zero violations. The foundry requires clean
   DRC/LVS before accepting the tape-out.

4. **Process Design Kit (PDK) version:** Must match the PDK version the foundry has.
   Using an old PDK version voids the design rule check against current manufacturing.

5. **Technology file / Layer map:** Specifies how GDSII layer numbers map to physical
   process layers (poly, n-well, metal1-metaN, via1-viaN, etc.).

6. **Design specifications:** Timing, power, functional description — used to set up ATE
   testing programs after manufacture.

**Pre-tape-out checklist:**
- All sign-off checks pass (STA, LVS, DRC, EM, IR, antenna).
- Waiver list reviewed and approved (any DRC waivers must be documented and justified).
- Seal ring and filler cells added.
- ESD protection on all I/O pads.
- IP licensing confirmed.
- Foundry-provided foundry-qualification structures included (process control monitors).

**Lead time:** Mask fabrication takes 8-12 weeks. Then wafer processing takes 8-12 weeks
more. Total time from tape-out to first silicon: approximately 16-24 weeks for advanced nodes.

---

## Tier 3 — Advanced

### Q9. What is the difference between front-end and back-end design? How do they interact?

**Answer:**

**Front-end design (RTL and verification):**
- RTL coding (Verilog/SystemVerilog).
- Functional verification (UVM testbenches, coverage-driven verification, formal property checking).
- Synthesis and gate-level netlist generation.
- DFT insertion.
- Pre-layout timing estimation (using wireload models).

The front-end team's deliverable to the back-end team: a functionally verified, synthesized,
DFT-inserted gate-level netlist with timing constraints (SDC file).

**Back-end design (physical design):**
- Floorplanning, power plan, I/O pad placement.
- Placement and routing (P&R).
- Clock tree synthesis.
- Post-layout STA with actual extracted parasitics.
- Sign-off (DRC, LVS, EM, IR drop, timing).
- GDSII generation for tape-out.

**How they interact:**

1. **Timing constraints (SDC):** Front-end creates the SDC. Back-end uses it throughout
   P&R. If back-end cannot close timing, they feed back which paths are failing, and
   front-end modifies the RTL (pipeline, simplify logic) or synthesis constraints.

2. **Area budget:** Front-end estimates area from synthesis. If the area exceeds the
   floor-planned die size, front-end must reduce the design (share resources, simplify).

3. **I/O constraints:** Back-end feeds back I/O buffer placement to front-end, which
   must ensure no I/O signal changes conflict with the physical I/O constraints.

4. **ECO (Engineering Change Orders):** After P&R begins (or even after tape-out
   of a first silicon), a bug is found. A metal-fix ECO changes only a few metal wires
   to fix the bug without redoing the full P&R. Front-end provides the ECO netlist; back-end
   implements it with minimal disruption.

5. **Signoff closure loop:** The back-end STA team runs the final timing. If a path
   fails, they try P&R fixes (buffer insertion, cell resizing, rerouting). If they cannot
   close, the path goes back to front-end for architectural changes.

---

### Q10. What is formal verification and where does it fit in the ASIC flow?

**Answer:**

**Formal verification** uses mathematical proof techniques to verify properties of a
design without simulation. Unlike simulation (which checks specific input sequences),
formal verification checks ALL possible inputs and states exhaustively.

**Types used in ASIC design:**

1. **Formal equivalence checking (FEC):**
   Proves that two representations of a design are functionally equivalent.
   Used to verify:
   - Post-synthesis netlist ≡ RTL.
   - Post-ECO netlist ≡ pre-ECO netlist (for the unchanged portion).
   - Post-scan insertion netlist ≡ pre-scan netlist (in functional mode).

   Tool: Synopsys Formality, Cadence Conformal.

2. **Property checking / model checking:**
   Verifies that specific assertions (SVA properties) hold for all reachable states.
   ```systemverilog
   // Example: DMA never asserts DONE without having completed LEN transfers
   property dma_done_valid;
       @(posedge clk) done |-> (transfer_count == dma_len);
   endproperty
   assert property (dma_done_valid);
   ```
   Tool: Synopsys JasperGold, Cadence Jasper, Mentor Questa Formal.

3. **CDC formal verification:**
   Proves that all clock domain crossings are correctly synchronized and that
   multi-bit CDC signals cannot produce illegal combinations.

**Where formal fits in the flow:**
- Pre-synthesis: verify RTL properties (protocol compliance, absence of deadlock).
- Post-synthesis: equivalence check RTL vs netlist.
- Post-DFT: equivalence check functional mode of DFT netlist vs pre-DFT netlist.
- Post-ECO: equivalence check changed netlist vs original.
- Post-P&R: equivalence check extracted netlist vs gate-level netlist (optional, heavy).

**Advantage over simulation:** Formal verification provides **complete coverage** of the
state space for bounded-depth properties (up to the tool's depth limit). Simulation can
only sample; formal proves.

**Limitation:** Formal tools are computationally expensive and face state space explosion
for large designs. Practical use: verify individual blocks or protocols rather than full
chip. Abstraction (assume/guarantee contracts at block interfaces) extends the practical scope.
