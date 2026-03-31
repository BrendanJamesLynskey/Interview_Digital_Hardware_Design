# Challenge 01: Sequence Detector — Detecting "1011"

## Problem Statement

Design a sequence detector that asserts output Z=1 when the input bit stream contains
the pattern **1011**. The detector must support **overlapping detection** — after detecting
"1011", the detector re-uses trailing bits that could begin a new "1011" sequence.

Your solution must include:
1. State diagram (Moore and Mealy versions).
2. State table with full next-state and output encoding.
3. Verilog implementation of both Moore and Mealy versions.
4. Testbench with waveform trace showing overlapping detection.
5. Comparison of Moore vs Mealy: state count, output timing, glitch risk.

**Specification:**
- Input: X (serial bit, 1 bit per clock cycle)
- Output: Z (1 when "1011" has just been received, 0 otherwise)
- Overlapping: for input stream "10111011", Z fires twice
- Reset: synchronous, active-low; returns to initial state

---

## Part 1: State Diagram

### Moore FSM (5 states)

Each state encodes how many bits of "1011" have been correctly received:

```
States:
  S0: No matching prefix (idle / reset state)
  S1: Received "1"
  S2: Received "10"
  S3: Received "101"
  S4: Received "1011" (output Z=1 in this state)

Transitions (input bit X):
  S0 --X=1--> S1          "1" started
  S0 --X=0--> S0          no match, stay

  S1 --X=0--> S2          "10"
  S1 --X=1--> S1          "1" (restart: new "1" begins possible match)

  S2 --X=1--> S3          "101"
  S2 --X=0--> S0          "100" -> no prefix of "1011" ends here, back to S0

  S3 --X=1--> S4          "1011"
  S3 --X=0--> S2          "1010" -> last two bits "10" = prefix, go to S2

  S4 --X=1--> S1          "10111" -> last bit "1" starts new sequence
  S4 --X=0--> S2          "10110" -> last two bits "10" match prefix, go to S2
```

**Overlapping logic for S3:**
When in state S3 ("101") and X=0 is received, we have seen "1010".
Does "1010" end with any prefix of "1011"? Yes: "10" is a prefix. So go to S2.

**ASCII State Diagram:**
```
         X=0          X=0                  X=0
    +----------+  +----------+          +--------+
    |          v  |          v          |        v
   [S0]--1-->[S1]--0-->[S2]--1-->[S3]--1-->[S4]
    ^    ^         X=1 |    ^    X=0 |        |
    |    |              v    |        v        | X=0
    |    +----[S1]<--1--+   [S2]<----+        v
    |                                        [S2]
    | X=0 from S4 goes to S2 (shown above)
    |
    Z=1 asserted in S4 (Moore output)
```

### Mealy FSM (4 states)

Mealy outputs on transitions rather than states, so S4 is not needed.
Output Z=1 is asserted on the transition that completes "1011" (S3 --X=1--> S0 or S1).

```
States: S0, S1, S2, S3 (same meaning as Moore S0-S3)

Transitions (input / output):
  S0 --1/0--> S1
  S0 --0/0--> S0

  S1 --0/0--> S2
  S1 --1/0--> S1

  S2 --1/0--> S3
  S2 --0/0--> S0

  S3 --1/1--> S1    <-- Z=1 asserted HERE (1011 complete); next "1" starts new match
  S3 --0/0--> S2
```

---

## Part 2: State Table

### Moore Version

| Current State | Input X | Next State | Output Z |
|---------------|---------|------------|----------|
| S0            | 0       | S0         | 0        |
| S0            | 1       | S1         | 0        |
| S1            | 0       | S2         | 0        |
| S1            | 1       | S1         | 0        |
| S2            | 0       | S0         | 0        |
| S2            | 1       | S3         | 0        |
| S3            | 0       | S2         | 0        |
| S3            | 1       | S4         | 0        |
| S4            | 0       | S2         | 1        |
| S4            | 1       | S1         | 1        |

### Mealy Version

| Current State | Input X | Next State | Output Z |
|---------------|---------|------------|----------|
| S0            | 0       | S0         | 0        |
| S0            | 1       | S1         | 0        |
| S1            | 0       | S2         | 0        |
| S1            | 1       | S1         | 0        |
| S2            | 0       | S0         | 0        |
| S2            | 1       | S3         | 0        |
| S3            | 0       | S2         | 0        |
| S3            | 1       | S1         | 1        |

---

## Part 3: Verilog Implementation

### Moore Sequence Detector

```verilog
// Moore sequence detector for "1011" with overlapping detection
// Output Z is HIGH for one full clock cycle when "1011" is detected

module seq_detect_moore (
    input  wire clk,
    input  wire rst_n,   // synchronous active-low reset
    input  wire X,       // serial input bit
    output wire Z        // detection output (Moore: function of state)
);
    // State encoding (binary)
    typedef enum logic [2:0] {
        S0 = 3'b000,
        S1 = 3'b001,
        S2 = 3'b010,
        S3 = 3'b011,
        S4 = 3'b100
    } state_t;

    state_t state, next_state;

    // Block 1: State register (synchronous reset)
    always @(posedge clk) begin
        if (!rst_n) state <= S0;
        else        state <= next_state;
    end

    // Block 2: Next-state logic
    always @(*) begin
        next_state = S0;   // safe default
        case (state)
            S0: next_state = X ? S1 : S0;
            S1: next_state = X ? S1 : S2;
            S2: next_state = X ? S3 : S0;
            S3: next_state = X ? S4 : S2;
            S4: next_state = X ? S1 : S2;   // overlapping
            default: next_state = S0;
        endcase
    end

    // Block 3: Moore output (depends on state only)
    assign Z = (state == S4);

endmodule
```

### Mealy Sequence Detector

```verilog
// Mealy sequence detector for "1011" with overlapping detection
// Output Z is combinational: asserted during the clock cycle when
// the completing bit X=1 is received while in state S3.
// CAUTION: Z is a Mealy output and can glitch if X is not synchronous.

module seq_detect_mealy (
    input  wire clk,
    input  wire rst_n,
    input  wire X,
    output reg  Z    // Mealy output: depends on state AND X
);
    typedef enum logic [1:0] {
        S0 = 2'b00,
        S1 = 2'b01,
        S2 = 2'b10,
        S3 = 2'b11
    } state_t;

    state_t state, next_state;

    // State register
    always @(posedge clk) begin
        if (!rst_n) state <= S0;
        else        state <= next_state;
    end

    // Next-state and Mealy output (combined — both depend on state + X)
    always @(*) begin
        next_state = S0;
        Z          = 1'b0;   // default output

        case (state)
            S0: next_state = X ? S1 : S0;
            S1: next_state = X ? S1 : S2;
            S2: next_state = X ? S3 : S0;
            S3: begin
                if (X) begin
                    next_state = S1;   // overlapping: "1" starts next match
                    Z          = 1'b1; // "1011" complete
                end else begin
                    next_state = S2;   // "10" prefix
                end
            end
            default: next_state = S0;
        endcase
    end

endmodule
```

### Registered Mealy Output (Glitch-Free)

```verilog
// Same Mealy logic but Z registered to prevent glitching
// Adds one cycle of latency relative to pure Mealy

module seq_detect_mealy_registered (
    input  wire clk,
    input  wire rst_n,
    input  wire X,
    output reg  Z
);
    typedef enum logic [1:0] { S0=2'b00, S1=2'b01, S2=2'b10, S3=2'b11 } state_t;
    state_t state, next_state;
    reg Z_comb;

    always @(posedge clk) begin
        if (!rst_n) begin state <= S0; Z <= 1'b0; end
        else        begin state <= next_state; Z <= Z_comb; end
    end

    always @(*) begin
        next_state = S0; Z_comb = 1'b0;
        case (state)
            S0: next_state = X ? S1 : S0;
            S1: next_state = X ? S1 : S2;
            S2: next_state = X ? S3 : S0;
            S3: begin
                if (X) begin next_state = S1; Z_comb = 1'b1; end
                else        next_state = S2;
            end
            default: next_state = S0;
        endcase
    end
endmodule
```

---

## Part 4: Testbench with Overlapping Detection

```verilog
module tb_seq_detect;
    reg  clk, rst_n, X;
    wire Z_moore, Z_mealy;

    seq_detect_moore  dut_moore  (.clk(clk), .rst_n(rst_n), .X(X), .Z(Z_moore));
    seq_detect_mealy  dut_mealy  (.clk(clk), .rst_n(rst_n), .X(X), .Z(Z_mealy));

    always #5 clk = ~clk;

    // Task to feed a bit and sample outputs
    task feed_bit;
        input b;
        begin
            X = b;
            @(posedge clk); #1;
            $display("t=%0t X=%b Z_moore=%b Z_mealy=%b", $time, X, Z_moore, Z_mealy);
        end
    endtask

    initial begin
        clk = 0; rst_n = 0; X = 0;
        @(posedge clk); rst_n = 1;

        $display("--- Test 1: Basic detection of 1011 ---");
        // Feed: 1 0 1 1
        feed_bit(1);  // S0->S1
        feed_bit(0);  // S1->S2
        feed_bit(1);  // S2->S3
        feed_bit(1);  // S3->S4 (Moore Z=1 next cycle); Mealy Z=1 this cycle
        feed_bit(0);  // S4->S2 (Moore Z=1 this cycle); S1->S2 (Mealy)

        $display("--- Test 2: Overlapping - 1 0 1 1 1 0 1 1 ---");
        rst_n = 0; @(posedge clk); rst_n = 1;
        feed_bit(1);  // S0->S1
        feed_bit(0);  // S1->S2
        feed_bit(1);  // S2->S3
        feed_bit(1);  // S3->S4 / Mealy fires; S3->S1 (Mealy)
        feed_bit(0);  // S4->S2; Mealy S1->S2
        feed_bit(1);  // S2->S3
        feed_bit(1);  // S3->S4 / Mealy fires second time
        feed_bit(0);  // S4->S2; Moore fires second time

        $display("--- Test 3: No detection (1010) ---");
        rst_n = 0; @(posedge clk); rst_n = 1;
        feed_bit(1);  // S0->S1
        feed_bit(0);  // S1->S2
        feed_bit(1);  // S2->S3
        feed_bit(0);  // S3->S2 (no match, stay in prefix)
        feed_bit(0);  // S2->S0

        $finish;
    end

    // Expected waveform for "1011" (Moore):
    // CLK: __|--|_|--|_|--|_|--|_|--|_
    // X:      1   0   1   1   ?
    // State:  S1  S2  S3  S4  S?
    // Z:      0   0   0   0   1  (Moore: one cycle after entering S4)
endmodule
```

---

## Part 5: Moore vs Mealy Comparison

| Property              | Moore                | Mealy                |
|-----------------------|----------------------|----------------------|
| Number of states      | 5                    | 4 (20% fewer)        |
| FFs needed (binary)   | 3                    | 2                    |
| Output timing         | Registered (stable)  | Combinational (can glitch) |
| Output latency        | 1 cycle after last bit | Same cycle as last bit |
| Output pulse width    | 1 full clock cycle   | Less than 1 cycle (combinational) |
| CDC safety            | Safe (registered)    | Requires registered version |
| Verification          | Simpler (state-only) | Slightly harder      |

**When the choice matters:**
- Driving a clock enable with Z: use Moore (or registered Mealy) — glitch-free essential.
- Controlling a handshake response: Mealy saves one cycle of latency, which may be critical.
- Long pipelines: Moore's one-cycle latency overhead is often negligible.

**Common interview follow-up questions:**
1. "How would you detect the pattern without overlap?" — Add a branch from S4 back to
   S0 always (discard the trailing bits). Change S4's X=1 transition to S0 instead of S1.
2. "Generalize to detect any N-bit pattern." — Use the KMP (Knuth-Morris-Pratt) failure
   function to build the overlap table, which defines the state transitions for partial
   matches (this is what the S3→S2 transition in the 1011 example implements).
3. "What if the pattern can appear on both posedge and negedge?" — Sample on both edges
   using a dual-edge triggered FF or downsample by 2x and check all phases.
