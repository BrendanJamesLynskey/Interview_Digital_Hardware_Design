# Challenge 02: LFSR — Linear Feedback Shift Register

## Problem Statement

Design and implement a Linear Feedback Shift Register (LFSR) for pseudo-random number
generation. Your solution must cover:

1. Explanation of feedback polynomial selection and maximal-length sequences.
2. Fibonacci vs Galois LFSR configurations — delay analysis and equivalence.
3. Complete Verilog implementation (both configurations, parameterisable).
4. Applications: BIST pattern generation, scrambling, CRC computation.
5. How to detect and escape the all-zeros lockup state.

**Specification:**
- Default: 8-bit Galois LFSR with polynomial x^8 + x^6 + x^5 + x^4 + 1
- Must support parameterisable width and tap positions
- Output: 8-bit parallel output each clock cycle (complete state visible)
- Lockup detection and escape must be implemented

---

## Background

### What is an LFSR?

An LFSR is an N-bit shift register where the serial input is formed by XOR-ing a subset
of the register's bit positions (the "taps"). The subset is defined by a feedback polynomial
over GF(2). With the right polynomial, the LFSR cycles through all 2^N - 1 non-zero states
before repeating — this is a **maximal-length** or **m-sequence** LFSR.

**Key properties of m-sequences:**
- Period: 2^N - 1 clock cycles.
- Balance: In each period, exactly 2^(N-1) ones and 2^(N-1) - 1 zeros appear.
- Run property: Runs of k consecutive identical bits follow the expected statistical distribution.
- Auto-correlation: The autocorrelation function is two-valued (peak at zero lag, constant elsewhere).
- These properties make the sequence "pseudo-random" — statistically similar to white noise.

---

## Part 1: Fibonacci vs Galois Configuration

### Fibonacci LFSR (External XOR)

The XOR feedback is computed from all taps and fed back into the MSB (or LSB depending on convention). The bits shift in one direction.

**8-bit Fibonacci, polynomial x^8 + x^6 + x^5 + x^4 + 1:**
Taps at bits 8, 6, 5, 4. In 0-indexed terms: bits 7, 5, 4, 3.

```
     +--------+--------+--------+----+----+----+----+----+
     |  XOR <-|        |  XOR <-| XOR|<---|    |    | <- |
     |   |    |        |   |    |  | |    |    |    |    |
  [Q7]-->[Q6]-->[Q5]-->[Q4]-->[Q3]-->[Q2]-->[Q1]-->[Q0]-->out
     |
  feedback = Q7 XOR Q5 XOR Q4 XOR Q3
  Q7 receives feedback, all others shift right
```

**Register update:**
```
feedback   = state[7] ^ state[5] ^ state[4] ^ state[3]
state_next = {feedback, state[7:1]}   // shift right, feedback into MSB
```

### Galois LFSR (Internal XOR)

The feedback bit (MSB or LSB) is XOR'd into each tap position independently.
This parallelises the XOR operations — each stage independently XORs its input with the feedback.

**8-bit Galois, same polynomial:**
```
     [Q7]<--[Q6]<--[Q5 XOR fb]<--[Q4 XOR fb]<--[Q3 XOR fb]<--[Q2]<--[Q1]<--[Q0]
              ^
              fb = Q0 (LSB output / serial output)
```

**Register update:**
```
fb           = state[0]     // feedback bit = serial output
state_next[7] = fb
state_next[6] = state[7]
state_next[5] = state[6] ^ fb   // tap
state_next[4] = state[5] ^ fb   // tap
state_next[3] = state[4] ^ fb   // tap
state_next[2] = state[3]
state_next[1] = state[2]
state_next[0] = state[1]
```

### Timing Comparison

**Fibonacci critical path:** All tap bits collected → XOR tree → routed to MSB FF.
With k taps: log2(k) XOR gate levels.
Example: 4 taps → 2 XOR levels → ~2 gate delays.

**Galois critical path:** Single XOR per stage (1 gate delay), regardless of number of taps.

For high-frequency designs with many tap positions, Galois is faster. The sequences produced
are different (the two configurations are not bit-for-bit identical), but both are valid
m-sequences if the polynomial is primitive.

---

## Part 2: Primitive Polynomials

A polynomial p(x) over GF(2) is **primitive** if it is irreducible (no non-trivial factors)
AND x is a primitive root (the order of x modulo p(x) is 2^N - 1).

**Selected primitive polynomials:**

| Width N | Polynomial                        | Taps (0-indexed, 0=LSB) | Period     |
|---------|-----------------------------------|--------------------------|------------|
| 3       | x^3 + x^2 + 1                    | [2, 1]                   | 7          |
| 4       | x^4 + x^3 + 1                    | [3, 2]                   | 15         |
| 5       | x^5 + x^3 + 1                    | [4, 2]                   | 31         |
| 7       | x^7 + x^6 + 1                    | [6, 5]                   | 127        |
| 8       | x^8 + x^6 + x^5 + x^4 + 1       | [7, 5, 4, 3]             | 255        |
| 16      | x^16 + x^15 + x^13 + x^4 + 1    | [15, 14, 12, 3]          | 65535      |
| 24      | x^24 + x^23 + x^22 + x^17 + 1   | [23, 22, 21, 16]         | 16777215   |
| 32      | x^32 + x^22 + x^2 + x + 1       | [31, 21, 1, 0]           | ~4.3 * 10^9|

**How to verify a polynomial is primitive:**
1. Check it is irreducible over GF(2) (no roots in GF(2), no factor of degree < N).
2. Check that x^(2^N - 1) ≡ 1 mod p(x) but x^m ≢ 1 mod p(x) for any m < 2^N - 1.
In practice, look up tables of primitive polynomials (Peterson & Weldon, or online references).

---

## Part 3: Verilog Implementation

### Fibonacci LFSR

```verilog
// Fibonacci LFSR - maximal length for given primitive polynomial
// Default: 8-bit, x^8 + x^6 + x^5 + x^4 + 1
// Tap positions are 1-indexed from MSB (bit N-1 = tap N)
// TAPS parameter is a bitmask: bit i = 1 means tap at position i

module lfsr_fibonacci #(
    parameter N    = 8,
    parameter TAPS = 8'b10111000   // taps at bits 7,5,4,3 (poly x^8+x^6+x^5+x^4+1)
) (
    input  wire         clk,
    input  wire         rst_n,
    input  wire         en,       // clock enable
    output wire [N-1:0] state,    // current LFSR state (parallel output)
    output wire         serial    // serial output (LSB of shift)
);
    reg [N-1:0] Q;

    // Compute feedback: XOR of all tapped positions
    // TAPS is a bitmask: TAPS[i] = 1 means state[i] is a tap
    wire feedback;
    assign feedback = ^(Q & TAPS);   // reduction XOR of masked bits

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n)
            Q <= {N{1'b1}};           // non-zero seed (all ones)
        else if (en) begin
            // Escape all-zeros lockup
            if (Q == {N{1'b0}})
                Q <= {{N-1{1'b0}}, 1'b1};  // force to 0...01
            else
                Q <= {feedback, Q[N-1:1]}; // shift right, feedback into MSB
        end
    end

    assign state  = Q;
    assign serial = Q[0];  // serial output is LSB (exits right side)

endmodule
```

### Galois LFSR

```verilog
// Galois LFSR - same polynomial, but feedback distributed to each tap position
// Shorter critical path than Fibonacci (one XOR per stage, not a tree)

module lfsr_galois #(
    parameter N    = 8,
    parameter TAPS = 8'b10111000   // same tap mask as Fibonacci example
) (
    input  wire         clk,
    input  wire         rst_n,
    input  wire         en,
    output wire [N-1:0] state,
    output wire         serial
);
    reg [N-1:0] Q;
    wire        fb;

    assign fb = Q[0];   // feedback from LSB (serial output)

    // Galois update: each position shifts right; tap positions additionally XOR feedback
    wire [N-1:0] Q_next;
    assign Q_next[N-1] = fb;                           // MSB receives feedback bit
    genvar i;
    generate
        for (i = N-2; i >= 0; i = i - 1) begin : tap_stage
            assign Q_next[i] = Q[i+1] ^ (TAPS[i] ? fb : 1'b0);
        end
    endgenerate

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n)
            Q <= {N{1'b1}};
        else if (en) begin
            if (Q == {N{1'b0}})
                Q <= {{N-1{1'b0}}, 1'b1};
            else
                Q <= Q_next;
        end
    end

    assign state  = Q;
    assign serial = fb;

endmodule
```

### All-Zeros Lockup Detection and Escape

The all-zeros state (Q = 0) is an absorbing state under XOR feedback: XOR of zeros is zero,
feedback is zero, shift produces zero — the LFSR is permanently stuck.

**Prevention strategies:**

1. **Non-zero seed:** Initialize with any non-zero value. Reset to a known seed value
   (e.g., all ones, or a device-specific serial number).

2. **Explicit lockup escape (shown above):** Detect the all-zeros state and force a
   specific non-zero state. Add one cycle of latency (the escape happens in the cycle
   after lock-up detection). For most applications this is acceptable.

3. **Modified feedback for all-zeros:** In some applications, the feedback equation is
   modified to include an OR with a lock-up detection signal:
   ```verilog
   feedback = (^(Q & TAPS)) | (Q == 0);
   ```
   This makes the all-zeros state transition to all-zeros XOR feedback = 0, with the OR
   adding 1, producing feedback = 1 → Q_next = {1, 0...0}. Escapes in one cycle.

4. **All-ones extended sequence:** Some LFSRs insert the all-ones state instead of all-zeros
   as the special state, changing the XOR feedback to XNOR at the expense of one non-standard
   state in the sequence.

---

## Part 4: Testbench and Verification

```verilog
module tb_lfsr;
    reg        clk, rst_n, en;
    wire [7:0] state_fib, state_gal;
    wire       serial_fib, serial_gal;

    // Instantiate both configurations
    lfsr_fibonacci #(.N(8), .TAPS(8'b10111000)) fib (
        .clk(clk), .rst_n(rst_n), .en(en),
        .state(state_fib), .serial(serial_fib)
    );
    lfsr_galois #(.N(8), .TAPS(8'b10111000)) gal (
        .clk(clk), .rst_n(rst_n), .en(en),
        .state(state_gal), .serial(serial_gal)
    );

    always #5 clk = ~clk;

    // Count how many unique states appear in one full period
    integer i, count_fib, count_gal;
    reg [255:0] seen_fib, seen_gal;  // bitmask of seen states

    initial begin
        clk = 0; rst_n = 0; en = 1;
        @(posedge clk); rst_n = 1;

        // Verify period = 255 for 8-bit maximal-length LFSR
        seen_fib = 0; seen_gal = 0;
        count_fib = 0; count_gal = 0;

        for (i = 0; i < 260; i = i + 1) begin
            @(posedge clk); #1;
            if (!seen_fib[state_fib]) begin seen_fib[state_fib] = 1; count_fib = count_fib + 1; end
            if (!seen_gal[state_gal]) begin seen_gal[state_gal] = 1; count_gal = count_gal + 1; end
        end

        $display("Fibonacci unique states in 260 cycles: %0d (expect 255)", count_fib);
        $display("Galois    unique states in 260 cycles: %0d (expect 255)", count_gal);

        // Verify all-zeros escape
        rst_n = 0; @(posedge clk);
        // Force all-zeros by overriding (in simulation only)
        force fib.Q = 8'h00;
        force gal.Q = 8'h00;
        rst_n = 1;
        release fib.Q; release gal.Q;
        // Actually the reset forces all-ones, so manually demonstrate lockup escape:
        $display("State after forcing zeros:");
        @(posedge clk); #1;
        $display("  Fibonacci state = 0x%02h (should be 0x01 or non-zero)", state_fib);
        $display("  Galois    state = 0x%02h (should be 0x01 or non-zero)", state_gal);

        $finish;
    end
endmodule
```

---

## Part 5: Applications

### Application 1 — BIST Pattern Generation

In a manufacturing test environment, an LFSR replaces a stored pattern memory.
The LFSR exhaustively cycles through 2^N - 1 patterns, applying them to the circuit
under test (CUT). The LFSR's initial state (seed) is fixed, so the sequence is fully
deterministic and reproducible.

**Advantages over stored patterns:**
- Area: N flip-flops vs 2^N × M bits of ROM for M-bit patterns.
- Speed: generates a new pattern every clock cycle.
- No external memory access needed.

**Disadvantage:** Not all 2^N patterns are generated (all-zeros missing), and the
sequence is not truly random (can be predicted with knowledge of the polynomial and seed).

### Application 2 — Data Scrambling / Descrambling

Serial communication standards (Ethernet, PCIe, USB 3.x, DisplayPort) use LFSRs to
scramble transmitted data, breaking up long runs of 0s or 1s that cause DC bias and
clock recovery failures.

**Scrambler:**
```
transmitted_bit = data_bit XOR lfsr_bit
```

**Descrambler (receiver):** Uses the same LFSR initialized to the same seed:
```
recovered_data = received_bit XOR lfsr_bit
```

The LFSR in both transmitter and receiver must be synchronized. Self-synchronizing
scramblers feed the transmitted bit back into the LFSR (rather than the pre-scramble
data bit), allowing the receiver's LFSR to synchronize automatically after N bit times.

### Application 3 — CRC Computation

A CRC (Cyclic Redundancy Check) is equivalent to polynomial division by a fixed
generator polynomial G(x). This is exactly what a Galois LFSR computes when the
data stream is fed into the feedback path:

```verilog
// CRC-8 generator: polynomial x^8 + x^5 + x^4 + 1 = 0x31
module crc8 (
    input  wire       clk, rst_n,
    input  wire       data_in,  // serial data bit
    input  wire       data_valid,
    output wire [7:0] crc
);
    reg [7:0] state;
    wire      fb = state[7] ^ data_in;   // XOR data into feedback

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) state <= 8'hFF;    // initial CRC state
        else if (data_valid) begin
            state[7] <= fb;
            state[6] <= state[7];
            state[5] <= state[6];
            state[4] <= state[5] ^ fb;  // tap
            state[3] <= state[4] ^ fb;  // tap
            state[2] <= state[3];
            state[1] <= state[2];
            state[0] <= state[1];
        end
    end

    assign crc = state;
endmodule
```

After processing all message bits, `crc` holds the remainder — the CRC check value.
The receiver computes the same CRC over the received data + appended CRC; a zero remainder
indicates no bit errors (assuming the error pattern is not a multiple of G(x)).

---

## Summary

| Configuration | Critical Path | Sequence | Max Frequency | Area (extra gates) |
|---------------|---------------|----------|---------------|--------------------|
| Fibonacci     | O(log k) XOR  | Serial MSB-first | Lower | k XOR gates (tree) |
| Galois        | O(1) XOR      | Different but still maximal | Higher | k XOR gates (distributed) |

**Common interview mistakes:**
1. Using a non-primitive polynomial — the LFSR will not produce a maximal-length sequence.
2. Initializing the LFSR with all zeros — it immediately locks up.
3. Confusing tap positions between Fibonacci and Galois — for the same polynomial, the
   physical tap positions are different in each configuration.
4. Claiming the LFSR produces truly random numbers — the sequence is completely deterministic
   given the seed and polynomial. It is pseudo-random, not cryptographically secure.
5. Forgetting that the all-zeros state must be handled explicitly (it never appears naturally
   in a maximal-length LFSR, so if the device powers on to all-zeros, it stays there).
