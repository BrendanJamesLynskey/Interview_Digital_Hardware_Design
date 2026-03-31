# Physical Design Basics

## Overview

Physical design (also called back-end design or implementation) transforms a gate-level
netlist into a physical layout (GDSII) ready for fabrication. It encompasses floorplanning,
placement, clock tree synthesis, routing, and sign-off. Physical design engineers must
understand not just the tools but the underlying physical effects — crosstalk, antenna,
signal integrity — that make the difference between a working chip and a silicon failure.

---

## Concept Reference

### Metal Stack

A modern ASIC process (e.g., TSMC 7nm) has 12-16 metal layers:

```
Top metals (M10-M16): Thick, wide, low resistance — power grid, global signals
                       Width: 1-10 um; resistance: 0.02-0.1 Ω/um

Mid metals (M5-M9):   Medium width — semi-global signals, clock distribution
                       Width: 0.1-0.5 um; resistance: 0.1-1 Ω/um

Lower metals (M1-M4): Thin, dense — local standard cell wiring
                       Width: 0.02-0.1 um; resistance: 1-10 Ω/um
```

**Via:** Tungsten plug (or copper) connecting adjacent metal layers. Via resistance adds
significantly to RC delay. Multiple vias in parallel (via stacks, via arrays) reduce resistance.

### Routing Resources

After placement, the router connects all nets using available metal tracks:
- Each metal layer has preferred routing direction (e.g., M2=horizontal, M3=vertical).
- Tracks are defined by minimum pitch (wire + spacing) for each layer.
- Routing density = fraction of available tracks used; > 85-90% indicates congestion.

---

## Tier 1 — Fundamentals

### Q1. What is the antenna effect in VLSI routing? How is it fixed?

**Answer:**

**The antenna effect** (also called charge accumulation or plasma-induced gate oxide damage)
occurs during the metal etching step of fabrication.

**How it happens:**

During plasma etching, metal wires are exposed to a plasma that contains charged ions.
Long metal segments or large metal areas collect charge from the plasma. If the only
connection from a long metal wire to the chip is through a MOSFET gate (thin oxide),
the accumulated charge has nowhere to go except through the gate oxide — potentially
destroying it.

```
Long metal wire (collecting plasma charge)
         |
         | (charge builds up — no other path to ground)
         |
    [Gate oxide] -- breaks down if voltage exceeds oxide breakdown (~10V for 2nm oxide)
         |
    Transistor drain/source (the only other connection)
```

**Antenna ratio:** The ratio of metal area to gate oxide area for a net:
```
Antenna ratio = Metal area connected to gate / Gate oxide area

Foundry rule: Antenna ratio <= 400 (typically; varies by layer and foundry)
```

**Fixes:**

1. **Antenna diode:** Connect a reverse-biased diode from the metal net to VDD or GND.
   During fabrication, the diode bleeds accumulated charge to the supply — acting as a
   current leak that prevents voltage buildup. In normal operation (reverse biased), the
   diode draws negligible current. The EDA tool inserts antenna diodes automatically.

2. **Metal jumping (routing layer change):** Break the long metal run by jumping to a
   higher metal layer. The charge on the lower layer is not transferred to the higher
   layer during the higher-layer etch step (only the higher layer is being etched at that point).
   ```
   M2 (long run)
      |
   Via to M3
      |
   M3 (continue routing)
   ```

3. **Shorter routes:** Avoid routing nets as single long wires. The router can use shorter
   segments connected through vias.

**DRC check:** Antenna violations are checked by the DRC tool as a layer-specific rule.
Each new metal layer that connects to a gate requires verification that the accumulated
area doesn't exceed the limit.

---

### Q2. What is crosstalk? Describe coupling noise and how it affects timing.

**Answer:**

**Crosstalk** occurs when capacitive coupling between adjacent parallel metal wires causes
one wire (the **aggressor**) to induce voltage noise on another wire (the **victim**).

**Coupling capacitance model:**
```
Wire A (aggressor): switching 0→1
Wire B (victim):    static

Coupling capacitor C_cc between A and B:
  When A switches, dV/dt is non-zero → current i = C_cc × dV/dt flows into B.
  This current charges B's load → voltage glitch on B.
```

**Two types of crosstalk effect:**

1. **Functional crosstalk (noise):**
   The glitch on the victim wire reaches a gate input. If the victim signal is at a
   quasi-static value and the glitch is large enough to cross the switching threshold,
   the gate may interpret it as a logic transition — a functional error.

   **Noise margin:** The victim must have sufficient noise margin (VDD - noise_threshold)
   to tolerate the glitch. Analyzed by noise analysis tools (Synopsys Primewave, PrimeNoise).

2. **Timing crosstalk (delta delay):**
   The coupling also affects propagation delay on the victim:
   - **Same-direction switching (both aggressor and victim switching 0→1):**
     The aggressor helps charge the victim net — victim delay **decreases** (timing help).
   - **Opposite-direction switching (aggressor 0→1, victim 1→0):**
     The aggressor fights the victim's transition — victim delay **increases** (timing hurt).

   STA tools apply coupling-aware timing analysis using the SPEF (Standard Parasitics
   Exchange Format) extracted file, which includes coupling capacitances.

**Mitigation:**

- **Shielding:** Route a ground (VSS) wire between the aggressor and victim. The shield
  absorbs the coupling current before it reaches the victim.
- **Wider spacing:** Increase the wire pitch between critical nets (at the cost of routing area).
- **Perpendicular routing:** Route aggressor and victim on different layers with perpendicular
  preferred directions — parallel length is minimized.
- **Buffer insertion:** Add a buffer on the victim net to restore its voltage and reduce
  the time window during which the victim is susceptible to coupling.
- **Reduced wire length:** Shorter parallel runs = less coupling capacitance.

---

### Q3. What is signal integrity (SI) and what are its main concerns in high-speed designs?

**Answer:**

**Signal integrity (SI)** is the study of ensuring that signal waveforms remain
sufficiently clean and stable as they travel through the interconnect (wires, vias,
transmission lines).

**Main SI concerns:**

1. **Crosstalk (covered above):** Capacitive coupling between adjacent wires.

2. **Transmission line effects:**
   At high frequencies (typically when wire length > λ/10 or > 1/10 of the signal rise
   time × propagation velocity), wires behave as transmission lines rather than simple RC elements.
   Without impedance matching, **reflections** occur at discontinuities (vias, stubs, terminations).

   ```
   Reflection coefficient: Γ = (Z_L - Z_0) / (Z_L + Z_0)
   where Z_0 = line impedance, Z_L = load impedance

   Γ = 1  (open circuit: full positive reflection)
   Γ = -1 (short circuit: full negative reflection)
   Γ = 0  (matched: no reflection)
   ```

   On-chip: wire inductance is small (chip is small); transmission line effects are usually
   minor at < 5 GHz. On PCB or package: transmission line effects are critical at >1 GHz.

3. **Power/ground bounce (simultaneous switching noise, SSN):**
   When many I/O drivers switch simultaneously, the package inductance causes the
   ground to rise (ground bounce) and VDD to droop. This is an SI failure at the I/O.

4. **Inductive coupling (mutual inductance):**
   Adjacent wires carrying large, fast-switching currents can couple inductively.
   Important for power delivery nets and high-speed differential pairs.

5. **Impedance discontinuities:**
   Via stubs (unused portion of a through-hole via below a blind via breakout point)
   create resonance that attenuates specific frequencies — common cause of high-speed link failures.

---

### Q4. Explain DRC (Design Rule Check). What are the consequences of a DRC violation?

**Answer:**

**DRC** verifies that every polygon in the chip layout satisfies the foundry's
manufacturing rules. These rules define the minimum and maximum geometric constraints
that ensure the manufacturing process can reliably produce the intended structures.

**Common DRC rule types:**

| Rule Type | Example | Physical Reason |
|-----------|---------|-----------------|
| Minimum width | M1 width >= 0.04 um | Wire too narrow → breaks during etch |
| Minimum spacing | M1-M1 space >= 0.04 um | Wires too close → electrical short |
| Enclosure | M2 must enclose via by >= 0.02 um | Via not covered → contact resistance |
| Overlap | Gate must extend over active by >= 0.01 um | Short-channel effect at edge |
| Density | Metal fill required if density < 20% | CMP (polishing) uniformity |
| Antenna | Antenna ratio <= 400 | Gate oxide damage during fab |
| ESD | I/O pads must have ESD structures | Electrostatic discharge protection |
| LVP | Via array minimum 2x2 for reliability | Single via reliability |

**Consequences of a DRC violation:**

1. **Fabrication rejection:** The foundry runs DRC on submitted GDSII before creating masks.
   A file with DRC violations is rejected or placed on hold — delaying tape-out.

2. **Manufacturing defect:** A DRC violation that is not caught (either waived incorrectly
   or passed through an older PDK) results in a physical defect in the manufactured chip.
   Examples: shorted wires (metal spacing violation), open contacts (enclosure violation),
   damaged gate oxide (antenna violation).

3. **Yield impact:** Some DRC violations affect yield: too-narrow wires have higher
   probability of lithographic variation causing opens. Metal density violations cause
   CMP non-uniformity, leading to variable wire thicknesses and increased defect density.

**DRC waiver:** In rare cases, a DRC violation is intentionally accepted with written
justification (e.g., a specific via pattern that violates a new rule but is known to
be manufacturable from experience). Waivers require sign-off from the foundry. They
are never granted automatically and should be minimized.

---

## Tier 2 — Intermediate

### Q5. What is LVS and how does it differ from DRC?

**Answer:**

**LVS (Layout vs Schematic)** verifies that the physical layout is electrically equivalent
to the gate-level netlist (schematic). It answers: "Is what I drew what I intended to draw?"

**DRC vs LVS:**

| | DRC | LVS |
|-|-----|-----|
| What it checks | Geometric constraints (widths, spacing) | Electrical connectivity (netlist matches layout) |
| Input | GDSII only | GDSII + gate-level netlist |
| Failure indicates | Layout cannot be manufactured | Layout does not implement the intended circuit |
| Tool | Calibre DRC, Pegasus | Calibre LVS, Pegasus LVS |

**LVS flow:**

1. **Extraction:** Parse the GDSII and extract a netlist based on the electrical properties
   of each polygon (which polygons form transistors, which form interconnects, which form
   capacitors).

2. **Comparison:** Compare the extracted netlist to the reference netlist (from synthesis).
   Net-by-net, device-by-device.

3. **Error types:**
   - **Short:** Two nets that should be separate are connected (wires merged in layout).
   - **Open:** A net that should be connected has a break (missing via, broken wire).
   - **Parameter mismatch:** A transistor's width or length does not match the schematic.
   - **Extra device:** A transistor appears in the layout but not the schematic.
   - **Missing device:** A transistor is in the schematic but not in the layout.

**Why LVS can fail even after DRC passes:**

DRC only checks geometry. It is possible to:
- Route a wire that forms an unintended short (LVS open or short, but DRC clean).
- Omit a via connection (LVS open; no DRC rule is violated if the wire is present on both layers).
- Instantiate the wrong cell (electrically wrong, geometrically correct).

---

### Q6. What is cell-level floor planning and why does macro placement matter so much?

**Answer:**

**Macro placement** (hard block placement) is the arrangement of large blocks — SRAMs,
analog blocks, PLLs, I/O cells, IP blocks — in the die area before standard cell placement.
It is the most impactful decision in the entire physical design flow.

**Why it matters:**

1. **Routing channels:** Macros are opaque to the router (no routing through them). If
   macros are placed back-to-back without routing channels, signals have no path. At
   least 10-20 um of routing space around each macro side is needed.

2. **Timing:** A memory SRAM and the CPU core that accesses it should be adjacent.
   Every mm of wire between them adds ~1 ps/mm of delay and increases setup timing
   pressure.

3. **Power delivery:** Macros consume high current. Place macros close to C4 bumps that
   supply their VDD/VSS to minimize IR drop in the power grid.

4. **Congestion:** Macros near the die center create "routing congestion shadows" that
   extend to the die edges. Place macros near the edges where routing can escape to the
   periphery easily.

5. **Analog isolation:** Analog blocks (ADC, DAC, PLL) are sensitive to digital switching
   noise. Place them in a corner away from high-switching digital logic, with dedicated
   power domains and guard rings.

**Macro placement guidelines:**

- Place SRAMs with their access ports facing the logic that uses them.
- Avoid T-shaped and U-shaped boundaries around macros.
- Leave at least one routing channel through the center of the die.
- Check that each macro's port layers are accessible (not blocked by adjacent macros).
- Ensure the clock source can reach all macros without excessively long clock tree branches.

---

### Q7. Describe the global vs detail routing phases. What is routing congestion and how is it resolved?

**Answer:**

**Routing occurs in two phases:**

**Global routing:**
- Divides the die into a coarse grid of "global routing cells" (GRCs), typically 10-20 um each.
- Assigns each net a "global route" — a sequence of GRCs through which the net will pass.
- Estimates wire lengths and congestion without committing to specific tracks.
- Goal: minimize total wire length while respecting routing capacity limits per GRC.
- Output: a routing "plan" that detail routing will implement.

**Detail routing:**
- Assigns actual wire tracks, layers, and vias within each GRC.
- Must respect DRC rules for width, spacing, via enclosure.
- Resolves competing nets within the same GRC.
- Applies net-specific constraints (shielding, preferred layers, routing rules).
- Output: the actual routed layout (GDSII wires).

**Routing congestion:**
A region is congested when the number of nets that need to pass through it exceeds the
available routing tracks in that region.

```
Congestion ratio = Demand / Supply

Demand = number of wires trying to route through the GRC
Supply = number of available tracks in the GRC for each layer

Congestion > 1.0 = impossible to route without violating DRC
Congestion 0.8-1.0 = risky; detail router may fail
Congestion < 0.7 = comfortable
```

**Causes of congestion:**

1. **High-fanout nets:** A clock or control signal driving 10,000 loads needs routes
   to 10,000 destinations. If they all pass through the same GRC, congestion appears.
   Fix: early buffer insertion to distribute the fanout, or separate clock from data routes.

2. **Dense macro placement:** Two large macros placed too close leave a narrow corridor.
   All routes between them compete for limited tracks. Fix: increase spacing between macros.

3. **High logic density:** Too many standard cells in a small area → many short local
   wires + congested escape routes. Fix: reduce placement density in congested region
   (spread cells to adjacent lower-density areas).

4. **I/O escape:** All signals from a block must exit through a single corridor to reach
   the I/O pads. If the corridor is narrow, congestion results. Fix: redesign the
   floorplan to provide wider routing corridors.

**Resolution:**
- Re-floorplan to increase spacing between congested blocks.
- Reduce cell utilization in congested regions (eco-move cells out).
- Add additional buffer/inverter columns to distribute routes.
- Use higher metal layers (wider tracks, larger pitch) for longer, congestion-prone routes.
