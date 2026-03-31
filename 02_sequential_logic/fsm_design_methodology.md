# FSM Design Methodology

## Overview

Finite state machines (FSMs) are the backbone of control logic in digital hardware.
Every protocol controller, handshake unit, and sequencer is an FSM. Interviewers
test not just the ability to draw a state diagram, but the discipline of translating
it correctly to RTL, choosing encoding strategies, avoiding unsafe states, and
understanding the timing implications of Moore vs Mealy outputs.

---

## Concept Reference

### Moore vs Mealy

| Property            | Moore FSM                     | Mealy FSM                     |
|---------------------|------------------------------|------------------------------|
| Output depends on   | State only                   | State AND current input       |
| Output timing       | Registered (stable)          | Combinational (can glitch)    |
| States required     | Typically more               | Typically fewer               |
| Latency             | One extra cycle (output lags input by 1) | Immediate response    |
| RTL structure       | Output assigned outside case  | Output assigned inside case   |

### State Encoding Strategies

| Encoding | FFs needed | Decoder complexity | Speed | Area (small FSM) |
|----------|-----------|-------------------|-------|-----------------|
| Binary   | ceil(log2(N)) | Full decoder    | Moderate | Smallest FF count |
| One-hot  | N          | Minimal (1 FF per state) | Fast | Smallest combo delay |
| Gray code | ceil(log2(N)) | Moderate      | Moderate | Similar to binary |
| Output encoding | N | None (output = state) | Fast | Good for Moore |

**One-hot vs binary trade-off:** One-hot uses more FFs but the next-state logic is
simpler (each next-state bit is an OR of input conditions from predecessor states).
For FPGAs (abundant FFs, limited LUT inputs) one-hot is often preferred. For ASICs,
binary encoding saves area.

### Three-Block RTL Template

The canonical RTL structure for a synchronous FSM:

```verilog
// Block 1: State register (sequential)
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) state <= STATE_IDLE;
    else        state <= next_state;
end

// Block 2: Next-state logic (combinational)
always @(*) begin
    next_state = state;   // default: hold state
    case (state)
        STATE_IDLE: if (start) next_state = STATE_A;
        STATE_A:    if (done)  next_state = STATE_IDLE;
        ...
    endcase
end

// Block 3: Output logic (combinational for Mealy; can be sequential for Moore)
always @(*) begin
    output_x = 1'b0;    // default outputs
    case (state)
        STATE_A: output_x = some_input;  // Mealy: depends on input
        ...
    endcase
end
```

### Safe FSM Design

An N-state FSM encoded in M bits (M > ceil(log2(N))) has 2^M - N unused states.
If the FSM enters an unused state (due to power-up, SEU, or a bug), it must be able
to recover. Strategies:

1. **Explicit default transition:** Add `default: next_state = STATE_IDLE;` in the
   case statement to handle all unused states.
2. **One-hot with binary encoding fallback:** Tool synthesis option.
3. **Hamming SEC/DED encoding:** Adds parity bits to detect and correct single-bit errors.
4. **Assertion-based monitoring:** An SVA property asserts that the state is always one
   of the valid encodings.

---

## Tier 1 — Fundamentals

### Q1. What is the difference between a Moore FSM and a Mealy FSM? When would you choose one over the other?

**Answer:**

**Moore FSM:** Outputs are a function of the current state only. Outputs are stable for
the entire clock period (assuming the state register is synchronous). One extra cycle
of latency: a new input first changes the state, then the next cycle's state produces
the new output.

```
Input -> [Next-State Logic] -> [State Register] -> [Output Logic] -> Output
               ^                      |
               |______________________|
```

**Mealy FSM:** Outputs are a function of both the current state and the current inputs.
Outputs can respond immediately to input changes within the same clock cycle. Fewer
states are needed (no dedicated "output state"). Risk: if inputs are glitchy, outputs
are glitchy too.

**When to choose Moore:**
- Output drives another synchronous register — the one-cycle delay is acceptable.
- Registered (glitch-free) outputs are required.
- Simplicity of verification matters: outputs are a function of state only, easy to
  check in simulation.
- FPGA designs with abundant FFs: extra states cost little.

**When to choose Mealy:**
- Minimum latency is required (one fewer cycle between input and output).
- Fewer states reduces encoding area (ASIC, constrained FFs).
- The output is only used for one clock cycle and doesn't need to be stored.

**Practical advice for interviews:** When asked to design an FSM for a specific protocol,
start by asking whether the output must be registered. If yes, use Moore or add a
registered output stage to a Mealy. Most industry designs use Moore for outputs that
drive logic across CDC boundaries or long timing paths.

---

### Q2. Draw the state diagram and write the Verilog for a simple traffic light controller (Red-Green-Yellow cycle with a 3-cycle timer each).

**Answer:**

**State diagram:**
```
     +--(3 cycles)-->GREEN--(3 cycles)-->YELLOW--(3 cycles)--+
     |                                                        |
     +<------------------RED<---------------------------------+
```

**Moore FSM — outputs determined by state:**
```verilog
module traffic_light (
    input  wire       clk, rst_n,
    output reg        red, green, yellow
);
    typedef enum logic [1:0] {
        S_RED    = 2'b00,
        S_GREEN  = 2'b01,
        S_YELLOW = 2'b10
    } state_t;

    state_t state, next_state;
    reg [1:0] timer;  // 2-bit counter for 3-cycle hold

    // Block 1: State register
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            state <= S_RED;
            timer <= 2'd0;
        end else begin
            if (timer == 2'd2) begin
                state <= next_state;
                timer <= 2'd0;
            end else begin
                timer <= timer + 1;
            end
        end
    end

    // Block 2: Next state (transitions after timer expires)
    always @(*) begin
        case (state)
            S_RED:    next_state = S_GREEN;
            S_GREEN:  next_state = S_YELLOW;
            S_YELLOW: next_state = S_RED;
            default:  next_state = S_RED;
        endcase
    end

    // Block 3: Moore outputs
    always @(*) begin
        red    = (state == S_RED);
        green  = (state == S_GREEN);
        yellow = (state == S_YELLOW);
    end
endmodule
```

---

### Q3. What is a registered output FSM? When is it used and how does it differ from a purely combinational output FSM?

**Answer:**

A **registered output FSM** adds a pipeline register between the output logic and the
actual output pins:

```
State Reg --> [Combinational Output Logic] --> [Output Register] --> Output
```

Alternatively (and equivalently for Moore), the output is computed in the next-state
always block and registered along with the state:

```verilog
// Registered Moore output: output is the state itself (output encoding)
// Or explicitly:
always @(posedge clk) begin
    if (!rst_n) out <= 1'b0;
    else        out <= (next_state == TARGET_STATE);
end
```

**Benefits:**
1. Output is glitch-free (registered, not combinational).
2. Output has defined setup/hold timing relative to the clock.
3. Removes the output logic from the critical path (output register setup time is the
   only constraint on the output path).

**Cost:**
1. One extra cycle of latency between state transition and visible output.
2. Extra flip-flops.

**When required:**
- Output drives a clock enable, clock gate, or scan enable (must be glitch-free).
- Output crosses to another clock domain (synchronizer at destination assumes stable signal).
- Output drives a bidirectional bus (bus contention risk with glitches).

---

### Q4. Explain state minimization. What is the implication table method?

**Answer:**

**State minimization** reduces the number of states in an FSM to the minimum needed
to implement the same input/output behavior. Fewer states → smaller state encoding →
less logic.

**Implication table method (Paull-Unger algorithm):**

Two states S_i and S_j are **equivalent** if, for every possible input:
1. They produce the same output.
2. Their next states are either the same state or a pair of already-equivalent states.

**Algorithm:**
1. Create a triangular table with all pairs (S_i, S_j).
2. Mark pairs with different outputs as **incompatible** (X).
3. For each remaining pair (S_i, S_j), list the pairs that must be equivalent for (S_i, S_j) to be equivalent.
4. Iterate: if any listed pair is marked X, mark the current pair X.
5. Repeat until no new markings.
6. Unmarked pairs are equivalent — merge them.

**Example (4-state Moore FSM):**

| State | Input=0: Next/Out | Input=1: Next/Out |
|-------|-------------------|-------------------|
| A     | B / 0             | C / 0             |
| B     | A / 0             | D / 0             |
| C     | D / 0             | A / 0             |
| D     | C / 0             | B / 0             |

All states produce output 0 for all inputs. Check pairs:
- (A,B): next states (B,A) and (C,D). Need (B,A) equiv and (C,D) equiv.
- (A,C): next states (B,D) and (C,A). Need (B,D) and (C,A) equiv.
- (A,D): next states (B,C) and (C,B). Need (B,C) equiv.
- (B,C): next states (A,D) and (D,A). Need (A,D) equiv.
- (B,D): next states (A,C) and (D,B) = (A,C) and (B,D). Circular — tentatively equivalent.
- (C,D): next states (D,C) = (C,D) and (A,B). Need (A,B) equiv.

This FSM (if analyzed correctly) may reduce to 2 states. The implication table is
the systematic way to find this. In practice, synthesis tools run state minimization
automatically.

---

## Tier 2 — Intermediate

### Q5. Design a vending machine controller FSM. The machine accepts nickels (5c) and dimes (10c), dispenses a 15c item, and gives change if overpaid.

**Answer:**

States represent accumulated credit in cents: 0, 5, 10, 15+ (dispense).
Inputs: N (nickel inserted), D (dime inserted). Outputs: DISPENSE, CHANGE.

**State diagram:**
```
S0 (0c): N -> S5; D -> S10
S5 (5c): N -> S10; D -> S15
S10 (10c): N -> DISPENSE (no change); D -> DISPENSE+CHANGE (5c back)
S15 = dispense state (transient): -> S0
```

**Verilog:**
```verilog
module vending_machine (
    input  wire clk, rst_n,
    input  wire N,          // nickel inserted
    input  wire D,          // dime inserted
    output reg  dispense,   // assert to release item
    output reg  change      // assert to return 5c change
);
    typedef enum logic [1:0] {
        S0  = 2'b00,  // 0 cents
        S5  = 2'b01,  // 5 cents
        S10 = 2'b10   // 10 cents
    } credit_t;

    credit_t state, next_state;

    // State register
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) state <= S0;
        else        state <= next_state;
    end

    // Next state and Mealy outputs (output depends on state + input)
    always @(*) begin
        next_state = state;
        dispense   = 1'b0;
        change     = 1'b0;

        case (state)
            S0: begin
                if      (N) next_state = S5;
                else if (D) next_state = S10;
            end
            S5: begin
                if      (N) next_state = S10;
                else if (D) begin
                    next_state = S0;
                    dispense   = 1'b1;   // 5+10=15c: dispense
                end
            end
            S10: begin
                if (N) begin
                    next_state = S0;
                    dispense   = 1'b1;   // 10+5=15c: dispense
                end else if (D) begin
                    next_state = S0;
                    dispense   = 1'b1;   // 10+10=20c: dispense + change
                    change     = 1'b1;
                end
            end
            default: next_state = S0;
        endcase
    end
endmodule
```

**Note on Mealy outputs here:** `dispense` and `change` are Mealy outputs — they respond
immediately to the coin input in the same clock cycle. In a real vending machine,
the dispense signal would typically be registered (Moore) to avoid glitch issues on
the actuator. A registered version would add a DISPENSE state between S10 and S0.

---

### Q6. What is one-hot encoding? When do synthesis tools prefer it over binary encoding?

**Answer:**

**One-hot encoding:** Each state is represented by exactly one bit being '1'. For N states,
N flip-flops are used. The i-th state sets bit i and clears all others.

```
State 0: 0001
State 1: 0010
State 2: 0100
State 3: 1000
```

**Next-state logic advantage:** In one-hot, the next-state equation for state i is:
"state i is entered from any predecessor state j when the transition condition j→i is true."
```
next_state[2] = (state[0] & cond_0to2) | (state[1] & cond_1to2) | (state[3] & cond_3to2)
```
Each equation is a simple OR of AND terms — no complex decoder needed.

**FPGA preference for one-hot:**
- FPGAs have abundant flip-flops (one per LUT typically) and limited LUT input width.
- Binary decoding requires wide AND gates (fan-in) that consume many LUTs.
- One-hot keeps the next-state logic within LUT fan-in limits.
- Vivado and Quartus both default to one-hot for FSMs with more than ~5 states.

**ASIC preference for binary:**
- ASICs charge area for every flip-flop.
- A 16-state FSM: one-hot needs 16 FFs; binary needs only 4 FFs.
- In high-density ASIC, binary encoding wins unless timing is critical.

**Synthesis directive (Verilog):**
```verilog
(* fsm_encoding = "one_hot" *) reg [7:0] state;  // Xilinx attribute
// or
// synopsys state_vector state   (Synopsys Design Compiler)
```

---

### Q7. How do you prevent an FSM from locking up in an unused state? Give a Verilog example.

**Answer:**

With N states in M bits (M > ceil(log2(N))), there are 2^M - N unused encodings.
Power-on, radiation-induced single event upsets (SEU), or a synthesis bug can push the
FSM into one of these states.

**Without protection:** The `case` statement in Verilog/VHDL has no `default` branch,
so unused states result in "don't care" next-state logic. Synthesis may assign any
next state to unused states — often resulting in a stuck lock-up.

**With protection — explicit default:**

```verilog
always @(*) begin
    next_state = STATE_IDLE;  // safe default for ALL unspecified cases

    case (state)
        STATE_IDLE: begin
            if (start) next_state = STATE_WORK;
        end
        STATE_WORK: begin
            if (done)  next_state = STATE_IDLE;
            else       next_state = STATE_WORK;
        end
        // No explicit STATE_ERR case — handled by default above
        default: next_state = STATE_IDLE;  // explicit recovery
    endcase
end
```

**Additional techniques:**

1. **Assertion:** Add an SVA assertion that fires if the state enters an illegal encoding:
   ```systemverilog
   property valid_state;
       @(posedge clk) disable iff (!rst_n)
       state inside {STATE_IDLE, STATE_WORK, STATE_DONE};
   endproperty
   assert property (valid_state) else $error("FSM illegal state: %b", state);
   ```

2. **Safe synthesis attribute:**
   ```verilog
   (* syn_safe_state = "yes" *)  // Synopsys: add logic to recover from unused states
   ```

3. **One-hot checking:** In one-hot FSMs, add a check that exactly one bit is set:
   ```verilog
   always @(posedge clk)
       if ($onehot0(state) === 0)
           $error("One-hot violation: state = %b", state);
   ```

---

## Tier 3 — Advanced

### Q8. Compare Moore vs Mealy in terms of output glitching and how registered Mealy outputs resolve the issue.

**Answer:**

**Mealy glitch problem:**

In a Mealy FSM, outputs are combinational functions of state AND inputs. If inputs are
not synchronous (e.g., they are sampled asynchronously or produced by combinational
logic with different delays), the output can produce glitches — short spurious pulses.

```
State: WAIT       Input glitch: REQ glitches 0->1->0 between clock edges
Mealy output:     ACK = (state == WAIT) & REQ => ACK glitches along with REQ
```

If ACK drives a clock enable or an interrupt line, the glitch causes incorrect behavior.

**Moore FSM — no glitch on state transitions (but one cycle latency):**
Output depends only on the state register (synchronous), so it can only change on clock edges.
Between edges, Moore outputs are completely stable.

**Registered Mealy output:**
Add a flip-flop on the Mealy output:

```verilog
// Combinational Mealy output (glitchy)
wire ack_comb = (state == S_WAIT) & req;

// Registered version (glitch-free, one cycle delayed)
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) ack <= 1'b0;
    else        ack <= ack_comb;
end
```

The registered version has the same one-cycle latency as Moore, and no glitches.
It effectively converts the Mealy machine into a Moore-equivalent machine for this output.

**When glitches are acceptable:** If the Mealy output drives only synchronous logic that
samples it on the next clock edge (and setup/hold requirements are met), the glitch is
harmless. The problem arises only when the output is used as an asynchronous signal
(clock, enable, interrupt, chip select, etc.).

---

### Q9. Describe FSM partitioning and pipelining techniques for high-frequency ASIC designs.

**Answer:**

**The problem:** As FSM state count grows, the next-state combinational logic increases
in depth. For a 64-state FSM with complex transition conditions, the combinational logic
may have 5-8 gate levels, limiting the maximum clock frequency.

**Technique 1 — State machine decomposition:**
Split a complex FSM into a hierarchy of communicating FSMs:

```
Master FSM: controls high-level phases (IDLE, INIT, RUN, FINISH)
Slave FSMs:
  - RUN sub-FSM: handles the detailed states within the RUN phase
  - ERROR sub-FSM: handles all error conditions
```

Each sub-FSM has fewer states and simpler transition logic. Inter-FSM communication
uses registered handshake signals (valid/ready or request/acknowledge).

**Technique 2 — Output pipelining:**
If the FSM output drives combinational logic before reaching the next register, pipeline
that logic:

```
[FSM State Reg] -> [Output Logic] -> [Pipeline Reg] -> [More Comb Logic] -> [End Reg]
```

This adds latency but allows higher clock frequency by breaking the long combinational path.

**Technique 3 — Pre-decode registers:**
Pre-compute common transition conditions one cycle early:

```verilog
always @(posedge clk) begin
    // Pre-decode: will the next state be FAST_PATH?
    fast_path_pre <= (state == S_CHECK) && (data_ready && !error);
end

// Next cycle, fast_path_pre is already stable — shorter combo path
always @(*) begin
    case (state)
        S_EXECUTE: if (fast_path_pre) next_state = S_FAST;
        ...
    endcase
end
```

**Technique 4 — Speculative execution:**
Start computing the next-next state while the current state register is updating.
Used in high-performance CPU front-ends. Requires careful hazard analysis.

**Technique 5 — One-hot encoding on ASIC critical paths:**
Even in ASIC designs, if an FSM is on the critical timing path, one-hot encoding can
reduce next-state logic depth at the cost of extra FFs. This is a deliberate area-for-
speed trade-off.

---

### Q10. What is a safe state machine design for automotive or safety-critical applications? Describe lockstep and FSM redundancy.

**Answer:**

Safety-critical systems (ISO 26262 ASIL-D, IEC 61508 SIL 3/4) require hardware that
continues to operate correctly (or fails safely) in the presence of:
- Single event upsets (SEU) from ionizing radiation.
- Manufacturing defects.
- Aging and wear-out failures.

**Lockstep execution:**
Two identical FSMs run in parallel from the same inputs and clock. Their outputs are
continuously compared:

```
Inputs --> [FSM A] --> [Comparator] --> Safe output (if match)
       --> [FSM B] --> [Comparator]    OR error flag (if mismatch)
```

Any discrepancy between the outputs indicates a fault in one of the FSMs. The system
can then:
- Switch to a single-FSM safe-mode operation.
- Assert an error interrupt and halt.
- Invoke a watchdog reset.

**Lockstep variants:**
- **Temporal lockstep:** One FSM runs N cycles delayed. Compares against the leading
  FSM's past state (stored in a buffer). Detects timing-sensitive failures.
- **Diverse lockstep:** Two FSMs implemented with different RTL, different standard cells,
  or even different physical locations. Protects against common-cause failures.
- **Triple Modular Redundancy (TMR):** Three identical FSMs; a majority voter selects
  the correct output (2 of 3 agreement). Tolerates single-FSM failure without switching
  to degraded mode.

**ECC on FSM state register:**
Add Hamming SEC-DED (Single Error Correct, Double Error Detect) bits to the state register.
On each clock edge, check the parity. If a single-bit flip occurred (SEU), correct it.
If a double-bit flip occurred, flag an uncorrectable error.

```
// 4-bit state + 3 Hamming bits = 7-bit protected state
// SEC-DED adds 1 more bit = 8 bits total
// Overhead: 2x FFs; protects against all single-bit faults
```

**Recovery state:** Every safety FSM must have a well-defined error/recovery state that:
1. De-asserts all safety-critical outputs (fail-safe).
2. Flags the error to the system supervisor.
3. Can be reached from any state (default transition in the case statement).
