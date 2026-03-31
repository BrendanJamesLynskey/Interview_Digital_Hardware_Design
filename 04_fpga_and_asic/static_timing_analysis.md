# Static Timing Analysis

## Overview

Static Timing Analysis (STA) is the primary method of verifying that a digital circuit
meets its timing requirements without running simulation. STA calculates worst-case signal
propagation delays through every timing path in the design and checks each path against
its constraint. STA expertise is one of the most valued skills in physical design and
RTL-to-GDSII implementation engineering.

---

## Concept Reference

### Timing Path Structure

Every STA path has four components:
```
[Launch Clock Edge] --> [Clock Network to Source FF] --> [Combinational Logic] --> [Data Input of Dest FF]
                                                                                   |
[Capture Clock Edge] -----------------------------> [Clock Network to Dest FF] ---+
```

**Path types:**
- **Register-to-register (Reg2Reg):** Most common. Carries through combinational logic between two FFs.
- **Input-to-register (In2Reg):** From I/O pad to first internal FF.
- **Register-to-output (Reg2Out):** From last internal FF to I/O pad.
- **Input-to-output (In2Out):** Purely combinational path through the design.

### Setup Timing Equation

```
Data arrival time:
  AT_data = T_launch + T_clk_source + T_cq + T_comb

Data required time (setup):
  RT_setup = T_capture + T_clk_dest - T_su

Setup slack:
  S_setup = RT_setup - AT_data
          = (T_capture - T_launch) + (T_clk_dest - T_clk_source) - T_su - T_cq - T_comb
          = T_period + T_skew - T_su - T_cq - T_comb

For positive slack (no setup violation):
  T_period >= T_cq + T_comb + T_su - T_skew
```

### Hold Timing Equation

```
Data arrival time (same as setup):
  AT_data = T_launch + T_clk_source + T_cq + T_comb_min

Data required time (hold):
  RT_hold = T_capture + T_clk_dest + T_h
  (where T_capture = T_launch for same-edge hold check)

Hold slack:
  S_hold = AT_data - RT_hold
         = T_cq + T_comb_min - T_h - (T_clk_dest - T_clk_source)
         = T_cq + T_comb_min - T_h - T_skew

For positive slack (no hold violation):
  T_cq + T_comb_min >= T_h + T_skew
```

### Clock Uncertainty

STA tools apply **clock uncertainty** to conservatively account for:
- Jitter (cycle-to-cycle variation in clock edge timing).
- Skew residual (error in CTS balance).
- Margin for modeling inaccuracy.

```
Effective setup slack = T_period - T_cq - T_comb - T_su - T_skew - T_uncertainty
```

### CPPR (Clock Path Pessimism Removal)

When the launch and capture clocks share part of their physical path (e.g., same buffer
for several stages from the source), STA tools may apply pessimism twice to that shared
segment. CPPR identifies the common path and removes the double-counted derating.

Without CPPR: pessimistic (over-constrained), may flag false violations.
With CPPR: more accurate, closer to actual circuit behavior.

---

## Tier 1 — Fundamentals

### Q1. What is the critical path? How do you find it and what determines it?

**Answer:**

The **critical path** is the timing path with the least setup slack (often the path
with the most combinational logic delay). It determines the maximum operating frequency:

```
f_max = 1 / (T_cq + T_comb_critical + T_su + T_skew + T_uncertainty)
```

**How to find it:**
STA tools report paths sorted by slack (most negative first). The critical path is at
the top of the "setup report" sorted by worst slack.

```
PrimeTime report_timing output (example):
  Startpoint: FF_A (rising edge-triggered flip-flop clocked by clk)
  Endpoint:   FF_B (rising edge-triggered flip-flop clocked by clk)
  Path Group: clk
  Path Type:  max (setup)

  Point                          Incr    Path
  ----------------------------------------
  clock clk (rise edge)          0.00    0.00
  clock network delay (prop)     0.42    0.42   <- clock tree delay to FF_A
  FF_A/CK->Q                     0.18    0.60   <- clock-to-Q of FF_A
  U1/A (AND2X4)                  0.23    0.83   <- gate delay
  U2/A (OR3X2)                   0.31    1.14
  U3/A (MUX2X1)                  0.42    1.56
  FF_B/D                         0.00    1.56   <- data arrival time

  clock clk (rise edge)          2.00    2.00   <- next clock edge
  clock network delay (prop)     0.45    2.45   <- clock tree delay to FF_B
  clock uncertainty              -0.10   2.35
  FF_B/D (setup time)            -0.08   2.27   <- setup time subtracted

  data required time                     2.27
  data arrival time                     -1.56
  ----------------------------------------
  slack (MET)                            0.71   <- positive = no violation
```

**What determines the critical path:**
1. Gate delays (determined by cell drive strength, input slew, output load).
2. Wire delays (determined by wire length, capacitance, resistance — RC delay).
3. Number of logic stages (series cells on the path).
4. Fanout (high fanout = more load = more drive delay).
5. Cell sizing: under-driven cells have larger delays.

---

### Q2. A design fails setup timing by 200 ps. List five ways to fix it, ranked by risk and cost.

**Answer:**

| Fix | Mechanism | Risk/Cost |
|-----|-----------|-----------|
| 1. Reduce clock frequency | Larger T_period gives more slack | Low risk, but may not meet performance requirement |
| 2. Resize cells on critical path | Increase drive strength → lower delay | Low risk; may increase power/area |
| 3. Reroute critical nets | Shorter wire → less RC delay | Low risk; may not save 200 ps |
| 4. Pipeline the path | Add a register stage; split into two shorter paths | Medium: changes microarchitecture, adds latency |
| 5. Logic restructuring | Rewrite RTL to reduce logic depth | Higher risk: full synthesis/PnR iteration |

**Detailed explanations:**

**Option 2 (cell resizing):** If a 4-input OR gate on the critical path uses drive
strength X2 (small), replacing it with X4 or X8 reduces its delay. The STA tool can
automatically resize (using `size_cell` command in PrimeTime ECO flow). Watch: resizing
increases power and may cause congestion.

**Option 3 (rerouting):** If the critical net is routed through a congested region,
the router chose a long detour. Constraint the router to use a shorter route:
```
set_routing_rule <net_name> -layer 4 5 6 -prefer_short_route
```
Or move related cells closer together (floorplan ECO).

**Option 4 (pipelining):** Add a pipeline register in the RTL at the halfway point of
the critical path. This halves the combinational depth (from N to N/2 logic levels)
and roughly halves the delay. Latency increases by 1 cycle.

**Option 5 (logic restructuring):** Rebalance a wide adder tree, replace an N-cycle
sequential operation with combinational logic, or factor a compound boolean expression
into a shallower form. Requires a new synthesis + P&R iteration.

**One fix NOT listed:** Reducing setup time (T_su) — you cannot change the standard cell
library's setup requirement. However, replacing the endpoint FF with a different cell
(e.g., a faster flip-flop with smaller T_su) is a valid ECO if the library offers it.

---

### Q3. What is a false path? When should you use set_false_path?

**Answer:**

A **false path** is a timing path that exists in the netlist but is never exercised in
actual operation. STA would flag it as a violation, but since the path is never active,
the violation is not a real functional problem.

**Correct use cases for `set_false_path`:**

1. **Asynchronous clock domain crossings:**
   The path from a register in clock domain A to a register in clock domain B is handled
   by a synchronizer. STA cannot analyze this path meaningfully (it doesn't know the
   phase relationship between domains). Mark it as a false path.
   ```
   set_false_path -from [get_clocks clk_A] -to [get_clocks clk_B]
   ```

2. **Reset path from an asynchronous reset:**
   An async reset path does not have a meaningful setup/hold constraint in the traditional
   sense. STA analysis of the reset deassert path across a synchronizer may produce
   spurious violations.

3. **Test logic paths (scan mode):**
   The scan shift path (SI → FF → SO in scan mode) is not exercised in functional mode.
   The functional path through the same FF is a separate path:
   ```
   set_false_path -through [get_pins */SE]
   ```

4. **Muxed paths that are never active simultaneously:**
   If a MUX selects between two data sources and only one is ever active at a time,
   the other source's path is a false path.

**When NOT to use `set_false_path`:**

- To hide a real timing violation (the path IS exercised but fails).
- On CDC paths that are NOT properly synchronized (they are not false — they are real violations).
- On paths that you simply don't understand — understand the path before declaring it false.

**Incorrect application creates real silicon bugs:**
A false path constraint tells the tool "this path never matters." The tool then:
1. Stops optimizing that path (saves runtime).
2. May allow the router to use a slow, long route for that net.
3. May size cells on that path for minimum area.

If the path IS exercised in the actual circuit (the false path was wrong), the circuit fails.

---

## Tier 2 — Intermediate

### Q4. What is a multicycle path? Give an example and show the SDC constraint.

**Answer:**

A **multicycle path** is a timing path where data is allowed to take more than one clock
cycle to propagate from source FF to destination FF. This is legitimate when the destination
FF is programmed to sample data only on every Nth clock edge.

**Example — FIR filter with pipeline stall:**
A 32-tap FIR filter uses 32 multiplications. In a resource-shared implementation, one
multiplier runs for 32 cycles, accumulating results. The final output register is only
written every 32nd cycle. The path from the multiplier to the output register is a
32-cycle multicycle path.

**SDC constraint:**
```
# Setup: the path has 4 cycles to meet timing (instead of 1)
set_multicycle_path 4 -setup -from [get_cells fir_mult] -to [get_cells fir_accum]

# Hold: for N-cycle multicycle path, typically set hold to N-1 to match
set_multicycle_path 3 -hold  -from [get_cells fir_mult] -to [get_cells fir_accum]
```

**Why the hold multicycle constraint?**
By default, STA checks hold against the cycle BEFORE the setup capture edge (one period
before). For a 4-cycle setup path, the setup is checked at launch+4; the hold is checked
at launch+4 (same edge as setup). If you only set the setup multicycle to 4 without
setting hold, the hold is checked as if setup is at launch+1 (the original single-cycle
capture edge), which is incorrect — it forces an unnecessarily tight hold constraint
on the path.

Setting `-hold 3` tells the hold check to back off 3 cycles (to launch+1), which is the
correct corresponding hold constraint for a 4-cycle setup path.

**Timing diagram:**
```
CLK:   _|_|_|_|_|_|_|_|_
Data:  ===X=====================X==   (data changes only every 4 cycles)
FF_D:          ^               ^      (sampled at cycle 4, then cycle 8)

4-cycle multicycle: setup slack measured at cycle 4 (not cycle 1)
```

---

### Q5. Explain OCV, AOCV, and POCV. How do they affect timing margins?

**Answer:**

**OCV (On-Chip Variation):**
Even within a single chip, process parameters vary spatially across the die. Two nominally
identical cells placed at different locations will have slightly different delays. OCV
accounts for this by applying a derating factor to cell delays:

```
Derated delay = Nominal delay × (1 ± derating_factor)

For setup (worst-case data path, best-case clock path):
  data path delay   × (1 + 0.1)    <- add 10% to make data path slower
  clock path delay  × (1 - 0.1)    <- subtract 10% to make clock path faster (pessimistic)

This gives more setup slack consumption than the nominal analysis.
```

OCV is simple (fixed percentage) but overly pessimistic for paths that are spatially close —
two adjacent cells have high spatial correlation and rarely achieve maximum opposite derating.

**AOCV (Advanced OCV):**
Refines OCV by making the derating factor depend on:
1. **Path depth:** Long paths (many cells) have more averaging — statistical variation averages
   out. Short paths (few cells) can have extreme derating.
2. **Distance:** Cells close together on the die are highly correlated; cells far apart
   are less correlated.

AOCV tables are pre-characterized for the specific standard cell library and process.
Result: less pessimism than flat OCV, especially for long paths.

**POCV (Parametric OCV):**
Uses a statistical model of cell delay variation (Gaussian distribution with mean and sigma),
propagating the distribution through the path analytically:

```
Path delay ~ N(μ_total, σ_total)
where σ_total = sqrt(Σ σ_i²)   (sum of cell variance, for independent cells)

Timing check: mean + k*sigma <= T_period - T_su
(k is typically 3 to 4 for a 3-4 sigma target)
```

POCV is the most accurate and least pessimistic of the three. It requires the library to
be characterized with timing distributions, not just min/max values.

**Impact comparison:**

| Method | Pessimism | Accuracy | Runtime | Industry use |
|--------|-----------|---------|---------|-------------|
| Flat OCV | High | Low | Fast | Legacy designs, quick checks |
| AOCV | Medium | Medium | Medium | 28nm and above |
| POCV | Low | High | Slow | 16nm and below (FinFET) |

For advanced nodes (7nm, 5nm), POCV is mandatory — flat OCV would be so pessimistic that
timing closure would be nearly impossible despite the design being electrically correct.

---

### Q6. What is CPPR and why is it important?

**Answer:**

**CPPR (Clock Path Pessimism Removal)** corrects an inherent over-pessimism in OCV timing
analysis.

**The problem:**

When OCV is applied, the clock path to the source FF is derated (optimistically, so it
arrives early for setup), and the clock path to the destination FF is derated pessimistically
(arrives late). However, if both FFs share a common physical clock path for some portion
(e.g., same clock buffer driving both branches of the clock tree), that shared portion
is derated TWICE — once for the source branch and once for the destination branch.

This double-derating is physically impossible: the same buffer cannot simultaneously be
fast (for the source branch) and slow (for the destination branch). It is a modeling
artifact.

```
Clock source
     |
     v
  [Shared Buffer] -- same physical cell
     |         |
   [Source     [Dest
    Branch]     Branch]
     |              |
   FF_A           FF_B

OCV with pessimism: source branch fast + dest branch slow.
But the shared buffer is counted as fast AND slow simultaneously -- impossible.
CPPR removes the pessimism from the shared portion.
```

**CPPR calculation:**
```
CPPR_credit = (Shared path delay pessimism for source) + (Shared path delay pessimism for dest)

Corrected slack = Naive_slack + CPPR_credit
```

**Why it matters:**

Without CPPR, STA reports more negative slack (more timing violations) than actually exist.
Designers spend time fixing phantom violations. CPPR can recover 20-100 ps of apparent
slack on typical paths, which can be the difference between meeting timing and failing.

All production STA tools (PrimeTime, Tempus) apply CPPR by default when OCV is enabled.

---

## Tier 3 — Advanced

### Q7. Describe multi-voltage timing analysis. How do level shifters affect STA?

**Answer:**

Modern SoCs operate with multiple voltage domains. A high-performance block (CPU core)
may run at 1.0V while a low-power block runs at 0.6V. A display interface runs at 1.8V.
Each domain has its own standard cell library characterized at its operating voltage.

**Timing impact of voltage domains:**

- Higher voltage → faster cells → tighter hold (easier setup), more hold risk.
- Lower voltage → slower cells → tighter setup (easier hold), more setup risk.

STA must analyze each domain with its corresponding library corner.

**Level shifters:**

When a signal crosses from one voltage domain to another, a level shifter converts the
voltage level. Level shifters add delay:

```
Source domain (0.6V): FF_A drives output at 0.6V levels
                          |
                     [Level Shifter: 0.6V → 1.0V] -- extra delay: 0.5-2 ns
                          |
Destination domain (1.0V): FF_B samples input at 1.0V levels
```

**STA impact:**

1. The level shifter's timing model (in the Liberty file) must be included in the STA path.
2. The level shifter has its own setup and hold requirements.
3. If the level shifter is in an **always-on domain** (powered even in low-power modes),
   STA must consider what happens when the source domain is powered down — the level
   shifter must have an enable/isolate input that holds its output in a safe state.

**Isolation cells:**

When one domain can be powered down (power gating), signals from the powered-down domain
to the active domain must be isolated. An isolation cell (ISO cell) holds its output at
a known value when the enable signal indicates the source domain is off:

```
FF in powered-down domain --> [ISO cell] --> logic in active domain
                                  |
                            ISO_EN (from power controller)
                            ISO_EN=0: output = 0 (or 1, clamped)
                            ISO_EN=1: output follows input
```

STA must ensure that when ISO_EN transitions, it meets setup/hold requirements relative
to the clocks of both domains.

---

### Q8. How does STA handle gated clocks? What is the timing check for a clock gate enable?

**Answer:**

**Clock gating** uses an integrated clock gate (ICG) cell to disable the clock when logic
is idle. The ICG consists of a latch and an AND gate:

```
EN --> [D Latch, EN=CLK_bar] --> EN_latched --> [AND] --> CLK_gated
CLK --> [AND]
```

**STA checks for ICG enable:**

The enable signal (EN) must meet setup and hold times relative to the clock at the LATCH
input (not the FF). Because the latch is clocked on CLK_bar (low phase), the relevant
constraint is:

- **Setup:** EN must be stable before CLK falls (before the latch closes). This is checked
  as: EN must arrive at the latch before the falling edge of CLK minus the latch setup time.
  ```
  EN arrival time + t_su_latch <= T_period/2  (for 50% duty cycle clock)
  ```

- **Hold:** EN must remain stable after CLK rises (the latch has gone opaque).
  ```
  EN stable time >= falling_edge_of_CLK + t_h_latch
  ```

In PrimeTime, ICG cells have special timing arc models. The tool automatically checks
the enable path using the negative edge of CLK as the reference.

**Common mistake in STA:** Treating the enable path as a regular data path and checking
setup against the rising edge. The correct check is against the falling edge (or the
ICG model's defined reference edge). Most EDA tools handle this automatically if the
ICG cell is correctly modeled in the Liberty file with `clock_gating_integrated_cell`.

**Functional check:** STA also verifies that the ICG enable signal itself is not glitchy.
If EN is produced by combinational logic from another clock domain, it may be glitchy.
The ICG latch filters short glitches (glitches shorter than the clock LOW phase are suppressed),
but the EN source should still be registered in its source domain before driving the ICG.

---

### Q9. What is timing closure and what does a realistic closure methodology look like?

**Answer:**

**Timing closure** is the process of iterating through design and implementation changes
until all timing paths meet their constraints across all corners and modes.

**A realistic closure methodology:**

**Phase 1 — Pre-layout (synthesis):**
- Run synthesis at the target frequency with 10-20% margin (over-constrain).
- Identify the 100 worst paths; address structural issues in RTL.
- Check for logic depth issues: paths > 12-15 gate levels are candidates for pipelining.
- Ensure all CDC paths are properly constrained (false path or multicycle).
- Expected result: synthesis report shows positive slack at 10-20% over-constraint.

**Phase 2 — After placement:**
- Run global routing + post-placement STA with estimated parasitics.
- Fix top-10 violating paths via ECO (cell resize, buffer insertion, cell relocation).
- Address high-fanout nets (>1000 loads) — add manual net buffering.
- Expected result: setup violations < 500 ps in magnitude; no structural hold violations.

**Phase 3 — After clock tree synthesis (CTS):**
- CTS changes the effective skew; re-run full STA.
- Fix hold violations introduced by CTS (CTS tool does this automatically for most).
- Iterate: hold fixes add buffers that may affect routing congestion.
- Expected result: setup violations < 200 ps; hold clean.

**Phase 4 — After routing:**
- Extract actual parasitics (RC extraction: StarRC, Quantus).
- Run full multi-corner STA with extracted parasitics.
- Fix remaining violations: reroute nets, resize cells, timing ECO.
- Target: all paths meet timing at all corners. No violations remain.

**Phase 5 — Sign-off:**
- Final PrimeTime run with all extracted parasitics, all corners, CPPR, OCV/POCV.
- Address any remaining violations (typically < 10).
- Accept only positive slack at sign-off. Zero waivers for setup/hold violations.

**Common reasons for failing closure:**
- Synthesis under-constrained (too much slack at synthesis → logic merged, harder to meet post-layout).
- Excessive routing congestion (high utilization, unbalanced floorplan).
- High fanout unconstrained (fan-out of 10,000+ with no buffering constraints).
- No floorplan constraints (timing-critical modules scattered across the die).
