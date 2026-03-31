# Challenge 01: Carry Lookahead Adder

## Problem Statement

Design and implement a carry lookahead adder (CLA). Your solution must cover:

1. Derivation of CLA carry equations from first principles for a 4-bit block.
2. Extension to a 16-bit adder using a two-level CLA (group generate/propagate).
3. Propagation delay analysis comparing CLA to ripple-carry adder (RCA).
4. Complete VHDL and Verilog implementations of a 4-bit CLA block and a 16-bit CLA.

**Constraints:**
- Assume two-input gate model: each AND, OR, XOR, NOT costs 1 gate delay.
- Full adder carry delay = 2 gate delays; XOR chain delay = 1 gate delay per XOR.
- Target: derive the exact gate delay of your 16-bit CLA critical path.

---

## Background

### Generate and Propagate Signals

For bit position i with operands A_i, B_i, and carry-in C_i:

```
G_i = A_i AND B_i          -- generate: this bit always produces a carry-out
P_i = A_i XOR B_i          -- propagate: carry-in is passed to carry-out
S_i = P_i XOR C_i          -- sum output
C_{i+1} = G_i OR (P_i AND C_i)   -- carry recurrence
```

G_i and P_i depend only on A and B, not on any carry. This means all G and P signals
for an N-bit word can be computed simultaneously in one gate delay.

---

## Part 1: 4-bit CLA Carry Equations

### Derivation

Start with the carry recurrence C_{i+1} = G_i + P_i * C_i and expand:

```
C_1 = G_0 + P_0 * C_0

C_2 = G_1 + P_1 * C_1
    = G_1 + P_1 * (G_0 + P_0 * C_0)
    = G_1 + P_1*G_0 + P_1*P_0*C_0

C_3 = G_2 + P_2 * C_2
    = G_2 + P_2*G_1 + P_2*P_1*G_0 + P_2*P_1*P_0*C_0

C_4 = G_3 + P_3 * C_3
    = G_3 + P_3*G_2 + P_3*P_2*G_1 + P_3*P_2*P_1*G_0 + P_3*P_2*P_1*P_0*C_0
```

All four carry signals are now expressed as sum-of-products of G, P, and C_0 only.
No intermediate carry is used. This allows all carries to be computed in parallel.

**Sum outputs:**
```
S_0 = P_0 XOR C_0
S_1 = P_1 XOR C_1
S_2 = P_2 XOR C_2
S_3 = P_3 XOR C_3
```

### Gate Delay Analysis — 4-bit CLA

```
Stage 1 (1 gate delay):   Compute all G_i and P_i in parallel
                          G_i = A_i AND B_i  (1 AND gate)
                          P_i = A_i XOR B_i  (1 XOR gate)

Stage 2 (2 gate delays):  AND terms in carry equations (2-input AND, up to 4-input AND)
                          Largest: P_3*P_2*P_1*G_0 requires a 4-input AND
                          Using 2-input gates: log2(4) = 2 levels => 2 gate delays

Stage 3 (1 gate delay):   OR across product terms in each carry equation
                          (up to 5-input OR; 3 levels of 2-input OR = 2 delays, or use 5-input OR = 1 delay)
                          Assume multi-input OR = 1 gate delay

Stage 4 (1 gate delay):   S_i = P_i XOR C_i  (XOR; P_i already computed in Stage 1)

Total critical path: 1 + 2 + 1 + 1 = 5 gate delays for 4-bit CLA
Compare to RCA: 4 * 2 = 8 gate delays for 4-bit RCA (2 gate delays per FA carry)
```

---

## Part 2: 16-bit CLA — Two-Level Hierarchy

A single-level 16-bit CLA is impractical: C_16 would require a 17-input AND term.
The solution is a two-level hierarchy using group generate (GG) and group propagate (GP).

### Group Generate and Propagate

For a 4-bit block k (bits 4k to 4k+3):

```
GP_k = P_{4k+3} * P_{4k+2} * P_{4k+1} * P_{4k}
     -- the group propagates carry only if ALL four bits propagate

GG_k = G_{4k+3} + P_{4k+3}*G_{4k+2} + P_{4k+3}*P_{4k+2}*G_{4k+1}
       + P_{4k+3}*P_{4k+2}*P_{4k+1}*G_{4k}
     -- the group generates carry if any bit generates, with all higher bits propagating
```

### 16-bit CLA Structure

Four 4-bit blocks (Block 0 through Block 3). The second-level CLA computes
group carry-ins (C_4, C_8, C_12) from GG and GP of each block:

```
C_4  = GG_0 + GP_0 * C_0
C_8  = GG_1 + GP_1 * GG_0 + GP_1 * GP_0 * C_0
C_12 = GG_2 + GP_2*GG_1 + GP_2*GP_1*GG_0 + GP_2*GP_1*GP_0*C_0
C_16 = GG_3 + GP_3*GG_2 + GP_3*GP_2*GG_1 + GP_3*GP_2*GP_1*GG_0 + GP_3*GP_2*GP_1*GP_0*C_0
```

### Block Diagram

```
         A[15:12] B[15:12]   A[11:8] B[11:8]   A[7:4] B[7:4]   A[3:0] B[3:0]
              |        |          |       |          |      |         |      |
         +----+--------+----+ +---+-------+---+ +----+-----+---+ +---+------+---+
         |  4-bit CLA Blk3 | |  4-bit CLA Blk2 | | 4-bit CLA Blk1 | | 4-bit CLA Blk0 |
         |  G,P,S[15:12]   | |  G,P,S[11:8]    | | G,P,S[7:4]    | | G,P,S[3:0]    |
         +--------+--------+ +-------+---------+ +-------+--------+ +-------+--------+
                  |                  |                    |                  |
              GG3,GP3            GG2,GP2             GG1,GP1            GG0,GP0
                  |                  |                    |                  |
         +--------+------------------+--------------------+------------------+--------+
         |                    Level-2 CLA carry logic                                |
         |    Computes C_4, C_8, C_12, C_16 from GG0-3, GP0-3, C_0               |
         +--------+------------------+--------------------+------------------+--------+
                C_12               C_8                 C_4                C_0
                  |                  |                    |                  |
             (back to Blk3)     (back to Blk2)      (back to Blk1)    (into Blk0)
```

### Gate Delay Analysis — 16-bit Two-Level CLA

```
Stage 1 (1 delay):  Compute bit-level G_i, P_i for all 16 bits in parallel

Stage 2 (2 delays): Compute GG_k and GP_k for each block
                    GG involves 4-wide AND-OR (2 delays for AND terms)

Stage 3 (1 delay):  Level-2 carry OR terms

Stage 4 (1 delay):  AND terms in level-2 carry equations (using pre-computed GG/GP)

Stage 5 (1 delay):  OR level-2 carry terms => C_4, C_8, C_12

Stage 6 (2 delays): Bit-level carry within each block (AND + OR using block carry-in)

Stage 7 (1 delay):  S_i = P_i XOR C_i

Total: 1 + 2 + 1 + 1 + 1 + 2 + 1 = 9 gate delays (16-bit two-level CLA)
RCA comparison: 16 * 2 = 32 gate delays (16-bit RCA)
Speedup: ~3.6x
```

---

## Part 3: Verilog Implementation

### 4-bit CLA Block

```verilog
// 4-bit Carry Lookahead Adder block
// Outputs: sum S[3:0], carry_out, group generate GG, group propagate GP
// Group signals allow cascading into a two-level 16-bit CLA

module cla_4bit (
    input  wire [3:0] A,
    input  wire [3:0] B,
    input  wire       C_in,
    output wire [3:0] S,
    output wire       C_out,
    output wire       GG,     // Group generate
    output wire       GP      // Group propagate
);

    // Stage 1: bit-level generate and propagate (1 gate delay each)
    wire [3:0] G, P;
    assign G = A & B;         // G_i = A_i AND B_i
    assign P = A ^ B;         // P_i = A_i XOR B_i

    // Stage 2+3: carry lookahead equations (expanded, no ripple dependency)
    wire C1, C2, C3, C4;
    assign C1 = G[0] | (P[0] & C_in);
    assign C2 = G[1] | (P[1] & G[0]) | (P[1] & P[0] & C_in);
    assign C3 = G[2] | (P[2] & G[1]) | (P[2] & P[1] & G[0]) | (P[2] & P[1] & P[0] & C_in);
    assign C4 = G[3] | (P[3] & G[2]) | (P[3] & P[2] & G[1]) | (P[3] & P[2] & P[1] & G[0])
                     | (P[3] & P[2] & P[1] & P[0] & C_in);

    // Stage 4: sum bits
    assign S[0] = P[0] ^ C_in;
    assign S[1] = P[1] ^ C1;
    assign S[2] = P[2] ^ C2;
    assign S[3] = P[3] ^ C3;

    assign C_out = C4;

    // Group signals for level-2 CLA
    // GP: all four bits propagate
    assign GP = P[3] & P[2] & P[1] & P[0];
    // GG: group generates a carry (G[3] or carry ripples up from lower generates)
    assign GG = G[3] | (P[3] & G[2]) | (P[3] & P[2] & G[1]) | (P[3] & P[2] & P[1] & G[0]);

endmodule
```

### 16-bit Two-Level CLA

```verilog
// 16-bit Carry Lookahead Adder using four 4-bit CLA blocks
// and a second-level CLA for group carries

module cla_16bit (
    input  wire [15:0] A,
    input  wire [15:0] B,
    input  wire        C_in,
    output wire [15:0] S,
    output wire        C_out,
    output wire        Overflow   // Signed overflow flag
);

    // Intermediate carry-ins for each 4-bit block
    wire C4, C8, C12;

    // Group generate and propagate from each block
    wire GG0, GP0, GG1, GP1, GG2, GP2, GG3, GP3;

    // Instantiate four 4-bit CLA blocks
    // Block 0 receives C_in directly
    cla_4bit blk0 (
        .A(A[3:0]),   .B(B[3:0]),   .C_in(C_in),
        .S(S[3:0]),   .C_out(),     .GG(GG0), .GP(GP0)
    );
    cla_4bit blk1 (
        .A(A[7:4]),   .B(B[7:4]),   .C_in(C4),
        .S(S[7:4]),   .C_out(),     .GG(GG1), .GP(GP1)
    );
    cla_4bit blk2 (
        .A(A[11:8]),  .B(B[11:8]),  .C_in(C8),
        .S(S[11:8]),  .C_out(),     .GG(GG2), .GP(GP2)
    );
    cla_4bit blk3 (
        .A(A[15:12]), .B(B[15:12]), .C_in(C12),
        .S(S[15:12]), .C_out(C_out), .GG(GG3), .GP(GP3)
    );

    // Level-2 CLA: compute group carry-ins C4, C8, C12
    // These mirror the 4-bit CLA equations but operate on GG/GP instead of G/P
    assign C4  = GG0 | (GP0 & C_in);

    assign C8  = GG1 | (GP1 & GG0) | (GP1 & GP0 & C_in);

    assign C12 = GG2 | (GP2 & GG1) | (GP2 & GP1 & GG0) | (GP2 & GP1 & GP0 & C_in);

    // Signed overflow: carry into MSB XOR carry out of MSB
    // Carry into bit 15 is C12 propagated into the top block's internal carry to bit 15
    // Simpler: OVF = A[15] ^ B[15] ^ S[15] ^ C_out  (XOR of all sign-bit carries)
    assign Overflow = A[15] ^ B[15] ^ S[15] ^ C_out;

endmodule
```

### Testbench

```verilog
module tb_cla_16bit;
    reg  [15:0] A, B;
    reg         C_in;
    wire [15:0] S;
    wire        C_out, Overflow;

    cla_16bit dut (.A(A), .B(B), .C_in(C_in), .S(S), .C_out(C_out), .Overflow(Overflow));

    task check;
        input [15:0] a, b;
        input        cin;
        input [16:0] expected; // 17-bit: {C_out, S}
        begin
            A = a; B = b; C_in = cin;
            #10;
            if ({C_out, S} !== expected) begin
                $display("FAIL: A=%0d B=%0d Cin=%0b => got {%0b,%0d}, expected {%0b,%0d}",
                         a, b, cin, C_out, S, expected[16], expected[15:0]);
            end else begin
                $display("PASS: %0d + %0d + %0b = %0d (Cout=%0b)", a, b, cin, S, C_out);
            end
        end
    endtask

    initial begin
        check(16'd0,     16'd0,     1'b0, 17'd0);
        check(16'd1,     16'd1,     1'b0, 17'd2);
        check(16'd255,   16'd1,     1'b0, 17'd256);
        check(16'd65535, 16'd1,     1'b0, 17'h10000); // overflow in unsigned
        check(16'd1000,  16'd2000,  1'b1, 17'd3001);
        check(16'd32767, 16'd1,     1'b0, 17'd32768); // signed overflow: 0x7FFF+1
        $finish;
    end
endmodule
```

---

## Part 4: VHDL Implementation

```vhdl
-- 4-bit Carry Lookahead Adder Block
library ieee;
use ieee.std_logic_1164.all;

entity cla_4bit is
    port (
        A     : in  std_logic_vector(3 downto 0);
        B     : in  std_logic_vector(3 downto 0);
        C_in  : in  std_logic;
        S     : out std_logic_vector(3 downto 0);
        C_out : out std_logic;
        GG    : out std_logic;   -- Group generate
        GP    : out std_logic    -- Group propagate
    );
end entity cla_4bit;

architecture rtl of cla_4bit is
    signal G, P         : std_logic_vector(3 downto 0);
    signal C1, C2, C3, C4 : std_logic;
begin
    -- Bit-level generate and propagate
    G <= A and B;
    P <= A xor B;

    -- Carry lookahead equations
    C1 <= G(0) or (P(0) and C_in);
    C2 <= G(1) or (P(1) and G(0)) or (P(1) and P(0) and C_in);
    C3 <= G(2) or (P(2) and G(1)) or (P(2) and P(1) and G(0))
              or (P(2) and P(1) and P(0) and C_in);
    C4 <= G(3) or (P(3) and G(2)) or (P(3) and P(2) and G(1))
              or (P(3) and P(2) and P(1) and G(0))
              or (P(3) and P(2) and P(1) and P(0) and C_in);

    -- Sum outputs
    S(0) <= P(0) xor C_in;
    S(1) <= P(1) xor C1;
    S(2) <= P(2) xor C2;
    S(3) <= P(3) xor C3;

    C_out <= C4;

    -- Group generate and propagate
    GG <= G(3) or (P(3) and G(2)) or (P(3) and P(2) and G(1))
              or (P(3) and P(2) and P(1) and G(0));
    GP <= P(3) and P(2) and P(1) and P(0);

end architecture rtl;


-- 16-bit Two-Level CLA
library ieee;
use ieee.std_logic_1164.all;

entity cla_16bit is
    port (
        A        : in  std_logic_vector(15 downto 0);
        B        : in  std_logic_vector(15 downto 0);
        C_in     : in  std_logic;
        S        : out std_logic_vector(15 downto 0);
        C_out    : out std_logic;
        Overflow : out std_logic
    );
end entity cla_16bit;

architecture structural of cla_16bit is
    component cla_4bit
        port (
            A     : in  std_logic_vector(3 downto 0);
            B     : in  std_logic_vector(3 downto 0);
            C_in  : in  std_logic;
            S     : out std_logic_vector(3 downto 0);
            C_out : out std_logic;
            GG    : out std_logic;
            GP    : out std_logic
        );
    end component;

    signal C4, C8, C12            : std_logic;
    signal GG0, GP0               : std_logic;
    signal GG1, GP1               : std_logic;
    signal GG2, GP2               : std_logic;
    signal GG3, GP3               : std_logic;
    signal S_int                  : std_logic_vector(15 downto 0);
    signal cout_int               : std_logic;
begin
    -- Four 4-bit CLA blocks
    blk0 : cla_4bit port map (A(3 downto 0),   B(3 downto 0),   C_in, S_int(3 downto 0),
                               open, GG0, GP0);
    blk1 : cla_4bit port map (A(7 downto 4),   B(7 downto 4),   C4,   S_int(7 downto 4),
                               open, GG1, GP1);
    blk2 : cla_4bit port map (A(11 downto 8),  B(11 downto 8),  C8,   S_int(11 downto 8),
                               open, GG2, GP2);
    blk3 : cla_4bit port map (A(15 downto 12), B(15 downto 12), C12,  S_int(15 downto 12),
                               cout_int, GG3, GP3);

    -- Level-2 carry lookahead
    C4  <= GG0 or (GP0 and C_in);
    C8  <= GG1 or (GP1 and GG0) or (GP1 and GP0 and C_in);
    C12 <= GG2 or (GP2 and GG1) or (GP2 and GP1 and GG0) or (GP2 and GP1 and GP0 and C_in);

    S        <= S_int;
    C_out    <= cout_int;
    Overflow <= A(15) xor B(15) xor S_int(15) xor cout_int;

end architecture structural;
```

---

## Summary: CLA vs RCA Delay Comparison

| Adder Type         | 4-bit Delay  | 16-bit Delay | 64-bit Delay |
|--------------------|--------------|--------------|--------------|
| Ripple Carry (RCA) | 8 gate delays| 32 gate delays| 128 gate delays|
| Single-level CLA   | 5 gate delays| Not practical (wide AND/OR) | Not practical |
| Two-level CLA      | —            | ~9 gate delays| ~13 gate delays|
| Four-level CLA     | —            | —            | ~17 gate delays|

**Key insight:** CLA delays grow logarithmically with word width because each additional
hierarchical level adds only a fixed number of gate stages. A 64-bit CLA needs three or
four hierarchical levels (4-16-64 or 4-4-4-64) but the delay grows far slower than the
linear growth of an RCA.

**Common interview mistakes:**
1. Claiming CLA eliminates all carry delay — it does not. Each level still has gate delays;
   the improvement is that delays grow as O(log N) rather than O(N).
2. Confusing group generate (GG) with bit-level generate (G). GG accounts for carry
   propagation through the entire block, not just one bit.
3. Forgetting that the final sum computation (S_i = P_i XOR C_i) still depends on
   the carry result — this adds one gate delay after the carry computation.
