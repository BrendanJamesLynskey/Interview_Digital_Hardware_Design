# Flip-Flops and Latches

## Overview

Flip-flops and latches are the fundamental storage elements of digital hardware. Every
sequential circuit — from a simple counter to a billion-transistor processor — is built
from these primitives. Interviews at hardware companies test not just the truth tables but
the timing requirements, failure modes, and design discipline around these elements.

---

## Concept Reference

### Latch vs Flip-Flop

| Property         | Latch                          | Flip-Flop                      |
|------------------|-------------------------------|-------------------------------|
| Trigger          | Level-sensitive (enable high/low) | Edge-triggered (rising or falling) |
| Transparency     | Transparent while enabled      | Captures only at clock edge   |
| Timing analysis  | Difficult — window of sensitivity | Well-defined setup/hold around edge |
| Preferred in RTL | Avoid (unintended latches = bugs) | Yes — default storage element |
| Intentional uses | Clock gating cell, specific async | Standard registers           |

### SR Latch (NOR-based)

```
     +------[NOR]---+--- Q
S ---+              |
     |              |
R ---+------[NOR]---+--- Q_bar

Truth table:
S | R | Q_next | Q_bar_next | Notes
0 | 0 | Q      | Q_bar      | Hold state
0 | 1 | 0      | 1          | Reset
1 | 0 | 1      | 0          | Set
1 | 1 | 0      | 0          | FORBIDDEN: both outputs go 0
```

The forbidden state (S=R=1) causes metastability if both inputs are released simultaneously,
because both NOR gates race to determine the final state.

### D Latch (Gated SR)

```
Equations: Q_next = D when EN=1; Q_next = Q when EN=0
           (transparent when EN high)
```

### D Flip-Flop (Master-Slave)

The most common sequential element. Implemented as two D latches in series, clocked on
opposite phases:

```
       CLK         CLK_bar
        |               |
D -->[Master D Latch]-->[Slave D Latch]--> Q

On rising edge of CLK:
  CLK goes high:   Master latch goes opaque (captures D)
  CLK_bar goes low: Slave latch goes transparent (passes master output to Q)
```

Result: Q updates only at the rising clock edge, holds through the remainder of the cycle.

### JK Flip-Flop

Extends the SR flip-flop by defining behaviour for J=K=1 (toggle):

| J | K | Q_next | Notes |
|---|---|--------|-------|
| 0 | 0 | Q      | Hold  |
| 0 | 1 | 0      | Reset |
| 1 | 0 | 1      | Set   |
| 1 | 1 | ~Q     | Toggle|

### T Flip-Flop (Toggle)

Single input T. When T=1 at clock edge, output toggles. When T=0, holds:
```
Q_next = T XOR Q
```
Used in counters — each stage is a T flip-flop with T tied high.

### Timing Parameters

```
Setup time (t_su):  Minimum time D must be stable BEFORE the active clock edge.
Hold time (t_h):    Minimum time D must be stable AFTER the active clock edge.
Clock-to-Q (t_cq):  Time from clock edge to when Q reaches its new stable value.
Propagation delay:  t_cq (also called output delay)

Timing constraint for a register-to-register path:
  Setup: t_cq + t_comb <= T_clk - t_su - t_skew
  Hold:  t_cq + t_comb >= t_h + t_skew
```

### Metastability

When D changes within the setup-hold window, the flip-flop enters a metastable state —
an unstable equilibrium where the output is neither a valid 0 nor a valid 1. The output
eventually resolves, but the resolution time is unbounded (exponentially distributed):

```
P(metastability persists beyond time T) ≈ exp(-T / τ)

where τ is a technology-dependent constant (typically 20-100 ps for modern CMOS)
```

**Mean time between failures (MTBF) of a synchronizer:**
```
MTBF = exp(T_resolve / τ) / (f_clk * f_data * T_w)

where T_resolve = time available for resolution (typically T_clk - t_su - t_cq - t_logic)
      T_w       = width of the metastability window (~t_su + t_h)
```

### Asynchronous vs Synchronous Reset

**Asynchronous reset:** Takes effect immediately regardless of clock edge.
```verilog
always @(posedge clk or negedge rst_n)   // rst_n in sensitivity list
    if (!rst_n) Q <= 0;
    else        Q <= D;
```
Risk: if rst_n deasserts (goes high) close to a clock edge, recovery time violation
can cause metastability.

**Synchronous reset:** Takes effect only at the next clock edge.
```verilog
always @(posedge clk)                     // rst_n NOT in sensitivity list
    if (!rst_n) Q <= 0;
    else        Q <= D;
```
Cleaner timing (reset path is just another data path), but the design cannot reset
between clock edges (an issue if the clock is gated or stopped).

**Recovery time:** For async reset, the minimum time reset must be deasserted BEFORE
the active clock edge. Analogous to setup time.

**Removal time:** For async reset, the minimum time reset must remain asserted AFTER
the active clock edge. Analogous to hold time.

---

## Tier 1 — Fundamentals

### Q1. What is the difference between a latch and a flip-flop? Why do RTL coding guidelines discourage unintended latches?

**Answer:**

A latch is **level-sensitive**: its output follows the input whenever the enable signal
is active. A flip-flop is **edge-triggered**: it samples the input at a specific clock
transition and ignores input changes at all other times.

**Why unintended latches are dangerous in RTL:**

1. **Incomplete case statements:** If a `case` or `if` statement in an always block does
   not cover all input combinations and does not assign to all outputs, the synthesis
   tool infers a latch to "hold" the previous value. This often indicates a logic error.

2. **Timing closure difficulty:** Latches create **borrowing paths** — combinational logic
   can borrow time from the next phase. STA tools handle latches differently from
   flip-flops, and many teams lack expertise in latch timing.

3. **Hold time sensitivity:** Because a latch is transparent for half (or more) of the
   cycle, the hold constraint becomes cycle-dependent in a way that flip-flop designs do not.

4. **Simulation vs synthesis mismatch:** Simulation models of latches are sensitive to
   race conditions between enable and data that synthesis may handle differently.

**How to avoid unintended latches in Verilog/SystemVerilog:**
- Assign all outputs in every branch of `case` and `if/else`.
- Use `unique case` / `unique if` to catch unintended gaps.
- Use a `default` assignment at the top of the always block (so all signals get a
  default, and only overridden paths need explicit assignments).
- Use `always_comb` (SystemVerilog) which causes tools to warn if a latch is inferred.

---

### Q2. Derive the timing constraints for a register-to-register path. What happens if setup time is violated? What happens if hold time is violated?

**Answer:**

Consider two registers FF1 and FF2 with combinational logic between them, all in the same
clock domain (clock period T):

```
         CLK               CLK
          |                  |
D1 --> [FF1] --+--> [Comb Logic] --+--> [FF2] --> Q2
               |                   |
             t_cq               t_comb
```

**Setup constraint (maximum frequency):**
The data arriving at FF2's D input must be stable `t_su` before the clock edge:
```
t_cq(FF1) + t_comb(max) <= T - t_su(FF2) - t_skew
Rearranging: T >= t_cq + t_comb + t_su + t_skew
```
Minimum clock period is determined by the **critical path** (maximum t_comb).
Setup violation: FF2 sees a changing input during its setup window. The FF enters
metastability and may produce a wrong output. The circuit behaves incorrectly.
**Fix:** Reduce t_comb (pipeline, optimize logic), or increase T (lower clock frequency).

**Hold constraint (minimum path delay):**
Data from FF1 must not arrive at FF2 so fast that it corrupts the data FF2 just captured
from the *same* clock edge:
```
t_cq(FF1) + t_comb(min) >= t_h(FF2) + t_skew
```
Hold violation: FF2 sees a new input while it is still trying to store the previous one.
The result is **data corruption** — and unlike setup violations, hold violations cause
**permanent failure at any clock frequency**. Slowing the clock does not fix a hold
violation.
**Fix:** Insert intentional delay (buffer chains) on the fast path. STA tools flag hold
violations and EDA tools fix them with buffer insertion during sign-off.

**Common mistake:** Candidates say hold violations are fixed by slowing the clock. This
is wrong. Hold violations exist independent of T. Only adding path delay fixes them.

---

### Q3. What is metastability? How does a two-flop synchronizer mitigate it?

**Answer:**

**Metastability** occurs when a flip-flop's setup or hold time is violated, typically
when an asynchronous signal (from a different clock domain or an external source) is
sampled. The flip-flop enters an unstable equilibrium state — internal nodes at neither
a valid '0' nor a valid '1' voltage. The state eventually resolves to one or the other,
but the resolution time is statistically unbounded.

**Why it is unavoidable:** No matter how carefully you design your synchronizer, if two
truly independent clocks exist, there will be clock edges that arrive within the
setup-hold window of a signal transition. You cannot design away metastability;
you can only make the probability of failure small enough to be acceptable.

**Two-flop synchronizer:**
```verilog
always @(posedge clk_dst or negedge rst_n) begin
    if (!rst_n) begin
        ff1 <= 0;
        ff2 <= 0;
    end else begin
        ff1 <= async_in;   // First FF: may go metastable
        ff2 <= ff1;        // Second FF: samples ff1 after one full cycle for resolution
    end
end
// Use ff2 as the synchronized signal
```

**Why it works:** The first FF may go metastable, but it has an entire clock period
(minus setup time of FF2 and minus the combinational delay to FF2) to resolve before
FF2 samples it. This exponential decay in the probability of remaining metastable means
the probability of FF2 capturing a metastable value is extremely small.

**What it cannot do:** It cannot synchronize multi-bit buses (each bit resolves to an
independent value, so the bus can appear in a combination that never existed). For
multi-bit data, use a gray-coded counter, a handshake protocol, or an async FIFO.

---

### Q4. Compare synchronous and asynchronous reset. What are recovery time and removal time?

**Answer:**

**Asynchronous reset:**
- Deasserts reset independently of the clock.
- Guarantees all FFs reset even if the clock is not running.
- Must meet **recovery time** (like setup time): rst_n must go high at least t_recovery
  before the next rising clock edge, or the FF may not release from reset correctly.
- Must meet **removal time** (like hold time): rst_n must stay low at least t_removal
  after the rising clock edge.
- Risk: reset release can cause metastability if it violates recovery time.
- Best practice: Use an asynchronous assert / synchronous deassert:

```verilog
// Reset deassert synchronized to clock — avoids recovery time violations
always @(posedge clk or negedge rst_n_async) begin
    if (!rst_n_async) begin
        rst_sync1 <= 1'b0;
        rst_sync2 <= 1'b0;
    end else begin
        rst_sync1 <= 1'b1;
        rst_sync2 <= rst_sync1;
    end
end
// Use rst_sync2 as reset throughout the synchronous domain
```

**Synchronous reset:**
- Deasserts only at the clock edge — no recovery/removal time concerns.
- Simpler timing analysis (reset path is just another data path).
- Requires that the clock is running during reset.
- Adds logic (MUX) to every FF's data path, slightly increasing area.

**Industry practice:** Most SoC designs use asynchronous assert / synchronous deassert.
The async assert guarantees immediate reset (important for power-on); the synchronous
release prevents recovery time violations.

---

### Q5. What is the master-slave flip-flop and why does it solve the SR latch transparency problem?

**Answer:**

A D flip-flop built from two D latches in series:

```
D --> [Master Latch (EN=CLK)] --> M_out --> [Slave Latch (EN=CLK_bar)] --> Q
```

When CLK=0: Master is transparent (M_out follows D); Slave is opaque (Q holds).
When CLK=1: Master is opaque (M_out holds value captured at rising edge);
            Slave is transparent (Q follows M_out).

**Why this solves the problem:** The critical interval is the moment CLK transitions 0→1:
- At that instant, Master latches D and goes opaque (D can no longer change M_out).
- Simultaneously, Slave begins transmitting M_out to Q.
- Because Master is now opaque, M_out is stable, so Q transitions to a stable value.

This creates the edge-triggered behaviour: Q sees one specific value of D — whatever
D was just before the rising edge — and ignores all other changes.

**Practical flip-flop implementations:** Modern CMOS flip-flops do not use the literal
two-latch master-slave structure (it is slow). Instead, they use transmission gate
circuits that achieve the same edge-triggering with fewer transistors and lower delay.

---

## Tier 2 — Intermediate

### Q6. Design a 4-bit shift register with synchronous load and serial/parallel input select. Write the Verilog.

**Answer:**

```verilog
// 4-bit universal shift register
// mode[1:0]:
//   2'b00: hold (no operation)
//   2'b01: shift right, serial input = SI
//   2'b10: shift left, serial input = SI_left
//   2'b11: parallel load from D[3:0]

module shift_reg_4 (
    input  wire       clk,
    input  wire       rst_n,
    input  wire [1:0] mode,
    input  wire [3:0] D,        // parallel load data
    input  wire       SI,       // serial input (right shift: enters at MSB)
    input  wire       SI_left,  // serial input (left shift: enters at LSB)
    output reg  [3:0] Q
);
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            Q <= 4'b0000;
        end else begin
            case (mode)
                2'b00: Q <= Q;              // hold
                2'b01: Q <= {SI, Q[3:1]};   // shift right
                2'b10: Q <= {Q[2:0], SI_left}; // shift left
                2'b11: Q <= D;              // parallel load
                default: Q <= Q;
            endcase
        end
    end
endmodule
```

**Key points:**
- Right shift: MSB filled from serial input SI; data moves toward LSB.
- Left shift: LSB filled from SI_left; data moves toward MSB.
- Parallel load has highest priority (controlled by mode).
- The reset is asynchronous (rst_n in sensitivity list).

---

### Q7. A flip-flop has t_cq=200ps, t_su=100ps, t_h=50ps. The combinational logic between two FFs has a maximum delay of 1ns and minimum delay of 200ps. The clock has a period of 1.5ns and maximum skew of 100ps. Are there setup or hold violations?

**Answer:**

**Setup check:**
```
Requirement: t_cq + t_comb_max + t_su <= T - t_skew_worst
Note: worst-case skew for setup = destination clock arrives LATER = positive skew
  t_cq + t_comb_max + t_su = 200 + 1000 + 100 = 1300 ps
  T - t_skew = 1500 - 100 = 1400 ps
  1300 ps <= 1400 ps  => NO setup violation. Setup slack = 100 ps.
```

**Hold check:**
```
Requirement: t_cq + t_comb_min >= t_h + t_skew_worst
Note: worst-case skew for hold = source clock arrives LATER (destination clock earlier)
  t_cq + t_comb_min = 200 + 200 = 400 ps
  t_h + t_skew = 50 + 100 = 150 ps
  400 ps >= 150 ps  => NO hold violation. Hold slack = 250 ps.
```

Both constraints are satisfied. Maximum operating frequency given these delays:
```
T_min = t_cq + t_comb_max + t_su + t_skew = 200 + 1000 + 100 + 100 = 1400 ps
f_max = 1 / 1400 ps ≈ 714 MHz
```

---

### Q8. Explain clock-to-Q delay. How does it affect both setup and hold analysis?

**Answer:**

**Clock-to-Q delay (t_cq)** is the time from the active clock edge to when the FF output Q
reaches a stable valid logic level. It includes:
- Internal propagation through the flip-flop circuit.
- Drive time to charge/discharge the output wire and load.

Typical values: 100-300 ps in modern CMOS.

**Effect on setup time:**
t_cq reduces the time available for combinational logic between registers. The data
leaves FF1 at time t_cq after the clock edge and must arrive at FF2's D input at
time T - t_su (one period later, minus setup time). Available time for logic:
```
t_comb_available = T - t_su - t_cq - t_skew
```
Larger t_cq → less time for combinational logic → lower max clock frequency.

**Effect on hold time:**
The same t_cq acts as a buffer against hold violations. Data from FF1 cannot arrive
at FF2 before t_cq after the clock edge, giving hold slack of:
```
Hold slack = t_cq + t_comb_min - t_h - t_skew
```
Larger t_cq → more hold slack (beneficial). This is why hold violations are often
seen on paths with very short combinational delay (like a direct connection between
two FFs with no intervening logic — hold slack = t_cq - t_h - t_skew, which can
be negative if t_cq < t_h + t_skew).

---

### Q9. What is a JK flip-flop? Show how to build a T flip-flop and a D flip-flop from a JK.

**Answer:**

A JK flip-flop has two inputs J (Set-like) and K (Reset-like) plus the Toggle mode when
both are high. Characteristic equation: Q_next = J*Q' + K'*Q.

**T flip-flop from JK:** Connect J = K = T.
```
When T=0: J=0, K=0 => Q_next = Q (hold)
When T=1: J=1, K=1 => Q_next = Q' (toggle)
Q_next = T XOR Q  (T flip-flop equation)
```

**D flip-flop from JK:** Connect J = D, K = D'.
```
When D=0: J=0, K=1 => Q_next = 0 (reset)
When D=1: J=1, K=0 => Q_next = 1 (set)
Q_next = D (D flip-flop equation)
```
Requires a NOT gate to generate K from D.

**Why JK is rarely used in modern design:** Digital synthesis starts from behavioral RTL
and the tool selects the physical FF type from a standard cell library. All standard
cell libraries provide D flip-flops (with various combinations of set/reset, enable, scan).
JK and T flip-flops are only encountered in educational contexts and older discrete logic.

---

### Q10. What is a scan flip-flop and why is it used in ASIC design?

**Answer:**

A **scan flip-flop** (scan FF, or scan cell) is a D flip-flop with an additional
multiplexer on its input:

```
       SE (scan enable)
        |
D ---> [MUX] ---> [FF] ---> Q
SI --> [MUX]         |
(scan in)            +--> SO (scan out, connects to SI of next FF)
```

When SE=0 (functional mode): FF behaves as a normal D flip-flop.
When SE=1 (scan mode): FF forms part of a **scan chain** — a long shift register
threading through all the FFs on the chip.

**Purpose — Design for Testability (DFT):**
Without scan, the only way to test a flip-flop deep inside an IC is through a complex
sequence of functional operations. With scan:
1. Shift a test pattern into all FFs via the scan chain (scan shift mode, SE=1).
2. Apply one functional clock cycle (SE=0) to propagate values through combinational logic.
3. Shift out the results via the scan chain and compare to expected values.

This allows testing of 95-100% of all faults (stuck-at-0 and stuck-at-1 faults on nets)
using patterns automatically generated by ATPG (Automatic Test Pattern Generation) tools.

**Scan chain configuration:** FFs are chained together in a long shift register that
is accessible via dedicated scan_in and scan_out pins. Large chips use multiple scan
chains (100-1000 chains of 1000-10000 FFs each) to reduce test time.

**Area overhead:** Approximately 1 MUX per FF, typically 10-20% total area increase.

---

## Tier 3 — Advanced

### Q11. Derive the MTBF equation for a two-flop synchronizer. What design choices improve MTBF?

**Answer:**

**The metastability window:** The probability that an input transition occurs within the
setup-hold window of a flip-flop in any given clock cycle is:
```
P_meta_entry = f_data * T_w / f_clk

where T_w = t_su + t_h (setup + hold time, the vulnerability window)
      f_data = rate of input transitions (events per second)
      f_clk = destination clock frequency
```

**Resolution probability:** Given that the FF entered metastability, the probability that
it remains unresolved after time T_resolve follows an exponential decay:
```
P(unresolved | entered meta) = exp(-T_resolve / τ)

where τ = technology-dependent time constant (~20-100 ps for modern CMOS)
      T_resolve = T_clk - t_su(FF2) - t_cq(FF1) - t_prop_to_FF2
                  (time available between FF1's metastability and FF2's sample)
```

**MTBF:**
```
Failure rate = f_clk * f_data * T_w * exp(-T_resolve / τ)
MTBF = 1 / Failure rate = exp(T_resolve / τ) / (f_clk * f_data * T_w)
```

**Design choices to improve MTBF:**

1. **Increase T_resolve:** Add a third flip-flop to the synchronizer (3FF synchronizer).
   Each extra FF multiplies MTBF by exp(T_clk / τ) — typically 10^6 to 10^9 improvement
   per added stage. The cost is one additional cycle of latency.

2. **Faster technology:** Smaller τ means metastability resolves faster, exponentially
   improving MTBF for the same T_resolve.

3. **Reduce T_w:** Use FFs with small setup and hold times (optimized for synchronizers).
   Some cell libraries include "metastability-optimized" flip-flops.

4. **Reduce f_data:** Gray-code encoding of multi-bit counters means only one bit changes
   per clock edge, minimising input transitions.

5. **Use lower-frequency destination clock:** Larger T_clk gives more resolution time.
   However, this is usually not a practical design choice.

**Typical target:** MTBF > 10^8 years for mission-critical applications. With τ ≈ 50 ps
and T_resolve = 800 ps (two-stage synchronizer at 1 GHz), MTBF is already astronomically
large for most real signal rates.

---

### Q12. What is clock domain crossing (CDC) and what are the main techniques for safely handling CDC?

**Answer:**

**Clock domain crossing (CDC)** occurs whenever logic in one clock domain drives logic in
another domain with a different frequency, phase, or source. CDC is one of the most
common sources of silicon bugs, because:
- Simulation often uses ideal clocks with no phase difference, masking real issues.
- CDC bugs are intermittent (depend on exact clock phase relationship) — very hard to debug.

**Techniques:**

| Scenario | Technique | Notes |
|----------|-----------|-------|
| Single-bit control signal | 2FF or 3FF synchronizer | Simple, adds 2-3 cycles latency |
| Multi-bit data, infrequent changes | Handshake with synchronizers | Request/Acknowledge across domains |
| Multi-bit data, continuous stream | Asynchronous FIFO | Gray-coded read/write pointers |
| Binary counter crossing | Gray-code counter | Only 1 bit changes per cycle |
| One-shot pulse | Pulse synchronizer | Stretch pulse to be wide enough, then re-edge-detect |

**Asynchronous FIFO principle:**
Write pointer (in write domain) and read pointer (in read domain) are maintained as
gray-coded counters. Gray-coded pointers are synchronized across domains — because
only one bit changes per increment, the synchronized version is always either the
current or previous valid pointer value (never an invalid intermediate).

**CDC analysis in EDA tools:** Synopsys SpyGlass CDC, Cadence JasperGold CDC, and
Mentor Questa CDC automatically detect signals that cross clock domains and flag:
- Unsynchronized CDC paths (missing synchronizer).
- Reconvergent paths (multiple bits from a CDC that are later compared).
- Glitchy signals (combinational logic output crossing domains — must be registered first).

---

### Q13. Explain recovery time and removal time for asynchronous reset. How does violating each cause circuit failure?

**Answer:**

Asynchronous reset flip-flops have two timing constraints associated with the reset signal
itself (analogous to setup and hold for the data path):

**Recovery time (t_recovery):**
The minimum time that rst_n must be deasserted (go high) BEFORE the active clock edge.
Analogous to setup time: the clock edge "samples" the end of the reset signal.

```
If rst_n goes high less than t_recovery before CLK's rising edge:
  The FF may not exit reset correctly.
  It may remain in reset for an additional cycle, or worse, enter a metastable state
  where Q is indeterminate (neither the reset value nor the D input value).
```

**Removal time (t_removal):**
The minimum time that rst_n must remain asserted (stay low) AFTER the active clock edge.
Analogous to hold time: if reset is removed too quickly after the clock edge, the FF
may have already begun to load D before reset fully asserted.

```
If rst_n goes low less than t_removal after CLK's rising edge:
  The FF may not properly enter the reset state.
  A glitch can occur where Q briefly shows D before resetting.
```

**Why asynchronous assert / synchronous deassert is best practice:**
- Assertion (rst_n going low) happens asynchronously — this is fine because the reset
  state is known (Q=0) regardless of when it occurs.
- Deassertion (rst_n going high) is passed through a 2FF synchronizer to the clock
  domain, ensuring rst_n_synced meets recovery time by construction.

This pattern is also called "reset synchronizer" and is standard in all professional
SoC designs.

---

### Q14. What is a gated latch (latch-based clock gating)? Why is it preferred over mux-based clock gating?

**Answer:**

**Mux-based clock gating (naive, incorrect approach):**
```
               EN
                |
CLK --[AND]--[MUX] --> CLK_gated
```
Problem: The AND gate introduces a combinational path on the clock net. If EN changes
while CLK is high, CLK_gated can produce a **glitch** — a short spurious pulse. Glitches
on clock nets cause FFs to capture incorrect data.

**Latch-based clock gating (correct approach):**
```
EN ---> [D Latch, EN=CLK_bar] --> EN_latched --> [AND with CLK] --> CLK_gated
```
The enable signal passes through a latch clocked on the LOW phase of CLK. This means
EN_latched can only change when CLK is low. By the time CLK goes high, EN_latched is
stable. The AND gate cannot produce a glitch because EN_latched is guaranteed stable
during the entire high phase of CLK.

```
Timing diagram:
CLK:        _____|-----|_____|-----|_____
EN:         _____|---|________________     (EN asserted, could glitch if used directly)
EN_latched: ___________________________|-- (only changes when CLK is low)
CLK_gated:  _______________|-----|_____    (clean gate; no glitch)
```

**Integrated clock gating cell (ICG):** Standard cell libraries provide a pre-characterized
latch-based gate clock cell called an ICG (Integrated Clock Gate). Using ICG cells:
- The latch and AND gate are combined in one cell with known timing.
- STA tools know the ICG timing model and correctly check setup/hold for EN.
- Power analysis tools correctly count gated clock switching.
- Avoids manual instantiation errors.

**Dynamic power saving:** Clock gating can save 20-60% of total chip power by preventing
unnecessary FF toggling when the function is idle.

---

### Q15. How does hold time violation behave differently from setup time violation as clock frequency changes?

**Answer:**

**Setup time violation:**
```
Condition: t_cq + t_comb_max + t_su > T (period too short)
Fix: Increase T (reduce frequency)
```
As clock frequency decreases, T increases, and setup slack increases. At some frequency,
the setup violation disappears. Setup violations are frequency-dependent.

**Hold time violation:**
```
Condition: t_cq + t_comb_min < t_h + t_skew
```
Notice that T (period) does not appear in the hold constraint. Hold violations are
**independent of clock frequency**. They occur because data arrives too quickly at the
destination FF and overwrites the newly captured value before the FF has properly stored it.

**Why frequency reduction does not help hold:**
The setup check measures data arrival at the NEXT clock edge (one period away).
The hold check measures data arrival at the SAME clock edge (immediate). Making the
period longer delays the next edge but does not affect the current edge.

**Practical consequence:**
- A chip that fails due to a hold violation will fail at ALL clock frequencies.
- Hold violations are often discovered during silicon bring-up when the chip works at
  low frequency (during setup-limited testing) but never works — because the hold
  violation is always present.
- EDA tools MUST fix all hold violations before tape-out, typically by inserting buffers
  or delay cells on the offending paths.

**Special case — hold violations on CDC paths:**
When a signal crosses from a fast clock domain to a slow clock domain, if both FFs
see the same physical clock edge (due to clock harmonics), a hold violation can occur
even on an "asynchronous" path. This is called a **pseudo-static** or **synchronous CDC**
violation and requires careful analysis.
