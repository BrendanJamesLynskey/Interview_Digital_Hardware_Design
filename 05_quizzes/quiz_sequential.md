# Quiz: Sequential Logic

Assessment questions covering flip-flops, latches, counters, shift registers, and finite state machines.

**Instructions:** Select the single best answer for each question. Read all options before choosing. Detailed explanations follow each question to reinforce understanding of both correct and incorrect choices.

---

## Section 1 — Flip-Flops and Latches

---

### Question 1

**What is the fundamental difference between a latch and an edge-triggered flip-flop?**

- A) A latch is faster than a flip-flop because it has fewer transistors
- B) A latch is level-sensitive (transparent while enabled), whereas a flip-flop captures data only at a clock edge
- C) A latch can store multiple bits; a flip-flop stores only one bit
- D) A flip-flop requires an asynchronous reset; a latch does not

**Correct answer: B**

**Explanation:**

The defining distinction is the sensitivity window. A latch is transparent while its enable signal is active — changes on D propagate directly to Q during this window. An edge-triggered flip-flop samples D only at the active clock edge (rising or falling), holding Q steady at all other times.

This distinction has major timing implications: latches have a window of sensitivity that makes static timing analysis more complex (requiring time-borrowing analysis), while flip-flops have a precise capture moment defined by setup and hold times around the clock edge.

- **A** is wrong: while latches can be implemented with fewer transistors, speed is not the defining functional difference, and in modern CMOS processes, flip-flop timing is often more predictable.
- **C** is wrong: both latches and flip-flops store one bit by definition. Multi-bit storage is an array of individual elements.
- **D** is wrong: asynchronous reset is an optional feature that can be added to either latches or flip-flops — it is not a defining characteristic of either type.

---

### Question 2

**An SR latch built from NOR gates receives S=1 and R=1 simultaneously. What happens when both inputs return to 0?**

- A) The latch reliably resets to Q=0, R=1
- B) The latch reliably sets to Q=1, Q'=0
- C) The latch enters a metastable or indeterminate state because both NOR gates race to determine the final value
- D) The latch is immediately destroyed due to the illegal input combination

**Correct answer: C**

**Explanation:**

In a NOR-based SR latch, S=R=1 drives both Q and Q' to 0 simultaneously (violating the complementary invariant). When both inputs release together to 0, the two NOR gates enter a symmetric state where each gate tries to settle. The final state (Q=0 or Q=1) depends on which gate wins the race due to microscopic differences in transistor characteristics, noise, and temperature. This race condition can leave the latch in a metastable state for an unbounded (but exponentially decreasing probability) time.

- **A** and **B** are wrong: neither a reliable reset nor set is guaranteed. The outcome is non-deterministic and depends on physical device characteristics.
- **D** is wrong: S=R=1 does not physically damage the latch. It is a logically forbidden state (it produces incorrect output), but the latch continues to function — it simply enters an indeterminate state when the inputs are removed.

---

### Question 3

**A positive-edge-triggered D flip-flop has setup time tsu = 2 ns and hold time th = 1 ns. Data arrives at D at t = 8 ns. The rising clock edge occurs at t = 10 ns. Which condition is satisfied?**

- A) Both setup and hold times are violated
- B) Setup time is satisfied; hold time is violated
- C) Setup time is satisfied; hold time cannot be determined without knowing when data changes after the edge
- D) Setup time is violated; hold time is satisfied

**Correct answer: C**

**Explanation:**

Setup time check: data must be stable for tsu = 2 ns *before* the clock edge. Edge at 10 ns, so data must be stable by 10 − 2 = 8 ns. Data arrives at exactly 8 ns — setup time is satisfied (assuming arrival means the data has already settled stably).

Hold time check: data must remain stable for th = 1 ns *after* the clock edge — i.e., until t = 10 + 1 = 11 ns. The question states data *arrives* at 8 ns but does not state when data changes *after* the clock edge. Without this information, the hold time check cannot be completed.

- **A** is wrong: setup time is not violated given the 2 ns requirement and 2 ns available window.
- **B** is wrong: we cannot determine a hold violation without knowing the post-edge data departure time.
- **D** is wrong: the setup requirement is met — 2 ns of data stability before the edge is exactly satisfied.

---

### Question 4

**A D flip-flop's clock-to-Q delay is tCQ = 3 ns, the combinational logic delay between two registers is tlogic = 7 ns, and the destination register requires tsu = 2 ns setup time. What is the minimum clock period?**

- A) 7 ns
- B) 10 ns
- C) 12 ns
- D) 14 ns

**Correct answer: C**

**Explanation:**

The setup time constraint gives the minimum clock period:

```
T_period >= tCQ + tlogic + tsu
T_period >= 3 + 7 + 2
T_period >= 12 ns
```

The data launched by the source flip-flop must traverse the clock-to-Q delay, pass through combinational logic, and arrive at the destination register at least tsu before the next clock edge.

- **A (7 ns)** is just the combinational logic delay — it ignores tCQ and tsu.
- **B (10 ns)** = tCQ + tlogic, omitting the setup time requirement at the destination.
- **D (14 ns)** includes an arithmetic error — adding all three terms gives 12, not 14.

This is the fundamental setup-time path equation and appears in virtually every STA-related interview question.

---

### Question 5

**Which of the following describes metastability in a flip-flop?**

- A) A permanent failure mode that destroys the flip-flop
- B) A state where the flip-flop output settles to neither a valid HIGH nor LOW for a finite but probabilistically unbounded duration
- C) An output glitch lasting exactly one clock cycle, always resolved by the next edge
- D) A condition caused exclusively by insufficient supply voltage

**Correct answer: B**

**Explanation:**

Metastability occurs when a flip-flop's setup or hold time is violated — typically when an asynchronous signal is sampled near the clock edge. The flip-flop enters a linear (analog) region between 0 and 1 and resolves at an exponential rate. The probability of remaining metastable drops exponentially with time, but never reaches zero — it can persist arbitrarily long, making it impossible to guarantee resolution within one clock cycle.

- **A** is wrong: metastability is not a permanent physical failure. The flip-flop resolves eventually and continues operating normally — the concern is the non-deterministic resolution time.
- **C** is wrong: metastability does not resolve in exactly one clock cycle. The resolution time is exponentially distributed; a well-designed synchroniser adds extra cycles (latency) to allow the exponential decay to reduce the failure probability to acceptable levels.
- **D** is wrong: while low supply voltage worsens metastability resolution time (lower gain), metastability is fundamentally caused by sampling near the clock edge — it is a timing issue, not a voltage issue.

---

### Question 6

**A JK flip-flop has J=1 and K=1 at the rising clock edge. What is the next state of Q?**

- A) Q remains unchanged
- B) Q is set to 1
- C) Q is reset to 0
- D) Q toggles (Q_next = Q')

**Correct answer: D**

**Explanation:**

The JK flip-flop truth table:

| J | K | Q_next    |
|---|---|-----------|
| 0 | 0 | Q (hold)  |
| 0 | 1 | 0 (reset) |
| 1 | 0 | 1 (set)   |
| 1 | 1 | Q' (toggle) |

The J=K=1 condition resolves the undefined behaviour of the SR latch by specifying toggle. This is the key advantage of JK over SR: no forbidden state.

- **A** is the J=0, K=0 (hold) condition.
- **B** is the J=1, K=0 (set) condition.
- **C** is the J=0, K=1 (reset) condition.

JK flip-flops are commonly used in counter designs precisely because of the built-in toggle mode.

---

## Section 2 — Setup and Hold Time Analysis

---

### Question 7

**Clock skew between two flip-flops in the same clock domain causes what effect on setup and hold timing?**

- A) Positive skew (clock arrives later at destination) helps setup time and hurts hold time
- B) Positive skew (clock arrives later at destination) hurts setup time and helps hold time
- C) Clock skew only affects hold time; setup time is unaffected
- D) Clock skew only affects setup time; hold time is unaffected

**Correct answer: B**

**Explanation:**

Define positive skew as the destination flip-flop receiving the clock edge later than the source.

Setup equation: `T_period >= tCQ + tlogic + tsu - T_skew`
Hold equation: `tCQ + tlogic_min >= th + T_skew`

With positive skew (T_skew > 0):
- **Setup:** The capture window opens later (destination clock is delayed), reducing the effective time budget for data. Setup becomes harder to meet.
- **Hold:** The destination is less likely to capture stale data because it clocks later, giving the new data more time to propagate. Hold becomes easier.

Negative skew has the opposite effect: it helps setup by opening the capture window earlier, but worsens hold.

- **A** reverses the setup and hold effects of positive skew.
- **C** and **D** are wrong: skew affects both setup and hold; the correction term appears with opposite sign in each equation.

---

### Question 8

**Hold time violations cannot be fixed by reducing clock frequency. Why?**

- A) Because hold time violations are caused by the clock frequency being too low
- B) Because hold time violations occur within a single clock cycle — the data launched at one edge must not arrive too early at the destination capturing at the same edge
- C) Because hold time is only relevant to asynchronous interfaces, not synchronous designs
- D) Because hold time is a manufacturing defect and requires chip replacement

**Correct answer: B**

**Explanation:**

A hold time violation means data from the previous cycle arrives at the destination register so quickly (after the launch edge) that it corrupts the value being captured at that same clock edge — before the destination flip-flop has finished sampling the correct value. This is a same-cycle problem independent of clock period. Slowing the clock gives more time between *successive* clock edges, but does not change the relationship between the launch edge and the capture edge of the same cycle.

Hold violations are fixed by adding delay (buffers) on the data path to ensure data does not arrive too early.

- **A** is wrong: lower frequency makes the situation worse by making it even more obvious that the period is irrelevant — hold violations can occur at any frequency.
- **C** is wrong: hold time is critically important in synchronous designs, particularly for flip-flops in the same clock domain where data launched at one edge must not corrupt a same-cycle capture.
- **D** is wrong: hold violations are a design and implementation issue, typically introduced during place and route (especially for scan chains and clock gating cells), and are fixed through design modifications.

---

## Section 3 — Counters and Shift Registers

---

### Question 9

**A 4-bit binary ripple counter uses T flip-flops. What is the clock source for the third flip-flop (counting from Q0 as LSB)?**

- A) The main clock
- B) The output Q1
- C) The output Q2
- D) The carry-out of the counter

**Correct answer: B**

**Explanation:**

In a ripple counter, each flip-flop is clocked by the output of the preceding flip-flop (not the main system clock). The chain is:

- FF0: clocked by the main clock, output Q0 (toggles every clock)
- FF1: clocked by Q0, output Q1 (toggles every 2 clocks)
- FF2: clocked by Q1, output Q2 (toggles every 4 clocks)
- FF3: clocked by Q2, output Q3 (toggles every 8 clocks)

The "third flip-flop" is FF2 (index starts at 0), which is clocked by Q1.

- **A** is wrong: only FF0 is directly clocked by the main clock in a ripple counter. All others use a prior stage output.
- **C** is wrong: Q2 is the output of FF2 (the third flip-flop itself), not its clock input. It becomes the clock for the fourth flip-flop FF3.
- **D** is wrong: carry-out is a term for adder circuits. In a ripple counter, the cascading mechanism uses flip-flop outputs directly as clocks.

---

### Question 10

**What is the modulus (count sequence length) of a 4-bit Johnson counter (twisted ring counter)?**

- A) 4
- B) 8
- C) 16
- D) 32

**Correct answer: B**

**Explanation:**

A Johnson counter is a shift register with the complemented output of the last stage (Q') fed back to the input of the first stage. For an n-stage Johnson counter, the modulus is 2n — it generates 2n unique states before repeating. For n=4: modulus = 2 × 4 = **8**.

This contrasts with:
- A ring counter: n stages, modulus = n (only 1 bit HIGH at a time)
- A binary counter: n stages, modulus = 2^n

- **A (4)** is the modulus of a 4-stage ring counter, not a Johnson counter.
- **C (16)** is the modulus of a 4-bit binary counter (2^4 = 16).
- **D (32)** does not correspond to any standard 4-bit counter configuration.

Johnson counters are valued for producing glitch-free decoded outputs because adjacent states differ in exactly one bit.

---

### Question 11

**A Linear Feedback Shift Register (LFSR) with polynomial x^4 + x + 1 has initial state 1001. After how many clock cycles does it return to 1001 (before being reset)?**

- A) 4
- B) 8
- C) 15
- D) 16

**Correct answer: C**

**Explanation:**

The polynomial `x^4 + x + 1` is a primitive polynomial over GF(2), meaning the LFSR produces a maximal-length sequence of 2^n − 1 = 2^4 − 1 = **15** unique non-zero states before repeating. Starting from any non-zero state (here 1001), the LFSR will visit all 15 non-zero states exactly once before returning to the initial state.

- **A (4)** is just the register width — it has nothing to do with the sequence length.
- **B (8)** is a common distractor (2^(n-1)), but does not correspond to a maximal-length LFSR sequence.
- **D (16)** is 2^n — the full state space including the all-zeros state. The all-zeros state is a lock-up state for a standard XOR LFSR (it produces all-zeros indefinitely). The actual cycle length is 15, not 16.

---

### Question 12

**A parallel-load shift register has LOAD=0 (shift mode) and SI (serial in) = 1. On each clock edge, what happens?**

- A) The register is cleared to all zeros
- B) All bits are shifted one position toward the MSB and SI feeds into the LSB
- C) All bits are shifted one position toward the LSB and SI feeds into the MSB
- D) The register retains its current value without shifting

**Correct answer: B**

**Explanation:**

In a standard right-to-left (toward MSB) serial shift register with LOAD=0:
- Each D flip-flop in the chain receives the output of the flip-flop to its right (lower-order position)
- The serial input SI enters the least-significant position
- On each clock edge: Q[n] ← Q[n-1], Q[1] ← Q[0], Q[0] ← SI

The data shifts toward higher-significance positions (toward the MSB).

- **A** is wrong: clearing requires a reset signal, not a shift operation.
- **C** is wrong: shifting toward the LSB would discard the LSB on each cycle and feed SI into the MSB — this describes left-to-right shifting (division by 2 for unsigned values). Shifting toward the MSB is multiplication by 2.
- **D** is wrong: LOAD=0 enables shift mode; only LOAD=1 would load parallel data or hold, depending on design.

---

### Question 13

**A 3-bit binary synchronous counter uses D flip-flops. In a synchronous counter, which statement is correct?**

- A) Each flip-flop is clocked by the output of the previous flip-flop
- B) All flip-flops share the same clock signal; carry logic generates the D inputs
- C) The counter requires a ripple carry chain that introduces cumulative delay
- D) Synchronous counters cannot count past 2^n − 1 without external reset logic

**Correct answer: B**

**Explanation:**

In a synchronous counter, all flip-flops are clocked simultaneously by the same clock signal. Combinational logic (carry enables or look-ahead) computes the next state for each flip-flop in parallel. The count transitions happen simultaneously, eliminating the cumulative delay of ripple counters and avoiding the output glitches that ripple counters produce during transitions.

- **A** describes a ripple (asynchronous) counter, not a synchronous one.
- **C** is the key weakness of ripple counters — the cumulative delay is exactly what synchronous counters eliminate by using shared clocking with combinational next-state logic.
- **D** is wrong: this limit (2^n − 1 maximum count) applies to standard binary counters, but it is not a limitation unique to synchronous counters. Both synchronous and asynchronous counters share this range. Furthermore, synchronous counters can easily implement modulo-N counting for any N ≤ 2^n by decoding the terminal count and forcing a synchronous load or reset.

---

## Section 4 — Finite State Machines

---

### Question 14

**What is the key functional difference between a Moore FSM and a Mealy FSM?**

- A) Moore FSMs can only implement sequential circuits; Mealy FSMs can also implement combinational circuits
- B) In a Moore FSM, outputs depend only on the current state; in a Mealy FSM, outputs depend on both current state and current inputs
- C) Moore FSMs require more flip-flops than Mealy FSMs for the same function
- D) Mealy FSMs have synchronous outputs; Moore FSMs have asynchronous outputs

**Correct answer: B**

**Explanation:**

The classification is by output dependency:

- **Moore:** outputs are a function of state only (`output = f(state)`). Outputs change only when state changes — one clock cycle after the input changes.
- **Mealy:** outputs are a function of state and inputs (`output = g(state, input)`). Outputs can change immediately when inputs change, without waiting for a clock edge.

Practical implications: Mealy machines typically require fewer states (faster response, more compact); Moore machines produce glitch-free outputs aligned to clock edges (easier timing analysis).

- **A** is wrong: both types implement sequential logic. The distinction is about output formation, not the class of computable functions.
- **C** is wrong: Mealy FSMs often require *fewer* states than equivalent Moore FSMs because outputs can encode additional information through the input dependency.
- **D** is backwards: Moore FSM outputs are synchronous (registered state drives outputs). Mealy FSM outputs can be combinationally derived from inputs and are therefore more susceptible to glitches — they behave more "asynchronously" in character.

---

### Question 15

**Which state encoding style minimises the number of flip-flops in a large FSM with many states but produces the most complex next-state logic?**

- A) One-hot encoding
- B) Binary (thermometer) encoding
- C) Gray code encoding
- D) Johnson encoding

**Correct answer: B**

**Explanation:**

Binary encoding uses log2(N) flip-flops for N states — the absolute minimum. However, the next-state logic must decode arbitrary binary codes and produce arbitrary binary codes, resulting in complex combinational logic.

Trade-offs by encoding:

| Encoding  | Flip-flop count | Next-state logic complexity |
|-----------|-----------------|-----------------------------|
| Binary    | log2(N) — minimum | Maximum — arbitrary decode |
| Gray code | log2(N)         | Moderate — adjacent differ by 1 bit |
| One-hot   | N — maximum     | Minimum — each transition flips one FF |
| Johnson   | N/2             | Low — similar to one-hot in regularity |

- **A** is wrong: one-hot requires the maximum number of flip-flops (one per state), but produces the simplest next-state logic (each state's logic examines only its own bit and a few inputs).
- **C** is wrong: Gray code also uses log2(N) flip-flops (same count as binary) but with simpler next-state logic in linear state sequences.
- **D** is wrong: Johnson encoding is midway between binary and one-hot in both flip-flop count and logic complexity.

---

### Question 16

**A sequence detector FSM must detect the sequence "1011" in a serial input stream (overlapping detection allowed). How many states are required in the minimal Moore FSM?**

- A) 3
- B) 4
- C) 5
- D) 6

**Correct answer: C**

**Explanation:**

For overlapping detection of an n-bit sequence, the Moore FSM uses n+1 states representing "how many consecutive correct prefix bits have been received so far":

- S0: received 0 correct bits (initial/reset)
- S1: received "1" (matched first bit)
- S2: received "10" (matched first two bits)
- S3: received "101" (matched first three bits)
- S4: received "1011" (full match — output HIGH)

After detection in S4 with overlap, the FSM checks whether the tail of the detected sequence is also a valid prefix of the target (here, the last bit "1" is a valid prefix), so the FSM transitions to S1, not S0.

Total: **5 states**.

- **A (3)** and **B (4)** are insufficient to track all prefix lengths of a 4-bit pattern.
- **D (6)** adds an unnecessary extra state — the standard prefix-closure construction for overlapping detection requires exactly n+1 states for an n-bit pattern.

---

### Question 17

**In a synchronous FSM implemented in RTL, which coding style avoids unintentional latch inference?**

- A) Use `always @(*)` blocks and assign state outputs without an else clause
- B) Assign default values to all outputs at the top of combinational always blocks before the case statement
- C) Use blocking assignments inside clocked always blocks for state transitions
- D) Declare all output signals as registers to prevent latches

**Correct answer: B**

**Explanation:**

A latch is inferred when a combinational `always` block does not define an output for every possible path through the logic — the tool infers that the signal must hold its previous value (implementing storage). Assigning default values to all outputs at the very start of the combinational block guarantees every signal has a value regardless of which branch the case statement takes, preventing latch inference:

```verilog
always @(*) begin
    next_state = state;      // default: stay in current state
    output_y   = 1'b0;       // default: output is 0
    case (state)
        S_IDLE: if (start) next_state = S_RUN;
        S_RUN:  begin output_y = 1'b1; ... end
    endcase
end
```

- **A** is the cause of the problem: assigning outputs without an else clause (or without defaults) leaves some conditions unassigned, which forces latch inference.
- **C** is wrong: blocking assignments in clocked blocks affect registered (sequential) logic — this does not address combinational latch inference, which occurs in `always @(*)` blocks.
- **D** is wrong: declaring signals as `reg` in Verilog does not mean a physical register is inferred — it is a language qualifier for signals driven by always blocks. Latch vs register inference depends on the structure of the always block, not the signal type declaration.

---

### Question 18

**An LFSR is used for pseudo-random number generation. Which property makes the all-zeros state special in a standard XOR-feedback LFSR?**

- A) The all-zeros state produces the longest sub-sequence before returning
- B) The all-zeros state is a fixed point — the LFSR will stay in that state forever once reached
- C) The all-zeros state is equivalent to the reset state and transitions to all-ones on the next cycle
- D) The all-zeros state occurs exactly once per maximal-length sequence

**Correct answer: B**

**Explanation:**

In a standard XOR-feedback LFSR, the feedback is the XOR of selected taps. When the register holds all zeros, every tap provides 0, so the XOR feedback is 0, and shifting 0 into the register leaves it all-zeros again. This is a fixed point (lock-up state) — the LFSR cannot escape it. For this reason, maximal-length LFSRs have a cycle length of 2^n − 1 (all non-zero states) rather than 2^n.

The fix for applications requiring all-zeros in the sequence is to use XNOR feedback (which has an all-ones lock-up state instead) or to add special-case logic that detects the all-zeros state and forces a non-zero state.

- **A** is wrong: the all-zeros state is not part of the main sequence at all — it is a separate fixed point.
- **C** is wrong: the all-zeros state does not transition to all-ones; it transitions back to all-zeros.
- **D** is wrong: the all-zeros state never appears in the maximal-length sequence — it is excluded entirely.

---

### Question 19

**A Gray code counter is preferred over a binary counter when crossing a binary value across a clock domain boundary. Why?**

- A) Gray code counters are faster than binary counters
- B) Gray code transitions between adjacent values differ in exactly one bit, minimising the window during which a sampled value could be incorrect
- C) Gray code counters use fewer flip-flops than binary counters
- D) Gray code counters never require synchronisers

**Correct answer: B**

**Explanation:**

When a multi-bit counter value is sampled asynchronously (in clock domain crossing scenarios such as FIFO pointers), binary values are problematic: a transition from 0111 to 1000 flips all four bits simultaneously. A sampling flip-flop in the destination domain might capture some bits in the old state and some in the new state, yielding a completely invalid intermediate value (e.g., 1111 or 0000 — neither the correct old nor new value).

Gray code ensures that any transition between adjacent counts changes exactly one bit. Even if a destination flip-flop samples the pointer at the wrong moment, it captures either the old value or the new value — both of which are valid pointer positions.

- **A** is wrong: Gray code counters are not inherently faster. Converting between Gray and binary adds combinational delay.
- **C** is wrong: both use log2(N) flip-flops for N states.
- **D** is wrong: synchronisers (at least one flip-flop stage in the destination domain) are still required even with Gray code. Gray code reduces the probability of sampling a mid-transition value but does not eliminate the need to synchronise the individual bit signals.

---

### Question 20

**A synchronous reset D flip-flop differs from an asynchronous reset D flip-flop in which way?**

- A) A synchronous reset only resets the flip-flop when the reset signal is asserted at the active clock edge; an asynchronous reset overrides the clock and forces Q=0 immediately
- B) A synchronous reset has a shorter reset assertion time than an asynchronous reset
- C) Asynchronous resets are preferred in all modern ASIC designs because they save area
- D) Synchronous resets require a separate reset clock domain

**Correct answer: A**

**Explanation:**

- **Synchronous reset:** The reset input is sampled at the clock edge. The flip-flop resets only when reset is asserted AND the clock edge occurs. Implemented as: `if (rst) Q <= 0; else Q <= D;` inside a clocked always block.
- **Asynchronous reset:** Reset is listed in the sensitivity list of the always block. When asserted, it immediately forces Q=0 regardless of the clock. Implemented as: `always @(posedge clk or posedge rst)`.

Trade-offs: Synchronous reset ensures the design is always clock-driven (glitch-free, but requires a clock to reset). Asynchronous reset is useful for bringing up hardware before the clock is stable, but requires synchronous deassertion to avoid metastability during the reset-release window.

- **B** is wrong: reset assertion timing is not a defining functional difference. Synchronous reset asserting time is bounded by setup time; asynchronous has no clock dependency.
- **C** is wrong: neither type is universally preferred. Asynchronous resets save area on some library cells but introduce the need for reset synchronisers. The choice depends on the design methodology and requirements.
- **D** is wrong: synchronous resets use the design's own clock domain — they do not require a separate clock domain.

---

*End of Quiz: Sequential Logic*

**Score interpretation:**

| Score | Readiness level |
|-------|----------------|
| 18–20 | Strong sequential design understanding — ready for CDC and advanced FSM implementation questions |
| 14–17 | Good foundation — revisit metastability analysis, hold time equations, and LFSR properties |
| 10–13 | Review flip-flop timing, FSM state encoding trade-offs, and synchronous vs asynchronous design discipline |
| Below 10 | Work through the topic files in `02_sequential_logic/` before retaking this quiz |
