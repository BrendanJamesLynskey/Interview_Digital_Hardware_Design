# Power Management

## Overview

Power consumption is a first-class design constraint in modern SoCs. For mobile and IoT devices, battery life is a product differentiator. For data center chips, power determines cooling cost and total cost of ownership. Interviews at semiconductor companies routinely ask candidates to explain power trade-offs, calculate power from first principles, and describe the implementation of low-power design techniques.

---

## Fundamentals

### Q1. What are the components of CMOS power consumption? Write the formula and explain each term.

**Answer:**

CMOS power has three main components:

```
P_total = P_dynamic + P_short_circuit + P_static

P_dynamic     = alpha x C x V_DD^2 x f
P_short_circuit = I_sc x V_DD           (typically 5-15% of dynamic in well-designed cells)
P_static      = I_leakage x V_DD
```

**Dynamic power (P_dynamic = alpha x C x V_DD^2 x f):**

- **alpha**: Activity factor -- the average fraction of clock cycles in which a node transitions (0.0 to 1.0). A node that toggles every cycle has alpha=0.5 (one 0->1 and one 1->0 per cycle, but capacitor charges only on 0->1 transitions, so power is per rising transition). In practice, alpha is 0.05-0.2 for most digital logic.
- **C**: Load capacitance -- wire capacitance + gate input capacitance of driven cells. Dominant at 28nm and above; at 7nm and below, gate capacitance is comparable to wire capacitance.
- **V_DD^2**: Quadratic dependence on supply voltage. This is why voltage scaling (DVFS) is so powerful -- halving voltage reduces dynamic power by 4x.
- **f**: Clock frequency. Linear dependence.

**Short-circuit power:** Both PMOS and NMOS are momentarily on during a signal transition (when Vin is between V_tn and V_DD - |V_tp|). Well-designed cells minimize this by ensuring fast input transitions. Excessive short-circuit power indicates slow input slew rates.

**Static/leakage power (P_static = I_leakage x V_DD):**

- **Sub-threshold leakage:** Current flowing through OFF transistors because V_GS exceeds threshold voltage by finite kT/q. Scales exponentially with V_t: I_sub ∝ exp(-V_t / n x V_T) where V_T = kT/q ≈ 26 mV at room temperature. Doubles approximately every 10 mV decrease in V_t.
- **Gate leakage:** Tunneling current through the gate oxide. Dominant in older thin-oxide processes (90nm, 65nm). High-k metal gate (introduced at 45nm) greatly reduces gate leakage.
- **GIDL (Gate-Induced Drain Leakage):** At the gate-drain overlap region. Relevant at high V_DD and negative gate voltage (NMOS in cutoff with high V_D).

**Key insight for interviews:** At 7nm FinFET operating at 1 GHz with moderate activity, static and dynamic power are roughly comparable. At 28nm planar CMOS with low activity (IoT sensor), leakage often dominates. At 180nm or older, dynamic dominates.

---

### Q2. Explain clock gating as a power reduction technique. How much power can it save?

**Answer:**

**Clock gating** disables the clock to a register (or group of registers) when the register's value is not changing, preventing the dynamic power dissipation from clock edges toggling the flip-flop.

**Power saved by clock gating:**

```
P_saved = C_clock_network x V_DD^2 x f x alpha_reduced

Where alpha_reduced = fraction of cycles where clock was unnecessary
```

In a typical processor design:
- Clock distribution network represents 20-40% of total dynamic power.
- Many register files and data path elements are idle 50-80% of the time.
- Aggressive clock gating can reduce overall chip power by 15-30%.

**Implementation using ICG (Integrated Clock Gate) cell:**

```verilog
// Pipeline stage with clock gating
module pipe_stage (
    input  wire        clk,
    input  wire        rst_n,
    input  wire        data_valid,  // Enable: gate clock when no valid data
    input  wire [31:0] data_in,
    output reg  [31:0] data_out
);
    wire gated_clk;

    // ICG: enable latched on falling edge of clk
    icg u_icg (
        .clk        (clk),
        .enable     (data_valid),
        .test_enable(scan_en),
        .gated_clk  (gated_clk)
    );

    always @(posedge gated_clk or negedge rst_n) begin
        if (!rst_n)
            data_out <= '0;
        else
            data_out <= data_in;
    end
endmodule
```

**Synthesis tool clock gating:** Modern synthesis tools (Synopsys Design Compiler, Cadence Genus) can automatically infer clock gating from RTL patterns:

```verilog
// This pattern is recognized and converted to a clock-gated register
always @(posedge clk) begin
    if (enable)              // Enable condition -> ICG
        reg_out <= data_in;  // Register with conditional update
end
```

The tool replaces the conditional flip-flop with an ICG cell + unconditional flip-flop, which is more efficient because the ICG saves clock power while the data path is simplified.

**Granularity:** Coarse-grained clock gating (gate entire blocks) is simpler but coarser. Fine-grained gating (gate individual flip-flops) maximizes savings but increases area and tool runtime. Most designs use medium granularity: gate at the register-file or functional unit level.

---

### Q3. What is power gating? How does it differ from clock gating?

**Answer:**

**Clock gating** eliminates dynamic power but does nothing about leakage. When a circuit block is idle, its transistors still leak current. For long idle periods (>1 ms), leakage power can exceed any remaining dynamic power.

**Power gating** completely disconnects a power domain from the supply voltage, eliminating both dynamic and static (leakage) power at the cost of losing all state in the powered-down domain.

**Implementation:**

A power gate is a large, high-V_t (high threshold voltage) header (PMOS) or footer (NMOS) transistor inserted between the supply rail and the logic:

```
VDD ----[PMOS Header (Sleep Transistor)]---- VVDD (Virtual VDD)
                    |
              [Logic Block]
                    |
              [NMOS Footer]------- VSS
```

- **High-V_t transistors** are used because leakage through the sleep transistor itself must be minimal when OFF.
- **VVDD (Virtual VDD):** The internal supply rail for the gated logic, which floats when the header is off.
- **Power-on sequence:** When the header turns on, VVDD ramps up and all logic is uninitialized. This is why retention registers and a re-initialization sequence are needed.

**Power gating overhead:**
- Area: sleep transistors add ~10-30% area overhead.
- Wake-up latency: VVDD must ramp from 0 to nominal VDD, which takes time based on the load capacitance and the sleep transistor's drive strength. Typically 10-1000 ns.
- Rush current: turning on the header causes a large instantaneous current (inrush current) as VVDD charges. Must be managed by gradually turning on the header (slew control) or using a soft-start sequence.

**Difference summary:**

| | Clock Gating | Power Gating |
|---|---|---|
| Eliminates dynamic power | Yes | Yes |
| Eliminates leakage power | No | Yes |
| State retention | Yes (all registers hold) | No (state lost unless retention regs used) |
| Wake-up latency | 0-1 cycles | 10-10,000 cycles |
| Implementation complexity | Low (ICG cells, synthesis-automated) | High (isolation cells, retention regs, FSM, UPF) |
| Use case | Frequently idle circuits | Long idle periods (>100 us), aggressive leakage reduction |

---

### Q4. What are isolation cells and retention registers? When are they required?

**Answer:**

Both isolation cells and retention registers are required when power gating is used.

**Isolation cells:**

When a power domain is OFF (VVDD floating or at 0), its output signals are in an indeterminate state (unknown voltage). These signals drive logic in an always-on domain. An unknown voltage on a CMOS gate input causes both PMOS and NMOS to partially conduct -- essentially a short circuit -- causing large static power dissipation and potentially incorrect behavior.

An isolation cell clamps the output of a powered-down domain to a known logic value (0 or 1) when the power domain is off:

```
                    ISO_ENABLE (from power controller, active-low = domain powered on)
                        |
Power-off domain Q ----[AND]---- To always-on domain
                      (or OR with ISO_EN for active-high clamp)
```

- **ISO_AND:** Clamps output to 0 when ISO_ENABLE is low (domain off). Appropriate when the always-on logic treats 0 as "inactive."
- **ISO_OR:** Clamps output to 1 when ISO_ENABLE is low. Appropriate when 1 represents "inactive" (active-low enables, for example).

Isolation cells must be placed in the **always-on** domain (outside the power gate) so they remain powered when the source domain is off.

**Retention registers:**

When a power domain is shut down, all flip-flop state is lost. On power-up, the block must re-initialize from memory or from state saved elsewhere. This re-initialization takes time and is expensive in energy.

A **retention register** has a small, low-power "balloon" latch powered by an always-on supply (VRET, often 0.6-0.8V) that saves the flip-flop's state before power-down:

```
Normal operation: Data <-> Primary FF (powered by VVDD)
Before power-down: SAVE pulse transfers Primary FF -> Balloon latch (powered by VRET)
Power is removed: VVDD goes to 0, Primary FF loses state; Balloon latch retains value
Power restored:   VVDD ramps up
After power-up:   RESTORE pulse transfers Balloon latch -> Primary FF
```

**Trade-offs:** Retention registers are 3-5x larger than standard registers. They should only be used for registers whose state is genuinely needed after wake-up (architectural state, configuration registers). Scratch registers and pipeline state are typically not retained.

---

### Q5. What is DVFS (Dynamic Voltage and Frequency Scaling)? How is it implemented in hardware?

**Answer:**

**DVFS** is a technique that dynamically adjusts the supply voltage and operating frequency of a processor or subsystem in real time to match its computational workload, minimizing power consumption during periods of low demand.

**Physical basis:**

```
P_dynamic = alpha x C x V_DD^2 x f

Maximum frequency is proportional to (V_DD - V_t) / V_DD x 1/T_pd

Therefore: f_max ∝ V_DD (approximately, in the strong inversion regime)
```

If we reduce V_DD by 20%, f_max reduces by approximately 20%, and P_dynamic reduces by 36% (V_DD^2 factor). For a workload that can tolerate 20% lower performance, DVFS delivers 36% power savings.

**DVFS implementation requirements:**

1. **Voltage regulator:** A programmable voltage regulator (typically a PMIC -- Power Management IC) that accepts a digital command and adjusts the output voltage. Implemented as a switched-mode power supply (buck converter) with a digital control interface (I2C, SPI, or proprietary).

2. **PLL/DVFS coordination:** When voltage changes, the maximum safe frequency changes. The correct sequence is:
   - **Scale-down:** Reduce frequency first (by changing PLL divider ratio or switching to a lower-frequency clock), then reduce voltage.
   - **Scale-up:** Increase voltage first (wait for voltage to settle and meet the new timing margins), then increase frequency.
   Reversing this order causes timing violations at the higher frequency before the voltage supports it.

3. **Operating Point Table (OPP):** Pre-characterized voltage-frequency pairs that are verified to meet timing. The hardware/software interface presents a set of safe operating points (e.g., {0.9V, 1.0 GHz}, {1.0V, 1.5 GHz}, {1.1V, 2.0 GHz}).

4. **Voltage ramp time:** A typical PMIC buck converter takes 50-500 us to settle to a new voltage. During this time, the CPU must remain at the lower frequency. Hardware handshaking between the voltage controller and the clock controller ensures the frequency increase happens only after the PMIC signals POWER_GOOD.

5. **Thermal and current sensors:** DVFS is typically driven by a governor (OS scheduler or hardware controller) that monitors die temperature and workload demand, selecting the appropriate OPP to maximize performance within thermal and battery constraints.

---

## Intermediate

### Q6. Explain multi-Vt (multi-threshold voltage) design. How does it balance performance and leakage?

**Answer:**

Modern process nodes offer transistors with multiple threshold voltage (Vt) options from the same foundry:

| Vt Type | Threshold Voltage | Speed | Leakage | Typical Use |
|---|---|---|---|---|
| LVT (Low Vt) | ~0.2-0.3V | Fastest | Highest | Critical timing paths |
| SVT / RVT (Standard/Regular Vt) | ~0.35-0.45V | Medium | Medium | General logic |
| HVT (High Vt) | ~0.5-0.6V | Slower | Lowest | Non-critical paths, power-saving |
| SLVT (Super Low Vt) | ~0.1-0.2V | Fastest (10-20% faster than LVT) | Very High | Extremely critical paths only |

**Design strategy:**

1. Synthesis and PnR tools initially map all cells to SVT.
2. STA identifies critical paths (setup slack < 0 or close to 0).
3. Critical path cells are swapped to LVT to increase speed (at the cost of more leakage).
4. Non-critical paths with large positive slack are swapped to HVT to reduce leakage (at the cost of some speed, which the slack absorbs).
5. The result is a leakage-power-optimized design where only the speed-critical cells use fast (leaky) transistors.

**Leakage trade-off example:**

In a 16nm FinFET design:
- HVT leakage: ~1 pA/um gate width
- SVT leakage: ~10 pA/um gate width
- LVT leakage: ~100 pA/um gate width

If 80% of cells (by count) can be HVT and 20% must be LVT for timing:
- Mixed design: 0.8 x 1 + 0.2 x 100 = 20.8 pA/um (average)
- All SVT: 10 pA/um (average)
- All LVT: 100 pA/um (average)

The mixed design reduces leakage by 5x compared to all-SVT without sacrificing performance on critical paths.

---

### Q7. What are power domains? How does UPF (Unified Power Format) describe them?

**Answer:**

A **power domain** is a region of a design that shares a single supply voltage and can be independently power-gated or voltage-scaled. Modern SoCs may have 5-20+ power domains.

**Typical SoC power domains:**

- **Always-on (AON) domain:** PMU, reset controller, wakeup timer. Never powered off. Lowest power possible.
- **CPU domain:** One per CPU cluster. Power-gated during deep sleep; DVFS-capable.
- **GPU domain:** Power-gated when GPU is not in use; DVFS-capable.
- **Display domain:** Powered on only when display is active.
- **Memory controller domain:** Always on when DRAM must remain accessible.
- **Peripheral domain(s):** Various groupings of peripherals; may share a domain or be individually gated.

**UPF (Unified Power Format):**

UPF is an IEEE standard (IEEE 1801) for describing power intent in a machine-readable format that EDA tools use for:
- Power-aware synthesis
- Power-aware simulation (X-propagation for powered-down domains)
- Automated insertion of isolation cells, retention registers, and level shifters
- Physical implementation guidance

**Key UPF constructs:**

```tcl
# Define supply nets
create_supply_net VDD
create_supply_net VSS
create_supply_net VRET -domain AON_domain   ;# Always-on retention supply

# Define power domains
create_power_domain CPU_domain -include_scope
create_power_domain AON_domain -include_scope

# Connect supply ports to nets
connect_supply_net VDD -ports {CPU_domain/primary_power_port}

# Define power switches (power gates)
create_power_switch cpu_pg_switch \
    -domain CPU_domain \
    -input_supply_port {VDD_in VDD} \
    -output_supply_port {VDD_out VVDD_CPU} \
    -control_port {sleep_ctrl CPU_sleep_n}

# Define isolation strategy
set_isolation cpu_iso \
    -domain CPU_domain \
    -isolation_power_net VDD \
    -isolation_ground_net VSS \
    -clamp_value 0 \
    -applies_to outputs

# Define retention strategy
set_retention cpu_ret \
    -domain CPU_domain \
    -retention_power_net VRET \
    -retention_ground_net VSS
```

EDA tools parse UPF to automatically insert isolation cells at domain boundaries, apply retention flip-flop variants, and perform power-aware timing analysis.

---

### Q8. What is IR drop? How does it affect circuit operation and how is it managed?

**Answer:**

**IR drop** is the voltage drop across the resistance of the power distribution network (metal wires, vias, contacts from the package pins to individual transistors). By Ohm's law:

```
V_drop = I x R

Where:
  I = instantaneous current draw of the circuit block
  R = resistance of the power network path from supply to the block
```

**Effect on circuit timing:**

A lower V_DD directly reduces maximum operating frequency (gate delay increases as V_DD decreases) and increases setup time requirements. If a block draws 10% more current than expected and the PDN has insufficient copper, the effective V_DD at that block may drop 5-10% below nominal.

```
Example: Nominal V_DD = 1.0V, target frequency 2 GHz
IR drop = 50 mV -> Effective V_DD = 0.95V
New maximum frequency = 2 GHz x (0.95/1.0) ≈ 1.9 GHz  (approximately)
Setup time margin lost -> timing failure without guard-banding
```

**Static vs dynamic IR drop:**

- **Static IR drop:** Average current draw, creates a DC offset. Calculated from average power density. Indicates long-term resistive gradients across the chip.
- **Dynamic IR drop:** Instantaneous current spikes caused by simultaneous switching of large logic cones (e.g., a cache read, a decode event, a bus transaction). These cause voltage droops lasting 100 ps to 10 ns. Dynamic IR drop is typically 2-5x larger than static IR drop and is harder to analyze.

**Management techniques:**

1. **Power grid design:** Multiple metal layers dedicated to power distribution. Wider straps on higher metal layers (low R). Dense vias between layers. Follows a grid pattern to minimize R from any point to the supply ring.
2. **Decoupling capacitors (decaps):** On-chip capacitors placed near power-hungry logic. They supply instantaneous current during a switching event, preventing V_DD from drooping. After the event, they slowly recharge from the PDN. Area cost: ~0.5-2% of chip area in dedicated decaps.
3. **Guard-banding:** Add a worst-case IR drop margin to timing analysis (e.g., analyze timing at V_DD - 50 mV for worst-case corners).
4. **Activity-aware floorplanning:** Place high-power blocks (CPU cores, GPU, DDR PHY) near the package power pins to minimize the PDN resistance on the high-current paths.
5. **Power grid simulation:** Vectored simulation (using activity from gate-level simulation) drives dynamic IR drop analysis. Tools: Cadence Voltus, Synopsys PrimeRail.

---

## Advanced

### Q9. How is low-power design implemented at the architectural level (before RTL)?

**Answer:**

The largest power savings come from architectural decisions made before a single line of RTL is written. By the time RTL is coded, only 10-30% of the potential power reduction remains accessible through cell-level techniques.

**Architectural low-power techniques:**

**1. Algorithm selection and data representation:**
- Bit-width minimization: use the minimum number of bits required for accuracy. A 16-bit multiplier uses ~4x less power than a 32-bit multiplier.
- Data encoding: use bus invert coding (transmit the complement of data if it has more 1-to-0 transitions, along with an invert flag) to minimize transitions on high-capacitance buses.
- Arithmetic sharing: share multipliers and ALUs across pipeline stages rather than duplicating them for each stage.

**2. Memory hierarchy design:**
- Minimize accesses to large (high-power) memories by using small scratchpads.
- Cache sizing: a larger cache reduces DRAM accesses (each DRAM access costs 100-1000x more energy than an L1 hit) but the cache itself consumes leakage power. Optimal cache size depends on working set.
- SRAM banking: activate only the bank containing the required data. Unaccessed banks can have their bitlines precharged only to half-swing (half-VDD) to reduce precharge power.

**3. Parallelism vs frequency trade-off:**
- For a fixed throughput requirement, running two cores at V1/f1 versus one core at V2/f2 where f2=2*f1:
  - V2 > V1 (higher frequency requires higher voltage)
  - P_two_cores = 2 x alpha x C x V1^2 x f1
  - P_one_core = alpha x C x V2^2 x 2f1
  - Since V2 > V1, P_two_cores < P_one_core (parallel is more efficient)
- This is why modern mobile SoCs use many small "efficiency" cores plus a few large "performance" cores (big.LITTLE, DynamIQ).

**4. Pipeline depth optimization:**
- Deeper pipelines allow lower V_DD at the same throughput (each stage is shorter, fits in a smaller timing budget at lower voltage).
- Diminishing returns: deeper pipelines increase pipeline register power and add inter-stage hazard penalties.
- Sweet spot: 12-20 pipeline stages for server-class cores; 6-10 for mobile/embedded.

**5. Functional unit power gating:**
- Gate power to unused functional units (FPU, vector unit, cryptography accelerators) at fine granularity.
- Requires architectural tracking of which units are needed for pending instructions.

---

### Q10. Explain electromigration and how it constrains power grid design.

**Answer:**

**Electromigration (EM)** is the physical movement of metal atoms in a conductor caused by momentum transfer from high-density electron flow. Over time, EM causes:
- **Void formation:** Metal atoms are swept away from a location, creating a void (open circuit).
- **Hillock formation:** Metal atoms accumulate at another location, potentially causing a short circuit to an adjacent wire.

**Black's equation (EM lifetime):**

```
MTTF = A x J^(-n) x exp(E_a / k_B x T)

Where:
  MTTF = Mean Time To Failure
  A    = material/geometry constant
  J    = current density (A/m^2)
  n    = current exponent (typically 1-2)
  E_a  = activation energy (~0.8 eV for Al; ~0.9 eV for Cu)
  k_B  = Boltzmann constant
  T    = temperature (Kelvin)
```

**Key implications:**

1. **Current density limits:** Foundries specify maximum allowed current density per wire width and metal layer (typically in A/um of wire width). Power grid wires must be wide enough to carry the maximum expected current without exceeding this limit.

2. **Temperature sensitivity:** EM lifetime decreases exponentially with temperature (exp(-E_a/kT)). A 10 degree C increase roughly halves wire lifetime. Hot spots in the chip are EM risk areas.

3. **Average vs RMS vs peak current:**
   - DC current: full J budget applies.
   - AC (bidirectional) current: EM is partially reversible -- atoms pushed in one direction are partially pulled back. Foundries specify a higher J_AC limit than J_DC.
   - Unidirectional pulsed current: use J_RMS for analysis.

4. **Via EM:** Vias (inter-layer connections) often have the tightest EM limits because of their small cross-sectional area. The current density through a via can be much higher than the wire it connects. EM analysis includes via current density checks.

**Power grid EM management:**

- Size power grid wires to maintain J < J_max at worst-case current.
- Use multiple parallel vias at high-current connections (each via carries a fraction of the total current).
- Place high-current paths on upper metal layers (thicker, lower resistance, lower current density for same current).
- Thermal-aware floorplanning: keep high-power blocks away from temperature-sensitive areas; add thermal vias to spread heat.

---

### Q11. Describe the power sign-off flow. What tools and checks are involved?

**Answer:**

Power sign-off ensures that a chip meets power consumption specifications, IR drop requirements, and electromigration limits before tape-out. Failures found after tape-out are extremely costly to fix.

**Power sign-off flow:**

```
RTL Gate-Level Netlist
        |
[Switching Activity Generation]
   - Gate-level simulation with representative workloads
   - VCD (Value Change Dump) or SAIF (Switching Activity Interchange Format) output
   - Vectorless estimation using average activity factors where simulation is unavailable
        |
[Static Power Analysis]
   - Tool: Synopsys PrimePower, Cadence Voltus-Fi
   - Leakage per cell from liberty models x cell count
   - Internal dynamic power from pin toggle rates x capacitance
   - Generates per-block and per-module power estimates
        |
[Dynamic IR Drop Analysis]
   - Tool: Cadence Voltus, Synopsys PrimeRail
   - Requires: routed DEF/GDS, power grid extraction (SPEF/RC data)
   - Input: VCD from gate-level simulation (captures simultaneous switching events)
   - Output: worst-case voltage map across the chip and over time
   - Sign-off criteria: V_drop < budget (e.g., < 5% of V_DD)
        |
[Electromigration Analysis]
   - Tool: Cadence Voltus, Ansys Totem
   - Checks average and RMS current density in every wire segment and via
   - Must meet foundry EM rules for target lifetime (typically 10 years at rated temp)
        |
[Thermal Analysis]
   - Tool: Ansys RedHawk, Cadence Voltus thermal engine
   - Maps power density to temperature using thermal resistance models
   - Identifies hot spots that violate maximum junction temperature
        |
[Sign-off Signoff: All checks pass -> Tape-Out]
```

**Power budget breakdown (typical SoC):**

```
Total power budget: 4W (example mobile SoC at max load)
  CPU cluster:   1.5W (38%)
  GPU:           1.2W (30%)
  Memory subsystem: 0.4W (10%)
  Display:       0.3W ( 8%)
  Connectivity:  0.2W ( 5%)
  Other:         0.4W (10%)
```

**Common sign-off failures and remedies:**

| Failure | Root Cause | Remedy |
|---|---|---|
| IR drop too high | PDN resistance too large, or current higher than expected | Widen power straps, add more vias, add decaps |
| EM violation | Wire too narrow for peak current | Widen wire, add parallel wires, reduce current density by splitting load |
| Thermal violation | High power density in localized region | Floorplan change, add thermal vias, reduce clock frequency in hot block |
| Leakage over budget | Too many LVT cells or too few power-gated domains | Replace non-critical LVT with HVT, add clock gating, extend power gating scope |

---

### Q12. What is the role of decoupling capacitors? How do you size them?

**Answer:**

**Decoupling capacitors (decaps)** are capacitors placed on-chip between VDD and VSS near power-hungry logic to:
1. Supply instantaneous current during switching events, preventing voltage droops.
2. Filter high-frequency noise on the power supply.

**How they work:**

During a switching event, a block of logic suddenly demands a large transient current I(t). The PDN resistance R and inductance L prevent this current from arriving instantaneously from the package pins. Instead, the decoupling capacitor C_decap supplies the deficit charge:

```
V_droop = -L x dI/dt     (inductive droop, during the initial ramp)
V_droop = I x R           (resistive droop, sustained)

C_decap supplies charge: Q = C_decap x delta_V
```

**Sizing decoupling capacitors:**

```
Required C_decap = (I_peak x t_event) / delta_V_allowed

Where:
  I_peak         = peak current surge of the switching event
  t_event        = duration of the current surge (rise time of switching event, ~100-500 ps)
  delta_V_allowed = maximum allowed voltage droop (e.g., 3% of VDD = 30 mV at 1V)
```

**Example:**

```
I_peak = 500 mA (CPU core simultaneous switching)
t_event = 200 ps
delta_V = 30 mV

C_decap = (0.5 x 200e-12) / 0.030 = 3.3 nF
```

**Types of on-chip decaps:**

1. **Gate-oxide capacitor:** Uses a transistor gate as a capacitor (high density, ~10-30 fF/um^2 at 16nm). Limitation: gate leakage (thin oxide) and reliability (stress during large V_DD swings).
2. **MIM (Metal-Insulator-Metal) capacitor:** Metal layers separated by a high-k dielectric. Lower density than gate cap but better reliability and predictable behavior.
3. **N-well capacitor:** P-substrate to N-well junction reverse-biased. Low density, very low leakage.

**Area budget:** Typical on-chip decap allocation is 0.5-2% of total chip area. Decaps are placed in filler cells (the gaps between logic cells after placement) and in dedicated decap arrays near high-power blocks.

---

## Summary: Low-Power Design Technique Selection

| Technique | Power Type Addressed | Complexity | Applicable Design Stage |
|---|---|---|---|
| Algorithm optimization | Dynamic + Leakage | Low | Architecture |
| Parallelism (reduce V_DD) | Dynamic (V^2 savings) | Medium | Architecture/RTL |
| Clock gating | Dynamic (clock power) | Low | RTL/Synthesis |
| Multi-Vt cell assignment | Static (leakage) | Low | Synthesis/PnR |
| Power gating | Dynamic + Static | High | Architecture/RTL/Physical |
| Retention registers | -- (enables power gating) | High | RTL/Physical |
| DVFS | Dynamic (V^2 + f savings) | High | System/Architecture |
| Data encoding (bus invert) | Dynamic (bus switching) | Medium | RTL |
| Memory banking | Dynamic (bitline power) | Medium | RTL/Physical |
| IR drop optimization | -- (reliability/margin) | Medium | Physical |
| Decoupling capacitors | IR drop / noise | Low | Physical |

## Key Formulas Quick Reference

```
Dynamic power:  P_dyn = alpha x C x V_DD^2 x f
Leakage power:  P_leak = I_sub x V_DD  (I_sub doubles per ~10 mV V_t reduction)
DVFS savings:   P_new/P_old = (V_new/V_old)^2 x (f_new/f_old)
IR drop:        V_drop = I x R_PDN  (worst case: peak current x max path resistance)
EM lifetime:    MTTF = A x J^-n x exp(E_a / kT)
Decap sizing:   C = I_peak x t_event / delta_V_allowed
```
