# Power Analysis

## Overview

Power is a first-class design constraint in modern ASIC and FPGA design. Exceeding
the power budget causes thermal failures, reduces battery life, increases packaging cost,
and can violate functional correctness through IR drop. Power analysis spans estimation
early in the design, verification at sign-off, and physical mitigation throughout.

---

## Concept Reference

### Power Components

```
P_total = P_dynamic + P_static

P_dynamic = P_switching + P_short_circuit
  P_switching = alpha * C_L * V_DD^2 * f
    alpha     : switching activity (0 to 1; fraction of cycles the node toggles)
    C_L       : load capacitance
    V_DD      : supply voltage
    f         : clock frequency

  P_short_circuit : brief direct path from VDD to GND during transitions (small, <5% of dynamic)

P_static = P_leakage
  = I_sub * V_DD  (subthreshold leakage through off transistors)
  + I_gate * V_DD (gate tunneling leakage, significant at <20nm)
```

At older nodes (180nm): static power < 10% of total.
At modern nodes (7nm, 5nm): static power can be 30-50% of total even for fully active designs.

---

## Tier 1 — Fundamentals

### Q1. What are the three main components of CMOS power? Which dominates at advanced nodes?

**Answer:**

**1. Dynamic switching power:**
```
P_switching = alpha * C_L * V_DD^2 * f
```
Every time a node switches (0→1 or 1→0), energy is drawn from VDD to charge/discharge
the load capacitance C_L. This is the largest power component in active circuits.

- alpha = 0.1 means the node toggles on 10% of clock cycles.
- C_L includes gate capacitance of driven cells and wire capacitance.
- VDD^2 dependence makes voltage reduction the most powerful lever.

**2. Short-circuit power:**
During a gate input transition, both PMOS (pull-up) and NMOS (pull-down) transistors
conduct briefly. This direct path from VDD to GND creates a short current pulse.
Approximately 5-15% of dynamic power in well-designed circuits with controlled slew rates.
Minimized by keeping input slew rates fast (strong drivers, good buffering).

**3. Static leakage power:**
```
P_leakage = I_leakage * V_DD

I_leakage = I_sub + I_gate + I_junction
  I_sub  : subthreshold current through nominally-off transistors
            ~ I_0 * exp(-(V_GS - V_th) / (n * k * T / q))
  I_gate : direct tunneling through thin gate oxide (< 2nm at advanced nodes)
  I_junct: junction reverse bias leakage (small)
```

**Which dominates at advanced nodes:**

At 28nm and below, subthreshold leakage grows rapidly because:
- V_th is reduced to maintain performance at lower VDD.
- Lower V_th means more subthreshold current when the transistor is "off."
- Gate oxide thinned below 2nm for FinFET gates increases gate tunneling.

At 7nm:
- A chip in standby mode (no switching) can draw 20-30% of its active power just from leakage.
- In high-temperature environments, leakage doubles every 10°C.

---

### Q2. How does voltage scaling affect power? What are the trade-offs?

**Answer:**

**Power vs voltage:**
```
P_dynamic ∝ V_DD^2
P_static  ∝ V_DD (approximately; leakage also increases with VDD through DIBL)
P_total   ∝ V_DD^2 (dynamic dominated) or V_DD (static dominated)
```

Reducing VDD from 1.0V to 0.8V (20% reduction):
```
P_dynamic: (0.8/1.0)^2 = 0.64 → 36% reduction
```

**Trade-off — timing:**
Lower voltage → slower transistors → longer gate delays → lower maximum clock frequency.
The relationship is approximately:
```
f_max ∝ (V_DD - V_th)^2 / V_DD   (velocity-saturated CMOS model)
```

**Dynamic Voltage and Frequency Scaling (DVFS):**
Modern processors adjust VDD and f together based on workload:
- Heavy load: high V, high f (high performance, high power).
- Light load: low V, low f (low performance, low power).

At low utilization, DVFS can reduce power by 5-10x while maintaining acceptable throughput.

**Power gating (multi-VDD):**
Different blocks operate at different voltages:
- CPU core: 0.9V for performance.
- LPDDR controller: 1.2V (I/O standard).
- Display interface: 1.8V.
- Always-on retention logic: 0.6V.

Level shifters convert signal levels at domain boundaries (see STA file for timing implications).

---

### Q3. What is IR drop? How does it affect circuit correctness?

**Answer:**

**IR drop** is the voltage loss along power delivery paths due to the resistance of metal
wires. Named after Ohm's Law: V = I × R.

```
VDD_rail ──[R_PCB]──[R_pkg]──[R_C4_bump]──[R_power_grid]──► VDD at cell
         ^                                                       |
     Power Supply                                          VDD seen by cell = VDD_supply - ΔV
```

**Effect on circuit correctness:**

Lower VDD at a cell's power pin means:
1. **Slower gates:** Drive strength reduces with lower VDD. Gate delay increases.
2. **Reduced noise margin:** The difference between VIH (minimum input high) and VOH
   (minimum output high) shrinks. Less margin against noise coupling.
3. **Timing violation:** If VDD drops enough, a path that barely met timing now fails.
   The STA was run at nominal VDD; a 100mV drop can add 10-20% to gate delays.
4. **Functional failure:** If VDD drops below the cell's minimum operating voltage (V_min),
   the cell may output an incorrect value.

**Types of IR drop:**

- **Static IR drop:** Average DC current × resistance. Determined by the average switching
  activity. Addresses power grid design (stripe width, via count).
- **Dynamic IR drop:** Transient current spikes when large portions of the circuit switch
  simultaneously (e.g., at the first clock edge after a long scan shift). Addressed by
  decoupling capacitance.

**Mitigation:**
- Wider power straps (lower resistance).
- More power vias (lower contact resistance).
- Decoupling capacitors (decaps) near high-activity blocks.
- P/G (power/ground) ring around each block.
- Multiple VDD/VSS connections from package (C4 bumps in flip-chip).

---

### Q4. What is electromigration (EM) and how is it prevented in ASIC design?

**Answer:**

**Electromigration** is the physical movement of metal atoms in a conductor due to
momentum transfer from conducting electrons. At high current densities, electrons
"push" metal atoms, causing:
- **Void formation:** atoms leave a region → wire resistance increases → eventually open circuit.
- **Hillock formation:** atoms accumulate elsewhere → shorts to adjacent wires.

EM is a reliability failure: a chip may work fine initially but fails after months or
years of operation.

**EM limit:** Each metal layer and width has a **maximum current density** limit specified
by the foundry. Typically expressed as mA/um of wire width.

```
Example: Metal 3, width = 0.2um, EM limit = 1.5 mA/um
Maximum current = 1.5 × 0.2 = 0.3 mA

If actual current = 0.5 mA: EM violation; wire fails over time.
Fix: widen to at least 0.34 um, or add parallel routing.
```

**EM checking in sign-off:**

Tools (Mentor Calibre EM, Synopsys PrimePower / Redhawk) compute:
1. Average current density through each wire from power analysis.
2. Peak current density (from dynamic simulation or worst-case switching).
3. Compare against foundry EM limits at the operating temperature.

**Temperature dependence:** EM rate follows Black's equation:
```
MTTF ∝ J^(-n) × exp(E_a / k_B × T)

where J = current density, n ≈ 2, E_a ≈ 0.7-0.9 eV (activation energy), T = temperature
```

Higher temperature dramatically accelerates EM. Chips running at 125°C have much shorter
EM MTTF than the same chip at 70°C.

**Prevention:**
- Size power straps to keep current density below EM limits with margin.
- Avoid long, narrow signal wires carrying high switching currents.
- Use upper metal layers (thicker, lower resistance per width) for power distribution.
- Redundant vias reduce resistance at via stacks.

---

## Tier 2 — Intermediate

### Q5. Describe the power estimation flow. What is switching activity and how is it obtained?

**Answer:**

**Power estimation flow:**

```
Early design:
  1. Architectural estimates (activity × capacitance models)
  2. Synthesis power report (rough, uses toggle rate defaults)

Pre-layout:
  3. Synthesis + wireload model → estimated capacitances
  4. Switching activity from RTL simulation (VCD/SAIF file)
  5. Power estimation tool (Synopsys PrimePower, Cadence Joules)

Post-layout:
  6. Extracted parasitic capacitances (StarRC / Quantus)
  7. Gate-level simulation with test vectors → switching activity
  8. Final power sign-off (PrimePower or Redhawk with extracted parasitics)
```

**Switching activity** is the fraction of clock cycles in which a node toggles.
It is obtained from:

1. **VCD (Value Change Dump):** A file output by simulation containing every signal
   transition with timestamps. Very accurate but large (GB for long simulations).
   ```
   $dumpvars;  // Verilog directive to start VCD generation
   ```

2. **SAIF (Switching Activity Interchange Format):** A summarized version of switching
   activity: transition count and total time spent at each logic value per net.
   More compact than VCD. Generated by synthesis or simulation tools.

3. **Vectorless estimation:** When no simulation is available, the tool applies statistical
   models: random logic → 0.1-0.25 toggle rate; clock nets → 1.0; control signals → 0.05.
   Less accurate but fast for early estimates.

**Accuracy vs runtime trade-off:**
- Gate-level sim with extracted parasitics + VCD: most accurate, slowest (hours-days).
- RTL sim with wireload + SAIF: 10-20% accuracy, fast.
- Vectorless: factor of 2-3x accuracy, instant.

---

### Q6. What are power domains and retention registers? Describe a complete power gating flow.

**Answer:**

**Power domains:** Different blocks of the chip can have their power supply independently
controlled. When a block is not needed, its power supply is shut off (power gating),
eliminating leakage current.

**Components of a power domain:**

1. **Power switch cells (header/footer):** Large transistors in series with VDD (header)
   or VSS (footer) that disconnect the block from the supply when gated off.
   ```
   VDD ──[PMOS switch]── VDDG (virtual VDD for the gated domain)
         switch_ctrl (from power controller)
   ```

2. **Isolation cells:** Prevent floating outputs from the powered-down domain from
   propagating to the always-on domain. Output is clamped to 0 (or 1) when the domain is off.
   ```
   out = enable ? in : '0';  // functional
   ```

3. **Level shifters:** Where a signal crosses from one voltage level to another.

4. **Retention registers:** Special flip-flops with a shadow latch connected to an
   always-on supply. When the domain powers down, the FF first saves its state to the
   shadow latch. On power-up, the state is restored. Avoids the need to re-initialize
   the block from scratch after power-off.
   ```
   save  : state → shadow latch
   restore: shadow latch → FF
   ```

**Power gating sequence (power-off):**
1. Software signals the block to enter idle state (quiesce).
2. Power controller asserts `save` to retention registers (state saved to shadow latches).
3. Power controller asserts ISO_EN to isolation cells (outputs clamped).
4. Power controller opens the power switch (VDDG collapses).
5. Block is fully off; only the always-on supply feeds the shadow latches and isolation cells.

**Power-on sequence (reverse):**
1. Power controller closes the power switch (VDDG rises).
2. Wait for VDDG to stabilize (POR or power-good signal).
3. Power controller asserts `restore` to retention registers (state restored from shadow latches).
4. Power controller deasserts ISO_EN (block outputs reconnected).
5. Block begins normal operation from saved state.

**Risk:** If the power-off sequence is not followed precisely — e.g., ISO is removed before
power is stable — the block may output garbage values that corrupt the always-on domain's state.

---

### Q7. How do decoupling capacitors help with dynamic IR drop? How are they placed in an ASIC?

**Answer:**

**The problem:**
When a large number of gates switch simultaneously (e.g., at a global synchronization event),
they all demand current from the power grid at the same instant. The inductance of the power
delivery path (PCB traces, package leads, bond wires, C4 bumps) prevents instantaneous
current delivery. The power supply voltage at the die droops:

```
ΔV_droop = L × dI/dt

where L = total package inductance and dI/dt = rate of current demand increase.
```

This is dynamic IR drop — a fast transient event distinct from static IR drop.

**How decoupling capacitors help:**

A decoupling capacitor (decap) placed near switching logic provides a local charge reservoir.
When many gates switch and demand current instantly, they draw from the decap rather than
from the distant power supply. The decap keeps the local VDD stable during the transient.

```
VDD ──[Package Inductance]──[Decap]── switching logic
                                |
                            Charge reservoir
```

After the transient, the decap recharges slowly from the supply.

**Types of decaps in ASIC:**

1. **MIM (Metal-Insulator-Metal) capacitors:** Dense, specific layout structures using
   metal layers. Higher capacitance per area but take up routing resources.

2. **Gate oxide decaps:** MOSFET gate capacitance used as a capacitor (source/drain tied
   to VSS or VDD, gate connected to opposite rail). Very dense; risk: gate oxide stress
   and possible leakage at high voltages.

3. **Filler cells:** In standard cell rows, empty sites are filled with filler cells that
   contain gate oxide decaps. These are inserted automatically during physical design.

4. **Package-level decaps:** Capacitors on the PCB, on the package substrate, and in the
   package itself provide larger capacitance at longer distances.

**Placement:** Decaps are placed:
- Adjacent to high-activity blocks (cache, ALU, bus interfaces).
- Near the power grid straps (to minimize resistance between decap and logic).
- In spare site rows (automated by P&R tool's decap insertion step).
- Around the perimeter of large macros (SRAM, analog).

---

## Tier 3 — Advanced

### Q8. Explain the power grid design methodology. How do you size power straps to avoid IR drop and EM failures?

**Answer:**

**Power grid design methodology:**

1. **Estimate total current demand:**
   ```
   I_total = P_chip / VDD
   Example: 5W chip at 1V → 5A total
   ```

2. **Distribute current across the grid:**
   A hierarchical grid distributes current from C4 bumps → global straps → local straps → standard cell rows.

3. **Size straps to meet resistance budget:**
   The IR drop budget is typically 5-10% of VDD:
   ```
   ΔV_max = 50 mV (for 5% of 1V)
   Required resistance: R = ΔV/I
   ```
   For a block consuming 500 mA fed by two power straps:
   ```
   R_max = 50 mV / 500 mA = 0.1 Ω per strap
   Metal resistance: ρ/width × length
   Adjust width to achieve R ≤ R_max
   ```

4. **EM constraint determines minimum width:**
   ```
   Max current per strap = EM_limit × width
   Required width = I_strap / EM_limit
   ```
   Take the larger of the IR-required width and the EM-required width.

5. **Verify with Redhawk/Voltus:**
   After laying out the power grid, run IR drop analysis. Identify hot spots (cells with
   high ΔV) and add straps or widen existing ones.

**Grid layers (typical rule of thumb):**

| Layer | Width | Pitch | Purpose |
|-------|-------|-------|---------|
| M2/M3 | 0.2-0.5 um | Standard cell row height | Cell-level rails |
| M4/M5 | 1-4 um | 10-50 um | Local distribution |
| M6/M7 | 4-20 um | 50-200 um | Block-level distribution |
| M8/M9 | 10-50 um | 100-500 um | Global (top metal) |

**Bump grid (flip-chip):**
In flip-chip packages, C4 bumps cover the die surface. The ratio of VDD bumps to VSS bumps
is approximately 1:1. More bumps = lower effective inductance = better power delivery.
Target: one C4 bump per ~1-2 mA of continuous current.
