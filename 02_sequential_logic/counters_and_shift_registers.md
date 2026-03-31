# Counters and Shift Registers

## Overview

Counters and shift registers are the workhorses of sequential digital design. Counters
appear in timing, frequency division, address generation, and protocol state machines.
Shift registers implement serial interfaces, pipelines, delay lines, and LFSRs for
pseudo-random number generation and built-in self-test (BIST). Understanding the
design trade-offs — synchronous vs asynchronous, binary vs Gray code, ring vs Johnson
vs LFSR — is essential for hardware design interviews.

---

## Concept Reference

### Counter Taxonomy

```
Binary up/down counter   — Natural binary sequence, synchronous carry chain
BCD counter              — Counts 0-9, resets on 10
Gray code counter        — One bit changes per step (good for CDC)
Ring counter             — One-hot: single '1' circulates through N FFs
Johnson counter          — Twisted ring: 2N states from N FFs
LFSR                     — Maximum-length pseudo-random sequence, 2^N - 1 states
```

### Binary Counter Structure

An N-bit synchronous binary up counter. Each FF toggles when all lower-order FFs are '1':

```
FF0: T = 1 (always toggles)
FF1: T = Q0
FF2: T = Q0 AND Q1
FF3: T = Q0 AND Q1 AND Q2
...
FF_i: T = Q0 AND Q1 AND ... AND Q_{i-1}
```

Carry chain delay = O(N) for ripple-carry enable (similar to RCA). Use carry lookahead
for the enable signals to build O(log N) delay synchronous counters.

### Gray Code

Adjacent count values differ by exactly one bit. Generated from binary:
```
Gray[i] = Binary[i] XOR Binary[i+1]   (for i < N-1)
Gray[N-1] = Binary[N-1]
```

Inverse (Gray to Binary):
```
Binary[N-1] = Gray[N-1]
Binary[i]   = Binary[i+1] XOR Gray[i]   (computed MSB to LSB)
```

### Ring Counter

N FFs connected in a shift register. Initial state: one FF = 1, rest = 0. On each
clock the '1' shifts. States: N (one-hot). After N clocks, returns to start.

```
Q: 0001 -> 0010 -> 0100 -> 1000 -> 0001 ...
```

### Johnson (Twisted Ring) Counter

Same as ring counter but the inverted output of the last FF feeds back to the input
of the first. Produces 2N states from N FFs.

```
N=4: 0000 -> 1000 -> 1100 -> 1110 -> 1111 -> 0111 -> 0011 -> 0001 -> 0000 ...
```

### LFSR (Linear Feedback Shift Register)

An N-bit shift register with XOR feedback taps determined by a primitive polynomial
over GF(2). A maximal-length LFSR cycles through all 2^N - 1 non-zero states.

**Fibonacci (external) configuration:**
```
Q[N-1] --> [XOR taps] --> Q[0] (feedback into input)
```

**Galois (internal) configuration:**
```
Each tap position XORs the feedback bit directly into the stage (parallelised)
```

---

## Tier 1 — Fundamentals

### Q1. Design a 4-bit synchronous binary up counter with synchronous reset and enable. Write the Verilog and draw the timing diagram for a count from 0 to 3.

**Answer:**

```verilog
module counter_4bit (
    input  wire       clk,
    input  wire       rst_n,   // synchronous active-low reset
    input  wire       en,      // count enable
    output reg  [3:0] count
);
    always @(posedge clk) begin
        if (!rst_n)
            count <= 4'b0000;
        else if (en)
            count <= count + 1'b1;
        // else: hold current value
    end
endmodule
```

**Timing diagram (rst_n=1, en=1):**

```
CLK:   __|--|_|--|_|--|_|--|_|--|_
rst_n: ---|_________|------------------  (reset active for first two cycles)
en:    ----------------------------------------
count: XXXX  0000  0000  0001  0002  0003
             ^reset deasserted
```

**How the hardware works:** Each clock, the adder computes `count + 1` combinationally.
The result is registered on the rising edge when `en` is high. The reset condition has
priority over the enable (checked first in the if-else chain, which synthesis maps
to the FF's synchronous reset port if available, or to a MUX on D if not).

---

### Q2. What is a modulo-N counter? Design a BCD counter (mod-10) in Verilog.

**Answer:**

A modulo-N counter cycles through N states (0 to N-1) and resets to 0 on the N-th count.
When N is not a power of 2, extra logic detects the terminal count.

```verilog
module bcd_counter (
    input  wire       clk,
    input  wire       rst_n,   // synchronous reset
    output reg  [3:0] digit,   // 0-9
    output wire       carry    // pulses high when digit wraps 9->0
);
    assign carry = (digit == 4'd9);

    always @(posedge clk) begin
        if (!rst_n)
            digit <= 4'd0;
        else if (digit == 4'd9)
            digit <= 4'd0;   // reset to 0 after 9
        else
            digit <= digit + 1'b1;
    end
endmodule
```

**Timing:** On the clock edge where `digit == 9`, the counter resets to 0.
The `carry` output is asserted one cycle while digit equals 9, making it usable as
a clock enable for the next decade stage in a cascaded BCD counter (e.g., tens digit).

**Alternative — compare and force:** Some implementations use `count + 1 == N ? 0 : count + 1`
which avoids the priority: the reset happens naturally without a separate if branch.
Synthesis produces the same result either way.

---

### Q3. Explain the difference between a ring counter and a Johnson counter. What are the advantages of each?

**Answer:**

**Ring counter (N FFs, N states):**
```
Q[3:0] sequence: 1000 -> 0100 -> 0010 -> 0001 -> 1000 ...

// Verilog
always @(posedge clk)
    if (!rst_n) Q <= 4'b0001;  // one-hot initial state
    else        Q <= {Q[0], Q[3:1]};  // right shift, wrap MSB
```

- One-hot encoding: each state has exactly one FF = 1.
- Self-decoding: no combinational decoder needed — each FF output IS the state output.
- N states from N FFs.
- Requires N bits of initial state to be loaded (startup concern).
- Self-starting? No — if all FFs are 0 (or more than one is 1), it stays in an illegal state.
  Add a startup check: `if (Q == 0) Q <= 1;`

**Johnson counter (N FFs, 2N states):**
```
Q[3:0] sequence (N=4):
  0000 -> 1000 -> 1100 -> 1110 -> 1111 -> 0111 -> 0011 -> 0001 -> 0000 ...

// Verilog
always @(posedge clk)
    if (!rst_n) Q <= 4'b0000;
    else        Q <= {~Q[0], Q[3:1]};  // twisted: invert before feedback
```

- 2N states from N FFs — double the state count for the same number of FFs.
- Adjacent states differ by one bit — glitch-free decoding possible.
- Output decode: each state is decoded by a pair of FF outputs (a 2-input AND/NAND),
  still very simple.
- Self-starting: resets to 0000, which is a valid state.
- Used as: glitch-free state sequencer, timing waveform generator.

**Comparison table:**

| Property        | Ring Counter | Johnson Counter |
|-----------------|-------------|----------------|
| States          | N           | 2N             |
| FFs needed      | N           | N              |
| Decode logic    | None        | 2-input gates  |
| Self-starting   | No (needs check) | Yes        |
| One-bit changes | Yes         | Yes            |

---

### Q4. What is a frequency divider? Design a divide-by-2 and divide-by-5 circuit.

**Answer:**

A frequency divider produces an output that toggles at a fraction of the input clock rate.

**Divide-by-2:** A single T flip-flop with T=1 divides by 2. Output has 50% duty cycle.
```verilog
always @(posedge clk or negedge rst_n)
    if (!rst_n) Q <= 0;
    else        Q <= ~Q;   // toggle every edge => divide by 2
```

**Divide-by-5 (integer, asymmetric duty cycle):**
Count from 0 to 4, toggle output at certain counts:
```verilog
module div5 (
    input  wire clk, rst_n,
    output reg  clk_out
);
    reg [2:0] count;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            count   <= 3'd0;
            clk_out <= 1'b0;
        end else begin
            if (count == 3'd4) begin
                count   <= 3'd0;
                clk_out <= ~clk_out;  // toggle at count 4 (rising) and count 1 (rising)
            end else begin
                count <= count + 1;
                if (count == 3'd1)
                    clk_out <= ~clk_out;
            end
        end
    end
endmodule
```

**Divide-by-5 with 50% duty cycle (requires dual-edge logic or fractional technique):**
Generate two counters — one on posedge, one on negedge — then OR the results:
```verilog
// Posedge counter toggles at 0 and 3
// Negedge counter toggles at 0 and 3 (but shifted by half cycle)
// OR produces 50% duty cycle divide-by-5
```
This technique is used when the divided clock must drive flip-flop clock pins (which
require monotone, glitch-free clocks with reasonable duty cycle).

---

### Q5. Describe a Linear Feedback Shift Register (LFSR). What determines whether it is maximal-length?

**Answer:**

An LFSR is an N-bit shift register where the input bit is formed by XOR-ing specific
tap positions. The resulting sequence is pseudo-random (appears random but is deterministic
and repeatable).

**Fibonacci LFSR (4-bit, taps at positions 4 and 3 — polynomial x^4 + x^3 + 1):**

```
      Tap4   Tap3
        |      |
[Q4]--[XOR]--[Q3]--[Q2]--[Q1] -> (output)
  ^                              |
  |_______(feedback)_____________|

State sequence (non-zero states only, 2^4 - 1 = 15 states):
0001 -> 1000 -> 0100 -> 1010 -> 0101 -> 1010 ... (depends on polynomial)
```

**Correct Fibonacci 4-bit LFSR with poly x^4 + x^3 + 1:**
```verilog
module lfsr_4 (
    input  wire       clk, rst_n,
    output reg  [3:0] state
);
    wire feedback = state[3] ^ state[2];  // taps at bit4 and bit3 (MSB=bit4)

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n)
            state <= 4'b0001;   // non-zero seed
        else
            state <= {state[2:0], feedback};  // shift left, feedback into LSB
    end
endmodule
```

**Maximal-length condition:** An N-bit LFSR is maximal-length if and only if its
feedback polynomial is **primitive** over GF(2). A primitive polynomial has the
property that x is a primitive root of the polynomial, meaning x^(2^N - 1) ≡ 1 mod p(x).

The LFSR then cycles through all 2^N - 1 non-zero states before repeating.

**Common maximal-length polynomials:**

| N  | Polynomial (tap positions)    | Period   |
|----|-------------------------------|----------|
| 3  | x^3 + x^2 + 1                | 7        |
| 4  | x^4 + x^3 + 1                | 15       |
| 7  | x^7 + x^6 + 1                | 127      |
| 8  | x^8 + x^6 + x^5 + x^4 + 1   | 255      |
| 16 | x^16 + x^15 + x^13 + x^4 + 1| 65535    |
| 32 | x^32 + x^22 + x^2 + x + 1   | ~4*10^9  |

**Why 2^N - 1 (not 2^N)?** The all-zeros state maps to itself under any XOR feedback
(XOR of zeros is zero), so it is excluded from the sequence. Some designs add a special
case to escape the all-zeros state.

---

## Tier 2 — Intermediate

### Q6. Design a Gray code counter. Why is it used for asynchronous FIFO pointers?

**Answer:**

**Gray code counter approach:** Maintain a binary counter internally and convert to Gray
code on the output. This avoids the need for a dedicated Gray-code state machine.

```verilog
module gray_counter #(parameter N = 4) (
    input  wire       clk, rst_n, en,
    output wire [N-1:0] gray_out
);
    reg [N-1:0] bin_count;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) bin_count <= {N{1'b0}};
        else if (en) bin_count <= bin_count + 1'b1;
    end

    // Binary to Gray conversion (combinational)
    assign gray_out = bin_count ^ (bin_count >> 1);
endmodule
```

**Why Gray code for async FIFO pointers:**

An asynchronous FIFO has a write pointer (write clock domain) and a read pointer
(read clock domain). To compute full/empty, each pointer must be synchronized into
the other domain. But pointers are multi-bit — if a binary counter increments from
0111 to 1000, all four bits change simultaneously. When synchronized, the destination
FF can sample any of the 16 possible intermediate states (only 2 of which are valid),
leading to incorrect full/empty decisions.

With Gray code, only **one bit** changes per increment. When synchronized, the
destination sees either the current or previous valid pointer value — never an invalid
combination. This makes the async FIFO pointer synchronization safe.

**Converting Gray back to binary for address computation:**
```verilog
// Gray to binary (combinational, MSB first)
assign bin[N-1] = gray[N-1];
genvar i;
generate
    for (i = N-2; i >= 0; i = i - 1) begin
        assign bin[i] = bin[i+1] ^ gray[i];
    end
endgenerate
```

---

### Q7. Describe a universal shift register. What are its four modes of operation?

**Answer:**

A universal shift register combines all shift register functions in one circuit,
controlled by a 2-bit mode select:

| Mode[1:0] | Operation | Description |
|-----------|-----------|-------------|
| 00        | Hold      | Output unchanged |
| 01        | Shift right | SI_R enters at MSB; data moves toward LSB |
| 10        | Shift left  | SI_L enters at LSB; data moves toward MSB |
| 11        | Parallel load | D[N-1:0] loaded into all bits simultaneously |

```verilog
module universal_shift_reg #(parameter N = 8) (
    input  wire        clk, rst_n,
    input  wire [1:0]  mode,
    input  wire [N-1:0] D,       // parallel load data
    input  wire         SI_R,    // serial input for right shift
    input  wire         SI_L,    // serial input for left shift
    output reg  [N-1:0] Q
);
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n)
            Q <= {N{1'b0}};
        else
            case (mode)
                2'b00: Q <= Q;               // hold
                2'b01: Q <= {SI_R, Q[N-1:1]};  // shift right
                2'b10: Q <= {Q[N-2:0], SI_L};  // shift left
                2'b11: Q <= D;               // parallel load
            endcase
    end
endmodule
```

**Applications of each mode:**
- **Parallel load + serial shift:** Serial-to-parallel conversion (UART receiver loads
  data bit-by-bit from serial input, reads parallel output after 8 shifts).
- **Parallel load + serial out:** Parallel-to-serial conversion (SPI transmitter loads
  byte, shifts out serially).
- **Bidirectional shifting:** Used in ALUs for sign-extended shifts in both directions.
- **Hold:** Clock gating substitute when clock gating cells are unavailable.

---

### Q8. A 16-bit synchronous binary counter needs to run at 500 MHz. The AND-tree for the carry enable chain has a delay of 3 ns. How do you fix this without reducing the clock frequency?

**Answer:**

**Problem analysis:**
At 500 MHz, T_clk = 2 ns. The AND-tree for carry enable to the MSB is:
```
FF15.T = Q0 AND Q1 AND ... AND Q14  (15-input AND)
```
With 2-input gates: ceil(log2(15)) = 4 levels = 4 gate delays ≈ 3 ns.
This violates the setup constraint (logic delay > clock period).

**Solution 1 — Carry lookahead for counter enable:**

Precompute enable signals for groups of bits, then compose:
```
// Group enables (computed in parallel, 2 gate delays each)
G_carry[3:0]  = Q[3] AND Q[2] AND Q[1] AND Q[0]   // bits 0-3 all 1
G_carry[7:4]  = Q[7] AND Q[6] AND Q[5] AND Q[4]   // bits 4-7 all 1
G_carry[11:8] = Q[11] AND Q[10] AND Q[9] AND Q[8]
G_carry[15:12]= Q[15] AND Q[14] AND Q[13] AND Q[12]

// Upper-level enable (1 more level)
EN[7:0]   = G_carry[3:0]                           // enable for FF[7:4]
EN[11:8]  = G_carry[3:0] AND G_carry[7:4]
EN[15:12] = G_carry[3:0] AND G_carry[7:4] AND G_carry[11:8]
```
Total delay: 2 (group AND) + 2 (upper AND) = 4 gate delays, but now spread across
pipeline-friendly levels.

**Solution 2 — Pipelining the enable signal:**

Register the carry enable for the upper half one cycle early:
```
// Cycle N: compute enable for FF[15:8] based on current count
// This enable is used in cycle N+1 (registered)
always @(posedge clk)
    en_upper <= (Q[7:0] == 8'hFF);  // will be 1 when upper half should toggle
```
Cost: the counter sequence is still correct if you account for the registered enable,
but you must verify that the enable arrives at the right time.

**Solution 3 — Use a LFSR instead of binary:**

If the application does not require binary counting (e.g., address generation, pseudo-random
sequencing), an LFSR has O(1) delay regardless of width — the feedback XOR involves only
a few bits and is always shallow.

---

### Q9. What is a scan chain? How is it different from a functional shift register?

**Answer:**

A **scan chain** is a serial shift register formed by connecting the scan outputs (SO)
of all scan flip-flops in sequence. It is used for manufacturing test, not for functional
operation.

**Similarities to a functional shift register:**
- Both shift data serially from one FF to the next.
- Both use the same clock.

**Differences:**

| Property | Functional Shift Register | Scan Chain |
|----------|--------------------------|------------|
| Purpose | Data processing (delay, serial comms) | DFT test access |
| Active during | Normal operation | Test mode only (SE=1) |
| Data source | Application logic | Test pattern from ATE |
| Sequence | Determined by function | Determined by ATPG pattern |
| Length | Fixed by design | Varies (100s-10000s of FFs) |
| Connectivity | Fixed D-Q connections | Any FF can be placed in chain |
| Timing during shift | Must meet scan chain timing constraints | Relaxed timing (test clock) |

**Scan chain test flow:**
1. **Scan in:** Serial load test vector through scan chain (slow clock, SE=1).
2. **Capture:** One cycle at functional frequency (SE=0) — combinational logic evaluated.
3. **Scan out:** Serial unload results while simultaneously loading next pattern (SE=1).
4. **Compare:** ATE compares scan-out with expected (good machine) response.

---

## Tier 3 — Advanced

### Q10. Derive the LFSR state equation in Galois configuration. Why does Galois LFSR have shorter critical path than Fibonacci?

**Answer:**

**Fibonacci LFSR (N=8, polynomial x^8 + x^6 + x^5 + x^4 + 1):**
```
Feedback = Q[7] XOR Q[5] XOR Q[4] XOR Q[3]

State update:
Q[7] <= Q[6]
Q[6] <= Q[5]
Q[5] <= Q[4]
Q[4] <= Q[3]
Q[3] <= Q[2]
Q[2] <= Q[1]
Q[1] <= Q[0]
Q[0] <= feedback  (= Q[7] XOR Q[5] XOR Q[4] XOR Q[3])
```
Critical path: Collect all taps, XOR them, route to Q[0]. With k taps, the XOR
tree has log2(k) levels of delay.

**Galois LFSR (same polynomial):**
In the Galois configuration, the feedback is distributed. The MSB (Q[7]) is fed back
into every tap position simultaneously:
```
Q[7] <= feedback_bit  (MSB becomes the serial input from output)
Q[6] <= Q[7]
Q[5] <= Q[6] XOR feedback_bit   // tap at position 6
Q[4] <= Q[5] XOR feedback_bit   // tap at position 5
Q[3] <= Q[4] XOR feedback_bit   // tap at position 4
Q[2] <= Q[3]
Q[1] <= Q[2]
Q[0] <= Q[1]

where feedback_bit = Q[0] (the serial output)
```

**Critical path comparison:**
- Fibonacci: All tap bits XOR-ed together before reaching Q[0]. Delay = log2(k) XOR levels.
- Galois: Only ONE XOR per tap position (each stage does one XOR independently of the others).
  Delay = 1 XOR gate, regardless of the number of taps.

Both configurations produce the same maximal-length sequence (if the polynomial is primitive),
but the bit order of the sequence is different. Galois is used when timing closure on the
feedback path is critical (e.g., very high frequency LFSRs in test pattern generators or
cryptographic cores).

---

### Q11. Design a 24-bit LFSR-based BIST (Built-In Self-Test) pattern generator and compactor. What is signature analysis?

**Answer:**

**BIST architecture:**

```
                    +---> [LFSR Pattern Generator] ---> Circuit Under Test (CUT)
                    |
  CLK, RST_N ----+  +---> [MISR Compactor] <--- CUT outputs
                    |
                    +--> compare final MISR state with expected signature
```

**24-bit LFSR pattern generator (polynomial x^24 + x^23 + x^22 + x^17 + 1):**

```verilog
module lfsr_24 (
    input  wire        clk, rst_n,
    output reg  [23:0] pattern
);
    wire feedback = pattern[23] ^ pattern[22] ^ pattern[21] ^ pattern[16];

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) pattern <= 24'hABC123;  // non-zero seed
        else        pattern <= {pattern[22:0], feedback};
    end
endmodule
```

**MISR (Multiple Input Signature Register):**
A MISR is an LFSR that also XOR's in circuit outputs at each step, compressing a long
output sequence into a short "signature":

```verilog
module misr_8 (
    input  wire       clk, rst_n,
    input  wire [7:0] data_in,   // CUT outputs (8-bit example)
    output reg  [7:0] signature
);
    // MISR polynomial: x^8 + x^6 + x^5 + x^4 + 1
    // Galois configuration with data XOR'd in
    wire [7:0] fb;
    wire       msb = signature[7];

    assign fb[7] = msb ^ data_in[7];
    assign fb[6] = signature[6] ^ data_in[6];
    assign fb[5] = signature[5] ^ msb ^ data_in[5];
    assign fb[4] = signature[4] ^ msb ^ data_in[4];
    assign fb[3] = signature[3] ^ msb ^ data_in[3];
    assign fb[2] = signature[2] ^ data_in[2];
    assign fb[1] = signature[1] ^ data_in[1];
    assign fb[0] = signature[0] ^ data_in[0];  // simplified: adjust per Galois config

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) signature <= 8'hFF;   // non-zero initial state
        else        signature <= fb;
    end
endmodule
```

**Signature analysis:**
After a fixed number of test clock cycles (e.g., 2^24 - 1 for a 24-bit LFSR), the MISR
contains a compressed "signature" of all the circuit outputs seen during the test.

- If the circuit is fault-free: MISR signature matches the **golden signature** computed
  by simulation of a fault-free model.
- If a stuck-at or bridging fault exists: with very high probability (1 - 2^(-N) ≈ 99.998%
  for N=16), the signature differs from the golden value.

**Aliasing probability:** The probability that a faulty circuit produces the same signature
as the fault-free circuit is approximately 2^(-N) (N = MISR width). For a 16-bit MISR,
this is 1/65536 ≈ 0.0015%. For a 32-bit MISR, it is negligible.

---

### Q12. What causes hold time violations in LFSRs and how are they prevented in high-speed designs?

**Answer:**

In an LFSR, some feedback paths are very short: a FF's output routes back through a
single XOR gate and directly into the next FF's D input. If this XOR gate is fast and
the route is short:

```
t_cq(source FF) + t_XOR <= t_hold(destination FF) + t_skew
```

This violates hold time. The destination FF sees new data before it has reliably stored
the previous value.

**Why LFSRs are especially susceptible:**
- Fibonacci LFSR: Q[N-2] directly connects to Q[N-1] with no logic (pure wire). The
  hold path is just t_cq + wire delay, which can be < t_hold + t_skew.
- High-frequency designs: smaller t_hold values (they narrow with process node), but
  also smaller t_cq. The ratio can tip either way depending on synthesis.

**Prevention strategies:**

1. **Buffer insertion:** The EDA tool's timing closure (hold fixing) step inserts delay
   cells (buffers or inverter pairs) on paths with hold violations. This is automatic
   for place-and-route, but must be budgeted in floor-planning (adding buffers increases
   wire length and power).

2. **Galois LFSR configuration:** Each tap position introduces an additional XOR gate on
   the short paths, providing natural hold padding.

3. **Clock skew management:** Positive clock skew (destination FF clock arrives later
   than source FF clock) tightens setup but helps hold. Clock tree synthesis can be
   directed to allow local positive skew on known hold-critical paths.

4. **Slow cell selection:** Placing high-drive or slow (low-Vt avoidance) cells on the
   critical short paths adds propagation delay without changing logical function.
