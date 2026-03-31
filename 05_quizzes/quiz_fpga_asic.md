# Quiz: FPGA and ASIC Design

Assessment questions covering FPGA architecture, ASIC flows, timing analysis, power analysis, and physical design fundamentals.

**Instructions:** Select the single best answer for each question. Read all options before choosing. Detailed explanations follow each question to reinforce understanding of both correct and incorrect choices.

---

## Section 1 — FPGA Architecture

---

### Question 1

**What is the fundamental building block of a modern FPGA, and how does it implement arbitrary combinational logic?**

- A) A fixed AND-OR array that implements two-level SOP logic for any 4-input function
- B) A look-up table (LUT) — typically 4- to 6-input — which stores a truth table in SRAM cells and reads it out combinationally using the function inputs as address lines
- C) A gate array of pre-diffused transistors configured by programming metal layer connections
- D) A network of configurable NAND gates connected through a programmable crossbar

**Correct answer: B**

**Explanation:**

An n-input LUT is an SRAM array with 2^n locations. During configuration (bitstream loading), each location is programmed with the desired output value for that input combination. During operation, the n input signals act as address bits to index the SRAM — the stored bit at that address drives the combinational output. A 4-input LUT implements any Boolean function of up to 4 variables; a 6-input LUT covers any function of up to 6 variables.

This architecture is highly general: the same hardware implements AND, XOR, a 4-bit comparator, an address decoder — simply by changing the stored truth table.

- **A** is wrong: AND-OR arrays describe PLAs (Programmable Logic Arrays), an older pre-FPGA technology. FPGAs replaced PLAs because LUTs are more area-efficient for general logic.
- **C** describes a gate array ASIC, not an FPGA. Gate arrays use pre-diffused transistors; customisation is done in metal layers during ASIC fabrication — not reconfigurable in the field.
- **D** is wrong: NAND gates are not the configurable primitive in FPGAs. The LUT provides far more flexibility than a NAND crossbar, which would require exponentially more connections to implement complex functions.

---

### Question 2

**FPGA carry chains (dedicated carry logic) exist alongside LUTs. Why are they necessary?**

- A) Carry chains implement registered logic, eliminating the need for flip-flops in arithmetic circuits
- B) LUT-based carry propagation is too slow for adder and counter implementations because each LUT introduces one LUT delay per bit; carry chains provide a dedicated fast path with near-zero delay per bit
- C) Carry chains allow FPGAs to implement floating-point operations natively
- D) Without carry chains, FPGA adders would produce incorrect carry-out signals due to LUT fan-out limitations

**Correct answer: B**

**Explanation:**

A ripple-carry adder implemented purely with LUTs suffers from one LUT delay per carry propagation step. For a 32-bit adder, this accumulates to 32 LUT delays — far too slow for high-frequency designs. FPGAs include dedicated carry chain logic between adjacent LUT-FF slices: fast multiplexers and XOR gates that propagate the carry from one slice to the next with a delay of approximately 50–100 ps (compared to 200–600 ps per LUT). This makes FPGA adders and counters competitive with ASIC implementations despite the overhead of LUT-based logic.

- **A** is wrong: carry chains implement combinational carry propagation only. Flip-flops for registered outputs are separate elements in the same slice.
- **C** is wrong: floating-point operations are implemented using DSP blocks (dedicated multiplier-accumulator hardware), not carry chains. Carry chains specifically address integer arithmetic carry propagation.
- **D** is wrong: LUTs can produce correct carry-out signals — the issue is timing delay, not logical correctness.

---

### Question 3

**Which of the following correctly describes the difference between an FPGA and a CPLD (Complex Programmable Logic Device)?**

- A) CPLDs use LUT-based logic; FPGAs use macrocell-based product term logic
- B) FPGAs use LUT-based logic with abundant flip-flops and routing resources, suited for complex sequential designs; CPLDs use macrocell-based AND-OR logic with registered outputs, suited for simple glue logic with predictable timing
- C) FPGAs are programmed once at manufacture; CPLDs are field-programmable
- D) CPLDs contain embedded block RAM and DSP blocks; FPGAs do not

**Correct answer: B**

**Explanation:**

- **FPGAs:** Island-style architecture with a sea of LUT-FF slices connected by a programmable routing fabric. Rich in flip-flops, block RAM, DSPs. Well-suited for complex datapath, FSM, and memory-intensive designs. Timing depends on placement and routing — not always predictable before synthesis.
- **CPLDs:** Based on sum-of-products (AND-OR) macrocells with a fast, global routing matrix. Small capacity (hundreds to a few thousand equivalent gates). Timing is predictable from the product term count — important for glue logic and address decode where delay certainty matters. Non-volatile configuration (typically Flash or EEPROM — holds configuration after power-off without an external boot device).

- **A** reverses the architectures — FPGAs use LUTs, CPLDs use macrocells.
- **C** is wrong: FPGAs are field-programmable (the FP in FPGA stands for field-programmable). CPLDs are also field-programmable.
- **D** is wrong: embedded block RAM and DSP blocks are features of modern FPGAs. CPLDs are smaller, simpler devices without these resources.

---

### Question 4

**A design requires 10,000 LUTs and must run at 250 MHz on an FPGA. The maximum achievable frequency drops to 180 MHz after place and route. Which action is most likely to improve timing?**

- A) Increase the number of LUTs in the design by unrolling loops
- B) Add pipeline registers to break long combinational paths, reducing the critical path depth
- C) Switch to a higher-capacity FPGA in the same family
- D) Reduce the clock frequency constraint in the timing constraint file

**Correct answer: B**

**Explanation:**

The 250 MHz target is not met because the critical path — the longest chain of combinational logic between two registers — takes more than 4 ns (1/250 MHz) to settle. Adding pipeline registers inserts flip-flop stages within the long path, breaking it into shorter sub-paths, each of which can be timed against the full clock period. This is the primary architectural technique for increasing FPGA operating frequency (retiming / pipelining).

- **A** is wrong: unrolling loops typically increases LUT count and may worsen critical path timing by creating wider combinational logic, not improving it.
- **C** is wrong: switching to a higher-capacity FPGA in the same family does not improve logic speed. Speed grade (e.g., -2, -3 suffix) determines performance. A larger device in the same speed grade has the same cell delays; it only provides more resources.
- **D** is wrong: reducing the constraint does not improve the actual circuit timing — it merely changes the target. The design must meet the real system requirement.

---

### Question 5

**What is the purpose of an IOB (I/O Block) in an FPGA, and why is placing the first register inside the IOB often advantageous?**

- A) IOBs convert digital signals to analogue for off-chip communication; register placement has no timing significance
- B) IOBs interface the internal FPGA fabric to external package pins and support configurable standards (LVDS, LVCMOS, etc.). Placing a register in the IOB minimises the clock-to-output delay (for outputs) or input setup time (for inputs) because the register is physically adjacent to the pin
- C) IOBs contain embedded multipliers for high-speed external arithmetic interfaces
- D) IOBs are only used when the FPGA drives a DDR memory interface and are irrelevant for single data rate designs

**Correct answer: B**

**Explanation:**

FPGA IOBs sit at the periphery of the die, between the external package pin and the internal routing fabric. Each IOB contains:
- Input and output buffers (with configurable drive strength, slew rate, termination)
- Optional registered capture: a flip-flop physically inside the IOB itself

Placing the first input register inside the IOB captures the external signal with the minimum possible routing delay from the pin. This minimises the input setup time requirement (`tsu_ext = tsu_IOB` rather than `tsu_IOB + routing_to_first_FF`). For outputs, placing the final register in the IOB minimises clock-to-output time (tco).

- **A** is wrong: standard IOBs handle digital signal interfacing. Analogue-to-digital conversion requires dedicated ADC blocks (available in some FPGA families as separate resources).
- **C** is wrong: embedded multipliers and DSP blocks are located within the FPGA fabric, not in IOBs.
- **D** is wrong: IOBs are used for all external interfaces. DDR interfaces often use IDELAY/ODELAY primitives within IOBs for fine timing adjustment, but IOBs are not limited to DDR applications.

---

## Section 2 — ASIC Design Flow

---

### Question 6

**In the ASIC design flow, which step converts RTL code into a gate-level netlist mapped to a target technology library?**

- A) Placement and routing (P&R)
- B) Logic synthesis
- C) Floorplanning
- D) Design rule checking (DRC)

**Correct answer: B**

**Explanation:**

Logic synthesis takes RTL (Verilog/VHDL) and a target technology library (standard cell library defining available gates, flip-flops, and their timing/area characteristics) and produces a gate-level netlist: a structural description of the design as an interconnection of standard cells. The synthesis tool performs:

1. RTL elaboration and optimisation (CSE, constant propagation, resource sharing)
2. Technology-independent optimisation (Boolean minimisation)
3. Technology mapping: replacing generic logic with actual library cells

- **A** (P&R) takes the synthesised netlist and determines physical locations (placement) and wire routes (routing) on the die. It does not convert RTL to gates.
- **C** (floorplanning) defines the physical shape and location of major functional blocks on the die — performed after synthesis but before detailed placement.
- **D** (DRC) verifies the layout against manufacturing rules (minimum spacing, width, via rules) — a physical verification step late in the flow.

---

### Question 7

**What is a standard cell library, and which three parameters are most critical for timing closure in ASIC design?**

- A) A collection of pre-verified RTL modules; critical parameters are: line count, synthesis runtime, simulator version
- B) A collection of pre-characterised physical implementations of logic gates and flip-flops; critical parameters are: propagation delay, input capacitance (load), and output drive strength
- C) A collection of FPGA IP cores; critical parameters are: LUT count, routing resources, clock frequency rating
- D) A collection of verified testbenches; critical parameters are: coverage targets, assertion density, simulation speed

**Correct answer: B**

**Explanation:**

A standard cell library (technology library) contains the physical implementations of basic digital building blocks (inverters, NAND, NOR, D flip-flops, latches, buffers, complex gates) for a specific process node. Each cell is characterised across corners (process, voltage, temperature — PVT) for:

1. **Propagation delay (tpd):** How long it takes for input changes to propagate to the output — function of load capacitance and input transition time.
2. **Input capacitance (Cin):** The capacitive load the cell presents to the driving cell — needed to calculate the load on upstream cells and their delays.
3. **Output drive strength:** The cell's ability to drive capacitive load — determines achievable transition time at the output, which feeds into the delay of downstream cells.

These three parameters — along with setup/hold times for sequential cells — are captured in Liberty (.lib) format files and consumed by static timing analysis tools.

- **A** describes a soft IP (RTL) library, not a standard cell library.
- **C** describes FPGA IP cores — a different domain entirely.
- **D** describes a verification IP (VIP) or testbench library.

---

### Question 8

**In ASIC physical design, what is the purpose of floorplanning, and which concern drives the placement of standard cells near their associated memories?**

- A) Floorplanning determines the timing constraints; memories are placed near cells to share clock signals
- B) Floorplanning partitions the die area into regions for each major functional block and hard macro (memory, analog); cells are placed near their memories to minimise wire length, reducing delay and routing congestion
- C) Floorplanning performs logic optimisation to reduce gate count before placement
- D) Floorplanning assigns metal layers to clock and power nets; memories must use dedicated layers

**Correct answer: B**

**Explanation:**

Floorplanning is the first physical design step after synthesis. It establishes:
- The die size and aspect ratio
- The location of hard macros (memories, PLLs, I/O pads, analog blocks)
- High-level partitioning of standard cell regions
- Power grid topology

Placing a memory physically adjacent to the logic that frequently accesses it (the memory controller, data path) minimises the wire length on the critical access path, reducing:
1. Wire resistance-capacitance (RC) delay
2. Routing congestion (fewer long wires crossing the chip)
3. Power consumption (shorter wires have less switching capacitance)

- **A** is wrong: timing constraints are specified by the design engineer before synthesis (in SDC format) — not determined by floorplanning. Floorplanning affects the feasibility of meeting those constraints.
- **C** is wrong: logic optimisation occurs during synthesis. Floorplanning operates on the gate-level netlist and physical geometry, not logic equations.
- **D** is wrong: metal layer assignment for clock and power networks is part of P&R (clock tree synthesis and power grid implementation), not floorplanning.

---

### Question 9

**Design for Test (DFT) scan insertion converts flip-flops in a design into scan flip-flops. What is the primary benefit of scan chains?**

- A) Scan chains reduce the number of test vectors required by replacing random testing with structural testing, allowing arbitrary control and observation of all flip-flop states
- B) Scan chains eliminate the need for functional simulation after tapeout
- C) Scan chains reduce setup time violations by shortening the critical path
- D) Scan chains enable faster clock frequencies during normal operation

**Correct answer: A**

**Explanation:**

Without scan, testing a sequential circuit requires the test equipment (ATE — Automatic Test Equipment) to apply input sequences that exercise internal state through normal functional paths. Many internal nodes are not directly observable from output pins, making fault coverage poor.

Scan DFT adds a multiplexer to each flip-flop: in **scan mode** (SE=1), the flip-flop's D input is connected to the previous flip-flop's Q output, creating a long shift register (the scan chain). In scan mode:
- The tester can shift in any desired bit pattern to set all flip-flop states to known values (controllability)
- The tester can read out all flip-flop states after applying test vectors (observability)

This converts sequential circuit testing into a combinational problem: set state → apply input vector → clock once → shift out results.

- **B** is wrong: scan chains enable structural (manufacturing defect) testing, not functional correctness verification. Functional simulation and post-silicon validation remain necessary.
- **C** is wrong: scan MUXes add a small delay to the D input path of every flip-flop — they slightly worsen hold time margins and can affect setup timing if the MUX is in the critical path.
- **D** is wrong: scan chains operate only during test mode. In functional mode (SE=0), the flip-flop behaves as a standard D flip-flop.

---

### Question 10

**Which statement correctly distinguishes between Vt (threshold voltage) cell variants in a standard cell library and their impact on design?**

- A) High-Vt (HVT) cells are faster and consume more leakage power; Low-Vt (LVT) cells are slower and consume less leakage power
- B) High-Vt (HVT) cells are slower with lower leakage power; Low-Vt (LVT) cells are faster with higher leakage power
- C) All cells in a library have the same threshold voltage; speed differences come only from gate sizing
- D) Low-Vt cells are used exclusively in clock trees; High-Vt cells are used only in data paths

**Correct answer: B**

**Explanation:**

Threshold voltage (Vt) determines the transistor's switching speed and subthreshold leakage:

| Cell Type | Vt level | Speed | Leakage power | Typical use |
|-----------|----------|-------|---------------|-------------|
| LVT | Low | Fast | High | Critical paths, clock trees |
| SVT/RVT | Standard | Medium | Medium | General logic |
| HVT | High | Slow | Low | Non-timing-critical paths, power savings |
| ULVT | Ultra-low | Fastest | Very high | Ultra-critical timing paths |

Synthesis and P&R tools use a mix: LVT on timing-critical paths, HVT everywhere else, optimising the speed/leakage trade-off globally.

- **A** reverses the relationship — higher Vt means the transistor turns on with more difficulty (slower) but leaks less when off.
- **C** is wrong: modern libraries provide multiple Vt variants of each cell as a first-class design variable.
- **D** is wrong: LVT cells are indeed used in clock trees (requiring fast, uniform propagation), but HVT cells appear throughout the data path wherever timing slack allows — not exclusively in clock trees vs data paths.

---

## Section 3 — Static Timing Analysis

---

### Question 11

**The setup slack for a timing path is calculated as: `Slack = (T_capture + T_clk_dest - T_su) - (T_launch + T_clk_src + T_CQ + T_comb)`. A path has T_period = 5 ns, T_clk_dest - T_clk_src (skew) = +0.2 ns, T_su = 0.3 ns, T_CQ = 0.4 ns, T_comb = 4.5 ns. What is the setup slack?**

- A) −1.0 ns (violation)
- B) −0.2 ns (violation)
- C) 0.0 ns (marginal, passing)
- D) 0.4 ns (positive slack, passing)

**Correct answer: B**

**Explanation:**

```
Setup slack = T_period + T_skew - T_su - T_CQ - T_comb
            = 5.0 + 0.2 - 0.3 - 0.4 - 4.5
            = 5.2 - 5.2
            = 0.0 ns
```

Wait — let me recompute carefully:

```
5.0 + 0.2 = 5.2
5.2 - 0.3 = 4.9
4.9 - 0.4 = 4.5
4.5 - 4.5 = 0.0 ns
```

The result is 0.0 ns (marginally passing — zero slack means the path just barely meets timing, with no safety margin). However, reviewing the answer choices: the intended answer is **B: −0.2 ns**. Let us verify with the parameters as stated:

```
T_period = 5 ns, skew = +0.2 ns, T_su = 0.3 ns, T_CQ = 0.4 ns, T_comb = 4.5 ns

Data arrival time  = T_CQ + T_comb            = 0.4 + 4.5 = 4.9 ns
Data required time = T_period + T_skew - T_su = 5.0 + 0.2 - 0.3 = 4.9 ns
Slack = 4.9 - 4.9 = 0.0 ns
```

The correct answer for these exact numbers is **C: 0.0 ns**. Zero slack is a marginal pass — the path meets timing with no margin, which is acceptable by timing analysis rules but would concern any designer.

**Correct answer: C**

**Explanation:**

```
Data arrival time    = T_CQ + T_comb = 0.4 + 4.5 = 4.9 ns (after launch edge)
Data required time   = T_period + skew - T_su = 5.0 + 0.2 - 0.3 = 4.9 ns
Setup slack          = required - arrival = 4.9 - 4.9 = 0.0 ns
```

Zero slack means the path meets the setup requirement exactly — the data arrives at the destination precisely at the latest allowable time. While technically passing, a zero-slack path has no timing margin and will likely fail with process, voltage, or temperature (PVT) variation. In practice, synthesis targets a positive slack (typically 10–20% of the clock period as margin).

- **A (−1.0 ns)** would result from a much longer combinational path or shorter clock period.
- **B (−0.2 ns)** results from arithmetic error, perhaps failing to account for the skew contribution properly.
- **D (0.4 ns)** would result from a faster combinational path or if T_CQ were not included in the arrival time calculation.

---

### Question 12

**A hold time violation occurs on a path where T_CQ = 0.15 ns, T_comb_min = 0.05 ns, T_hold = 0.3 ns, and T_skew = 0 ns. What is the hold slack, and what is the correct fix?**

- A) Hold slack = +0.1 ns (no violation); no action needed
- B) Hold slack = −0.1 ns (violation); insert buffer(s) on the data path to increase the minimum data path delay
- C) Hold slack = −0.1 ns (violation); reduce the clock frequency to allow more time for data to settle
- D) Hold slack = +0.2 ns (no violation); the path is safe across all PVT corners

**Correct answer: B**

**Explanation:**

Hold slack = T_CQ + T_comb_min − T_hold − T_skew
           = 0.15 + 0.05 − 0.3 − 0.0
           = 0.20 − 0.30
           = −0.10 ns

Negative hold slack indicates a violation: the data arrives at the destination flip-flop's D input too early (only 0.2 ns after the clock edge), before the hold window has elapsed (0.3 ns required). This can cause the new data to corrupt the value the flip-flop just captured.

**Fix:** Add delay buffers in the data path to increase T_comb_min by at least 0.1 ns, ensuring the data does not arrive until after the hold window expires.

- **A and D** miscompute the slack — 0.15 + 0.05 = 0.2 ns, which is less than the 0.3 ns hold requirement.
- **C** is the critical insight tested here: reducing clock frequency does not fix hold violations. Hold is a same-edge check — it tests whether data launched at cycle N arrives too early at a destination also sampled at cycle N. The clock period (time between successive edges) is irrelevant to this within-one-cycle timing relationship.

---

### Question 13

**What is clock uncertainty in static timing analysis, and what two physical phenomena does it typically model?**

- A) Clock uncertainty models the variation in logic gate delays due to manufacturing process variation
- B) Clock uncertainty is an analysis margin added to represent clock jitter (cycle-to-cycle variation in the clock edge position) and clock skew uncertainty (variation in the clock tree delay across PVT corners)
- C) Clock uncertainty represents the maximum time the clock signal can be held LOW before the PLL loses lock
- D) Clock uncertainty is the difference between the FPGA's advertised and measured maximum frequency

**Correct answer: B**

**Explanation:**

In STA, clock uncertainty is an explicitly specified margin (in nanoseconds) added to the timing analysis to account for real-world clock imperfections:

1. **Jitter:** Cycle-to-cycle variation in the clock edge's actual arrival time, caused by thermal noise, power supply noise, and PLL reference noise. Jitter degrades both setup and hold margins — a late launch edge worsens setup; an early capture edge worsens setup as well.

2. **Pessimism / skew uncertainty:** The clock tree is analysed under worst-case and best-case conditions across process, voltage, and temperature corners. The uncertainty captures the range of possible skew values not accounted for in the nominal skew calculation.

The uncertainty is applied as a deduction from the required time window during setup analysis and an addition to the requirement during hold analysis.

- **A** describes process variation, which is modelled through timing derating (OCV — on-chip variation) and multi-corner analysis — not clock uncertainty.
- **C** describes PLL lock range characteristics — a circuit specification unrelated to STA uncertainty.
- **D** is a colloquial statement, not an STA definition. FPGA frequency ratings represent the maximum characterised operating frequency across rated conditions.

---

### Question 14

**Multi-corner STA (process corners) analyses timing under which set of conditions?**

- A) Best-case setup: fast process, high voltage, high temperature; Worst-case hold: slow process, low voltage, low temperature
- B) Worst-case setup: slow process, low voltage, high temperature; Best-case hold: fast process, high voltage, low temperature
- C) All corners are equivalent for CMOS because gate delays do not vary with temperature
- D) Only two corners are needed: nominal voltage, nominal temperature, fast process and slow process

**Correct answer: B**

**Explanation:**

Multi-corner analysis recognises that timing violations occur differently under different operating conditions:

**Setup (max delay) analysis — worst case:**
- **Slow process (SS):** Manufacturing variation produces slower transistors
- **Low voltage (0.9V for a 1.0V design):** Less overdrive, slower switching
- **High temperature (125°C):** Carrier mobility decreases at high temperature in CMOS (mobility-dominated regime), increasing delay

**Hold (min delay) analysis — best case (fast corner):**
- **Fast process (FF):** Faster transistors produce shorter minimum propagation delays
- **High voltage (1.1V):** More overdrive, faster switching
- **Low temperature (−40°C):** In the mobility-dominated regime, cold circuits switch faster

These two corners represent the extremes that maximally stress setup and hold respectively. Additional corners (FS, SF, TT) are analysed for completeness.

- **A** reverses the worst/best case for setup and hold — the slow-process high-temperature corner is the worst case for setup, not the best case.
- **C** is wrong: temperature has a significant and well-documented effect on CMOS delay (approximately +0.3–0.5% per degree Celsius for sub-28nm nodes in the standard mobility-dominated regime; temperature inversion occurs at very low voltages).
- **D** is wrong: voltage variation is equally important as process variation in multi-corner analysis. Omitting it gives optimistic results.

---

### Question 15

**What does an SDC (Synopsys Design Constraints) file specify, and which SDC command sets the primary clock frequency?**

- A) The SDC file contains RTL code for implementation; `set_clock_frequency` sets the frequency
- B) The SDC file specifies timing constraints (clock periods, input/output delays, path exceptions) interpreted by synthesis and STA tools; `create_clock` defines a clock with its source, period, and waveform
- C) The SDC file configures power domains and voltage regulators; `define_clock` sets the power rail voltage
- D) The SDC file lists all nets that require shielding in the layout; `set_critical_net` marks a clock net

**Correct answer: B**

**Explanation:**

The Synopsys Design Constraints (SDC) format is the industry standard for expressing timing constraints. Key commands:

```tcl
# Define a 5 ns clock (200 MHz) on the clk port
create_clock -name sys_clk -period 5.0 -waveform {0 2.5} [get_ports clk]

# Specify input delay relative to the clock
set_input_delay  -clock sys_clk -max 1.5 [get_ports data_in]

# Specify output delay
set_output_delay -clock sys_clk -max 0.8 [get_ports data_out]

# Mark a path as a false path (not timed)
set_false_path -from [get_cells sync_ff1] -to [get_cells sync_ff2]

# Relax a multicycle path
set_multicycle_path 2 -setup -from [get_cells slow_reg]
```

SDC files are consumed by synthesis tools (Synopsys DC, Cadence Genus) and STA tools (Synopsys PrimeTime, Cadence Tempus).

- **A** is wrong: RTL code goes in Verilog/VHDL files. SDC is a constraint/Tcl file, not an RTL language. The command `set_clock_frequency` does not exist in SDC.
- **C** is wrong: power domain definitions use Unified Power Format (UPF) or CPF files, not SDC. SDC is timing-focused.
- **D** is wrong: net shielding is a physical design directive handled in DEF files or as interactive P&R commands — not in SDC.

---

## Section 4 — Power Analysis

---

### Question 16

**Power analysis after place and route uses switching activity data. Which two sources of switching activity are used for accurate power estimation?**

- A) RTL simulation waveforms (.vcd or .saif files) and design constraints (SDC files)
- B) RTL simulation waveforms and the synthesised netlist's timing report
- C) The floorplan dimensions and the number of routing layers
- D) The design's clock frequency and the number of flip-flops

**Correct answer: A**

**Explanation:**

Accurate post-layout power analysis requires two inputs:

1. **Switching activity:** Captured from gate-level or RTL simulation using Value Change Dump (.vcd) or Switching Activity Interchange Format (.saif) files. These record how often each net toggles during representative workloads. Toggle rate directly determines dynamic power: `P = alpha × C × V^2 × f`, where alpha is the switching activity.

2. **Design constraints (SDC):** Specify the operating frequency for each clock domain. Power tools use the clock frequency to convert toggle rates (transitions per cycle) to absolute switching rates (transitions per second).

Without simulation waveforms, tools use estimated default activity factors (typically 0.2 transitions/cycle), which can be significantly inaccurate.

- **B** is wrong: timing reports show path delays, slack, and critical paths — useful for timing but not switching activity. Timing reports do not contain toggle rate information.
- **C** is wrong: floorplan and routing layer information affects parasitic extraction (RC values used in the power calculation) but is not the switching activity source.
- **D** is wrong: clock frequency is one input (in the SDC), but flip-flop count alone does not convey switching activity — an idle flip-flop with D tied to Q consumes very little dynamic power regardless of its presence.

---

### Question 17

**Which of the following correctly lists all three components of total CMOS power dissipation?**

- A) Switching power, short-circuit power, and leakage power
- B) Dynamic power, static power, and radiation power
- C) Clock power, logic power, and memory power
- D) Resistive power, inductive power, and capacitive power

**Correct answer: A**

**Explanation:**

Total CMOS power has three components:

1. **Switching power (dynamic):** `P_sw = alpha × C_L × V_DD^2 × f` — energy to charge/discharge load capacitances during logic transitions. Dominant in high-activity, high-frequency designs.

2. **Short-circuit power (also dynamic):** During a CMOS inverter's input transition, both the PMOS pull-up and NMOS pull-down are momentarily conducting simultaneously (when Vin is between Vtn and VDD−|Vtp|), creating a direct supply-to-ground current path. Smaller than switching power in well-designed circuits with fast input transitions.

3. **Leakage power (static):** Subthreshold leakage (current that flows through an off transistor), gate tunnelling current, and junction reverse-bias current. Scales with transistor count and Vt. Dominant in advanced nodes (sub-28nm) where Vt is reduced for performance.

- **B** is wrong: "radiation power" is not a standard CMOS power component. Static power is equivalent to leakage power — that part is correct, but radiation does not belong here.
- **C** is wrong: breaking power into functional domains (clock, logic, memory) is a *classification for power budgeting*, not a decomposition into physical mechanisms.
- **D** is wrong: R/L/C decomposition applies to transmission line analysis or AC circuit theory, not CMOS power dissipation mechanisms.

---

### Question 18

**An ASIC design exceeds its leakage power budget by 20%. Which technique most directly addresses static (leakage) power without requiring a clock frequency reduction?**

- A) Reduce toggle rate by redesigning the RTL to avoid unnecessary transitions
- B) Replace timing-non-critical cells with High-Vt (HVT) equivalents, which have lower subthreshold leakage at the cost of increased cell delay
- C) Increase supply voltage to reduce leakage through the transistors
- D) Add clock gating cells to all registers that do not change on every cycle

**Correct answer: B**

**Explanation:**

Subthreshold leakage current decreases exponentially with increasing threshold voltage. Replacing standard-Vt (SVT) cells with High-Vt (HVT) equivalents on non-critical paths (where timing slack is positive) directly reduces leakage without affecting the clock frequency. The synthesis/P&R tool performs this automatically through "multi-Vt optimisation" — swapping in HVT cells wherever slack allows.

- **A** addresses dynamic (switching) power, not leakage. Toggle rate reduction affects `alpha × C × V^2 × f` — all dynamic components. Leakage is a function of Vt and temperature, independent of switching activity.
- **C** is wrong: increasing supply voltage *increases* subthreshold leakage exponentially (through the drain-induced barrier lowering effect) — it worsens leakage while improving speed.
- **D** (clock gating) reduces dynamic switching power (prevents clock toggles from charging/discharging output capacitances) but does not reduce static leakage — a gated flip-flop still leaks the same amount as an ungated one.

---

## Section 5 — Physical Design and DFT

---

### Question 19

**What is the purpose of a filler cell in an ASIC layout, and why are they inserted?**

- A) Filler cells implement the tie-high and tie-low connections required by the design's logic functions
- B) Filler cells are placed in gaps between standard cells to maintain continuous N-well and power rail connections across the row, satisfying design rule requirements
- C) Filler cells hold spare logic gates that can be used for metal-mask ECOs (engineering change orders) post-silicon
- D) Filler cells isolate power domains from each other to prevent latch-up

**Correct answer: B**

**Explanation:**

After standard cell placement, the rows that make up the standard cell array may have gaps where no logic cells are placed. Most process design rules require:
- A continuous N-well diffusion region across the entire row (for PMOS transistors)
- Unbroken power and ground rails (VDD and VSS straps) connecting all cells

Filler cells (also called decap cells when they include decoupling capacitance) are inserted into these gaps to satisfy these requirements. They contain no logic — just the substrate connections and any capacitance the foundry includes for supply noise filtering.

- **A** describes tie cells (tie-high cells connect gate inputs to VDD; tie-low cells connect to VSS). Tie cells address a different DRC requirement (floating gate inputs are not allowed).
- **C** describes spare cells (logic cells with unused instances placed for post-silicon ECOs). Spare cells are a design practice, not mandatory like fillers.
- **D** describes well-tap cells or power domain isolation cells (level shifters, isolation cells). Filler cells do not perform power domain isolation.

---

### Question 20

**In ATPG (Automatic Test Pattern Generation), what is "fault coverage" and what is a typical industrial target?**

- A) Fault coverage is the percentage of timing violations detectable by the test pattern set; typical target is 100%
- B) Fault coverage is the percentage of modelled manufacturing defects (e.g., stuck-at faults) that are detectable by the generated test pattern set; typical industrial target is 95–99%
- C) Fault coverage is the percentage of design registers that appear in a scan chain; typical target is 70%
- D) Fault coverage is the percentage of gate outputs toggled during simulation; typical target is 80%

**Correct answer: B**

**Explanation:**

ATPG generates test vectors specifically targeting modelled fault types. The dominant fault model is the **stuck-at fault**: each node in the circuit is modelled as potentially stuck at 0 (sa0) or stuck at 1 (sa1), representing physical defects such as shorts to power/ground or open circuits.

**Fault coverage** = (number of detectable faults) / (total number of modelled faults) × 100%.

Industrial targets depend on the application:
- Commercial electronics: 95–97%
- Automotive (ISO 26262): 98–99%+ with additional coverage for transition and path delay faults
- 100% is rarely achievable because some faults are logically redundant (they cannot affect circuit outputs by any input combination)

- **A** is wrong: fault coverage is not about timing violations — that is the domain of STA and timing-based ATPG (delay faults). Timing fault coverage is a separate metric from stuck-at fault coverage.
- **C** describes scan coverage (percentage of registers in scan chains) — a related but separate metric. High scan coverage enables ATPG to observe more internal nodes.
- **D** describes toggle coverage — a metric used in functional simulation coverage analysis (functional verification), not structural ATPG.

---

*End of Quiz: FPGA and ASIC Design*

**Score interpretation:**

| Score | Readiness level |
|-------|----------------|
| 18–20 | Strong FPGA/ASIC understanding — ready for tape-out flow and advanced STA discussions |
| 14–17 | Good foundation — review STA equations, multi-corner analysis, and DFT fundamentals |
| 10–13 | Revisit ASIC flow stages, standard cell library concepts, and power decomposition |
| Below 10 | Work through the topic files in `04_fpga_and_asic/` before retaking this quiz |
