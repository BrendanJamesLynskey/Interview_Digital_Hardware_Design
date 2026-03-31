# Arithmetic Circuits

## Prerequisites
- Boolean algebra and basic gates
- 2's complement representation
- Carry propagation concepts

---

## Concept Reference

### Adder Taxonomy

```
Half Adder:   S = A XOR B,          C_out = A AND B
Full Adder:   S = A XOR B XOR C_in, C_out = majority(A,B,C_in)
Ripple Carry: Chain N full adders — carry propagates serially
CLA:          Generate/propagate logic computes all carries in O(log N)
Carry Select: Pre-compute both C_in=0 and C_in=1 results, MUX on actual carry
```

### Generate and Propagate Signals

For bit position i with inputs A_i, B_i, carry-in C_i:
```
G_i = A_i · B_i            (generate: always produces carry-out)
P_i = A_i XOR B_i          (propagate: passes carry-in to carry-out)
S_i = P_i XOR C_i          (sum bit)
C_{i+1} = G_i + P_i · C_i  (carry recurrence)
```

### 2's Complement

- N-bit 2's complement range: -2^(N-1) to 2^(N-1) - 1
- Negate: invert all bits, add 1
- Subtraction A - B: compute A + (~B) + 1
- Overflow detection: C_out XOR C_{N-1} (carry out of MSB XOR carry into MSB)

### Booth's Algorithm (Radix-2)

For signed multiplication of multiplicand M by multiplier Q (N bits each):
- Examine 2-bit groups: {Q[i], Q[i-1]} where Q[-1] = 0 (initial)
- {0,0} or {1,1}: no operation (0 · M)
- {0,1}: add M (transition 0→1)
- {1,0}: subtract M (transition 1→0)
- Repeat for N steps, with arithmetic right-shift of accumulator each step

---

## Tier 1 — Fundamentals

### Question F1
**Design a half adder and full adder. Write the Boolean expressions, truth tables, and draw gate-level schematics.**

**Answer:**

**Half Adder (HA):** Adds two 1-bit inputs, produces Sum and Carry-out. No carry-in.

| A | B | Sum | Cout |
|---|---|-----|------|
| 0 | 0 |  0  |  0   |
| 0 | 1 |  1  |  0   |
| 1 | 0 |  1  |  0   |
| 1 | 1 |  0  |  1   |

```
Sum  = A XOR B
Cout = A AND B
```

Gate schematic:
```
A ---+--[XOR]--- Sum
B ---+
     |--[AND]--- Cout
```

**Full Adder (FA):** Adds three 1-bit inputs (A, B, Cin), produces Sum and Cout.

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 |  0  |  0  |  0   |
| 0 | 0 |  1  |  1  |  0   |
| 0 | 1 |  0  |  1  |  0   |
| 0 | 1 |  1  |  0  |  1   |
| 1 | 0 |  0  |  1  |  0   |
| 1 | 0 |  1  |  0  |  1   |
| 1 | 1 |  0  |  0  |  1   |
| 1 | 1 |  1  |  1  |  1   |

```
Sum  = A XOR B XOR Cin
Cout = (A AND B) OR (B AND Cin) OR (A AND Cin)
     = AB + BCin + ACin
     = majority(A, B, Cin)
```

Gate schematic (two half-adders + OR):
```
A ---[HA1]--- S1 ---[HA2]--- Sum
B ---      |        Cin ---
           |
           Cout1 ---[OR]--- Cout
                    Cout2 --
```

where HA1 computes S1=A XOR B, Cout1=AB; HA2 computes Sum=S1 XOR Cin, Cout2=S1·Cin; and Cout = Cout1 OR Cout2.

**Why the OR in Cout is valid:** Cout1 and Cout2 cannot BOTH be 1 simultaneously (that would require A=B=Cin=1, but then Cout1=AB=1 and Cout2=S1·Cin=(A XOR B)·1 = 0·1=0). So the OR can be replaced with an XOR without changing the result — some implementations use two XOR + two AND gates for the FA to minimise gate types.

---

### Question F2
**Describe a ripple-carry adder (RCA). What is its propagation delay for an N-bit addition? Where is it used and why?**

**Answer:**

An N-bit ripple-carry adder chains N full adders in series:

```
A[0] B[0]        A[1] B[1]        A[2] B[2]        A[3] B[3]
  |    |            |    |            |    |            |    |
  v    v            v    v            v    v            v    v
[FA_0]------C1-->[FA_1]------C2-->[FA_2]------C3-->[FA_3]------> Cout
  |                  |                  |                  |
S[0]               S[1]               S[2]               S[3]
```

Cin of FA_0 = 0 (or 1 for subtraction).

**Propagation delay:**

The critical path is the carry chain: carry must ripple through all N full adders before the MSB can produce its final output.

```
t_RCA = t_FA_carry × N
```

where t_FA_carry is the carry propagation delay through a single full adder (typically 2 gate delays for an AND + OR implementation, or 1 XOR + 1 AND delay for CMOS-optimised implementations).

Example: For a 32-bit RCA with t_FA_carry = 2 gate delays:
t_RCA = 2 × 32 = 64 gate delays

**Versus carry lookahead adder (CLA):** A 32-bit CLA with 4-bit blocks runs in approximately 4-5 gate delays for the carry computation (logarithmic depth), plus ~3 gate delays for the sum, totalling ~8 gate delays — 8× faster than the RCA.

**When RCA is used:**
1. **Low-power embedded systems**: The RCA uses minimal area (just N full adders, no extra carry logic). When speed is not critical, the area/power saving is significant.
2. **Short word lengths**: For 4-bit or 8-bit adders, the ripple delay (8-16 gate delays) may be acceptable relative to the cycle time.
3. **Within CLA blocks**: Even a CLA adder uses a short RCA internally for the final sum computation.
4. **Educational / prototype**: Simple structure, easy to understand and verify.

---

### Question F3
**How is subtraction A - B performed in hardware using 2's complement? Show the circuit modification required for an adder to support subtraction.**

**Answer:**

**2's complement subtraction:**

To compute A - B, we observe:
```
A - B = A + (-B) = A + (~B + 1) = A + ~B + 1
```

where ~B is the bitwise complement of B (invert all bits).

**Circuit modification:**

Add an XOR gate on each B input, controlled by a subtract signal (SUB):
- When SUB=0: XOR passes B unchanged — implements A + B
- When SUB=1: XOR inverts B to ~B — implements A + ~B

Set Cin = SUB to add 1 when subtracting:
- When SUB=0: Cin=0, result = A + B ✓
- When SUB=1: Cin=1, result = A + ~B + 1 = A - B ✓

```
A[3:0] -------> [4-bit Adder] --------> Result[3:0]
B[3:0] -+                               Cout
        |
SUB ----+---> [XOR gates, 4×] ---> B_in[3:0]
  |
  +---------------------------------------------> Cin
```

**VHDL implementation:**

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity add_sub is
    generic (N : integer := 8);
    port (
        A   : in  std_logic_vector(N-1 downto 0);
        B   : in  std_logic_vector(N-1 downto 0);
        SUB : in  std_logic;   -- 0 = add, 1 = subtract
        S   : out std_logic_vector(N-1 downto 0);
        Cout: out std_logic;
        OVF : out std_logic    -- signed overflow
    );
end entity;

architecture rtl of add_sub is
    signal B_in   : std_logic_vector(N-1 downto 0);
    signal result : std_logic_vector(N downto 0);  -- N+1 bits to capture carry
begin
    -- XOR with SUB to selectively invert B
    B_in <= B xor (others => SUB);

    -- N+1 bit addition to detect carry-out
    result <= std_logic_vector(
        ('0' & unsigned(A)) + ('0' & unsigned(B_in)) + unsigned'("" & SUB)
    );

    S    <= result(N-1 downto 0);
    Cout <= result(N);
    -- Signed overflow: carry into MSB XOR carry out of MSB
    OVF  <= result(N) xor result(N-1) xor A(N-1) xor B_in(N-1);
end architecture;
```

**Overflow detection:**

For signed arithmetic, overflow occurs when the result exceeds the representable range. Overflow = carry INTO MSB XOR carry OUT OF MSB:
```
OVF = C_{N-1} XOR C_N
    = (carry into sign bit) XOR (carry out of sign bit)
```

Alternative: OVF = A[N-1] XOR B_eff[N-1] XOR S[N-1] XOR Cout
where B_eff = B (add) or ~B (subtract).

Simpler: OVF = (A[N-1] == B_eff[N-1]) AND (S[N-1] != A[N-1])
- Two positive numbers summed to a negative result → overflow
- Two negative numbers summed to a positive result → overflow

---

### Question F4
**Design a 4-bit magnitude comparator. What are its three outputs and how are they computed?**

**Answer:**

A magnitude comparator for 4-bit unsigned values A[3:0] and B[3:0] produces three outputs:
- GT: A > B
- EQ: A = B
- LT: A < B

Note: LT = NOT(GT) AND NOT(EQ), so only two independent outputs are truly needed, but all three are provided for convenience.

**Algorithm:** Compare bit-by-bit from MSB to LSB. Higher bits have priority.

```
EQ = (A[3] XNOR B[3]) AND (A[2] XNOR B[2]) AND (A[1] XNOR B[1]) AND (A[0] XNOR B[0])
```

For GT, use the following cascade:
```
GT[3] = A[3] AND B[3]'                    (MSB comparison)
GT[2] = (A[3] XNOR B[3]) AND A[2] AND B[2]'
GT[1] = (A[3] XNOR B[3]) AND (A[2] XNOR B[2]) AND A[1] AND B[1]'
GT[0] = (A[3] XNOR B[3]) AND (A[2] XNOR B[2]) AND (A[1] XNOR B[1]) AND A[0] AND B[0]'

GT = GT[3] OR GT[2] OR GT[1] OR GT[0]
```

**Simplified using E_i (equality down to bit i):**

Define running equality:
```
E3 = A[3] XNOR B[3]
E2 = E3 AND (A[2] XNOR B[2])
E1 = E2 AND (A[1] XNOR B[1])
E0 = E1 AND (A[0] XNOR B[0])
EQ = E0
```

Then:
```
GT = (A[3] AND B[3]') OR
     (E3 AND A[2] AND B[2]') OR
     (E2 AND A[1] AND B[1]') OR
     (E1 AND A[0] AND B[0]')
LT = (A[3]' AND B[3]) OR
     (E3 AND A[2]' AND B[2]) OR
     (E2 AND A[1]' AND B[1]) OR
     (E1 AND A[0]' AND B[0])
```

**Cascade for wider comparators:** A 16-bit comparator from four 4-bit comparators:
- Feed GT_high, EQ_high, LT_high outputs from the MSB group to enable/gate the lower groups
- Final EQ = EQ3 AND EQ2 AND EQ1 AND EQ0 (all groups equal)
- Final GT = GT3 OR (EQ3 AND GT2) OR (EQ3 AND EQ2 AND GT1) OR (EQ3 AND EQ2 AND EQ1 AND GT0)

**Common mistake:** Using subtraction for comparison is tempting but tricky: A - B being positive doesn't mean A > B for signed numbers (overflow can occur). The direct comparison approach above is unambiguous.

---

### Question F5
**Explain the Booth encoding table for radix-2 Booth's algorithm. Why does it reduce the number of partial products for signed multiplication?**

**Answer:**

**Booth's algorithm motivation:**

Standard shift-and-add multiplication of an N-bit multiplicand M by an N-bit multiplier Q requires N partial products (one per bit of Q). For two's complement signed multiplication, handling sign extension of the multiplicand makes the naive approach messy.

Booth's insight: instead of examining each bit of Q individually, examine overlapping pairs {Q[i], Q[i-1]} (where Q[-1] = 0). The pair encodes a SIGNED digit in {-1, 0, +1}:

**Radix-2 Booth encoding table:**

| Q[i] | Q[i-1] | Action | Value |
|------|--------|--------|-------|
|  0   |   0    | 0 · M  |   0   |
|  0   |   1    | +1 · M |  +M   |
|  1   |   0    | -1 · M |  -M   |
|  1   |   1    | 0 · M  |   0   |

**Explanation:**
- 00 → a string of zeros: no transition, contributes 0
- 11 → a string of ones: no transition (interior of a 2's complement run), contributes 0
- 01 → rising edge (start of a run of 1s): ADD M
- 10 → falling edge (end of a run of 1s): SUBTRACT M

**Why it works:** In 2's complement, a string of consecutive 1s from bit position j to bit position k represents -2^k + 2^(k-1) + ... + 2^j = -2^k + 2^j - 1... Actually, Booth's algorithm exploits the recoding:
```
...0 1 1 1 1 0... = ...0 1 0 0 0 -1...  (transition encoding)
```
A run of k ones is replaced by a subtract at the end and an add at the start. For sparse 1-patterns in Q, Booth reduces the partial product count.

**Signed multiplication correctness:**

For 2's complement numbers, the MSB contributes negatively. Booth's algorithm naturally handles this: when Q[N-1]=1 (negative number), the MSB pair {Q[N-1], Q[N-2]} produces -M if Q[N-2]=0, which correctly accounts for the sign.

**Average reduction:** On average, Booth's algorithm reduces partial products by ~50% compared to sign-and-magnitude (since about half of all 2-bit pairs are 00 or 11, contributing 0). In the worst case (alternating 0101...), every pair is non-zero — no reduction.

**Common mistake:** Forgetting Q[-1] = 0 for the initial step. This is the fictitious bit appended to the right of the multiplier to properly handle the LSB case.

---

## Tier 2 — Intermediate

### Question I1
**Derive the carry lookahead equations for a 4-bit CLA adder. Compare the delay to a 4-bit RCA.**

**Answer:**

Define for each bit position i:
```
G_i = A_i · B_i         (Generate: carry produced regardless of carry-in)
P_i = A_i XOR B_i       (Propagate: carry-in will propagate to carry-out)
```

Note: some texts define P_i = A_i + B_i (OR, not XOR). The OR version is used in the carry logic; the XOR version is used for the sum. Here we use P_i = A_i XOR B_i for consistency (since P_i AND C_i = C_i when P_i=1, and this correctly propagates).

**Carry recurrence:** C_{i+1} = G_i + P_i · C_i

Expanding (with C_0 = Cin):

```
C_1 = G_0 + P_0 · C_0

C_2 = G_1 + P_1 · C_1
    = G_1 + P_1 · (G_0 + P_0 · C_0)
    = G_1 + P_1·G_0 + P_1·P_0·C_0

C_3 = G_2 + P_2 · C_2
    = G_2 + P_2·G_1 + P_2·P_1·G_0 + P_2·P_1·P_0·C_0

C_4 = G_3 + P_3 · C_3
    = G_3 + P_3·G_2 + P_3·P_2·G_1 + P_3·P_2·P_1·G_0 + P_3·P_2·P_1·P_0·C_0
```

Each carry C_{i+1} is a function ONLY of G[3:0], P[3:0], and C_0 — computed in parallel, not sequentially.

**Sum bits:** S_i = P_i XOR C_i (for all i simultaneously once C_i is known)

**Delay analysis:**

| Stage | Operation | Delay |
|-------|-----------|-------|
| G_i, P_i computation | AND, XOR | 1 gate delay |
| C_1 through C_4 | 2-level AND-OR | 2 gate delays |
| Sum bits S_i | XOR with carries | 1 gate delay |
| **Total CLA** | | **4 gate delays** |

**RCA comparison (4-bit):**

| Stage | RCA delay |
|-------|-----------|
| Carry through 4 FAs | 4 × 2 = 8 gate delays |
| Last sum | 1 gate delay |
| **Total RCA** | **~9 gate delays** |

**CLA is approximately 2× faster for 4 bits.** The advantage grows for wider adders:
- 16-bit RCA: ~33 gate delays
- 16-bit CLA (using 4-bit CLA blocks with group G/P): ~8-10 gate delays

**Area cost:** CLA requires additional AND-OR gates for carry computation. The C_4 expression alone has 5 terms. For 16-bit CLA with group propagation, the hardware cost increases but remains manageable.

---

### Question I2
**Describe the carry-select adder. Show how it achieves lower delay than RCA with moderate area overhead.**

**Answer:**

**Carry-Select Adder (CSA) concept:**

Instead of waiting for the carry-in to arrive before computing a sum, precompute BOTH possible results (for carry-in=0 and carry-in=1) and MUX between them using the actual carry-in once it arrives.

**Architecture for a 16-bit carry-select adder:**

Split into 4 groups of 4 bits each.

Group 0 (bits 0-3): Standard 4-bit RCA with C_in=0.

Group 1 (bits 4-7): TWO 4-bit RCAs running in parallel:
- RCA_1a: computes Sum[7:4] and Cout1a assuming C_in=0
- RCA_1b: computes Sum[7:4] and Cout1b assuming C_in=1
- MUX selects between them based on actual carry C_4 from group 0

Group 2 (bits 8-11): Similarly, two RCAs precompute for both cases.
Group 3 (bits 12-15): Similarly.

**Timing diagram:**

```
Time:  0      t_4    t_4+t_mux   t_4+2*t_mux  t_4+3*t_mux
       |       |        |             |              |
Grp 0: [RCA_0] -> C4
                    |
Grp 1: [RCA_1a (cin=0)] \
       [RCA_1b (cin=1)] -> [MUX] -> S[7:4], C8
                                        |
Grp 2: [RCA_2a (cin=0)] \              |
       [RCA_2b (cin=1)] -> [MUX] -> S[11:8], C12
                                                |
Grp 3: [RCA_3a (cin=0)] \                      |
       [RCA_3b (cin=1)] -> [MUX] -> S[15:12], C16
```

**Delay analysis:**

Groups 1, 2, 3 compute both RCA results in parallel with Group 0's computation. The critical path is:
```
t_CSA = t_group0_RCA + N_groups × t_mux
      = (4 × t_FA_carry) + 3 × t_mux
      = 8 + 3 ≈ 11 gate delays (vs 33 for RCA, ~8 for full CLA)
```

**Area cost:**

Each of groups 1-3 requires 2× the adder hardware (two RCAs per group). Total adders: 1 (group 0) + 2×3 (groups 1-3) = 7 four-bit RCAs, plus 3 MUX groups.

Compare to 4 RCAs for a plain 16-bit RCA — approximately 1.75× the adder area.

**Variable group sizes:** An optimised carry-select adder uses increasing group sizes to equalise the delay of each MUX stage. Group 0 has k bits, group 1 has k+1 bits, etc. This is because each successive MUX stage adds t_mux to the critical path, so the succeeding group can "afford" more bits (and more RCA delay) before the MUX resolves.

**Verilog (simplified 8-bit carry-select adder):**

```verilog
module carry_select_8bit (
    input  [7:0] A, B,
    input        Cin,
    output [7:0] S,
    output       Cout
);
    // Lower 4 bits: standard ripple
    wire [4:0] lower;
    assign lower = {1'b0, A[3:0]} + {1'b0, B[3:0]} + Cin;
    wire c4 = lower[4];

    // Upper 4 bits: precompute for Cin=0 and Cin=1
    wire [4:0] upper0, upper1;
    assign upper0 = {1'b0, A[7:4]} + {1'b0, B[7:4]} + 1'b0;
    assign upper1 = {1'b0, A[7:4]} + {1'b0, B[7:4]} + 1'b1;

    // Select based on actual carry from lower half
    assign S    = {(c4 ? upper1[3:0] : upper0[3:0]), lower[3:0]};
    assign Cout =  c4 ? upper1[4]    : upper0[4];
endmodule
```

---

### Question I3
**Walk through a complete 4×4 unsigned multiplication using an array (partial-product) multiplier. Show all partial products and the summation tree.**

**Answer:**

Multiply A[3:0] by B[3:0] to get an 8-bit product P[7:0].

Let A = 1011 (decimal 11) and B = 0110 (decimal 6). Expected result: 66 = 01000010.

**Step 1: Generate partial products.**

Each partial product PP_j = A × B[j] (shifted left by j):

```
       A = 1011
     × B = 0110
     --------
PP_0 = A × B[0] = 1011 × 0 = 00000000   (B[0]=0, all zeros)
PP_1 = A × B[1] = 1011 × 1 = 00010110   (A shifted left 1)
PP_2 = A × B[2] = 1011 × 1 = 00101100   (A shifted left 2)
PP_3 = A × B[3] = 1011 × 0 = 00000000   (B[3]=0, all zeros)
```

Each PP_j[i] = A[i] AND B[j].

**Step 2: Align and sum.**

```
Bit position:  7  6  5  4  3  2  1  0

PP_0:          0  0  0  0  1  0  1  1   (A × B[0], not shifted)
PP_1:          0  0  0  1  0  1  1  0   (A × B[1], shifted left 1)
PP_2:          0  0  1  0  1  1  0  0   (A × B[2], shifted left 2)
PP_3:          0  1  0  1  1  0  0  0   (A × B[3], shifted left 3)

Wait: B[0]=0, B[1]=1, B[2]=1, B[3]=0.

PP_0 = 0:   all zeros
PP_1 = 1:   A<<1 = 10110 = 0  0  0  1  0  1  1  0
PP_2 = 1:   A<<2 = 101100 = 0  0  1  0  1  1  0  0
PP_3 = 0:   all zeros
```

Sum:
```
        7  6  5  4  3  2  1  0
PP_1:   0  0  0  1  0  1  1  0
PP_2:   0  0  1  0  1  1  0  0
       +-------------------------
        0  1  0  0  0  0  1  0  = 0x42 = 66 ✓
```

**Hardware: 4×4 array multiplier structure**

```
AND gates for partial products (16 total: PP[i][j] = A[i] AND B[j]):

         PP[3][3] PP[2][3] PP[1][3] PP[0][3]   <- B[3] row
         PP[3][2] PP[2][2] PP[1][2] PP[0][2]   <- B[2] row
         PP[3][1] PP[2][1] PP[1][1] PP[0][1]   <- B[1] row
         PP[3][0] PP[2][0] PP[1][0] PP[0][0]   <- B[0] row (no shift)

Summation tree (using full adders):

Row 0 (B[0] row): P[0] = PP[0][0] (no carry needed)

Row 1: FA sums PP[j][1] with PP[j-1][0] for each column, producing intermediate sum and carry.

...
Final: the last row of adders produces P[7:0].
```

**Delay:** For N×N array multiplier: O(N) full adder delays (ripple through the adder array rows), plus a final carry-propagate adder. For 4×4: ~6 FA delays.

**Area:** N^2 AND gates + approximately N^2 half/full adders.

---

### Question I4
**What is a carry-save adder (CSA) and how does it speed up summation of many partial products in a multiplier?**

**Answer:**

A **carry-save adder (CSA)** takes THREE N-bit inputs A, B, C and produces TWO N-bit outputs: a Sum vector S and a Carry vector C_out — WITHOUT performing a final carry-propagate addition. Each column is processed independently by a full adder:

```
S[i]     = A[i] XOR B[i] XOR C[i]
C_out[i] = majority(A[i], B[i], C[i])  (carry goes to column i+1 of NEXT level)
```

Note that S and C_out are NOT yet combined into a final sum — the carry is "saved" rather than propagated.

**Why this is fast:** A CSA reduces 3 inputs to 2 outputs in ONE full-adder delay, regardless of the word width N. There is no carry chain — each bit position is processed independently.

**Application to multiplication (Wallace Tree):**

To multiply two 8-bit numbers, you have 8 partial products. A Wallace tree uses CSAs to reduce them to 2 outputs in O(log(N)) stages, then performs one final carry-propagate addition (CPA):

**8 partial products → Wallace tree reduction:**

```
Stage 1 (CSAs reduce 8 PPs to 6 "numbers"):
  CSA(PP0, PP1, PP2) -> (S1, C1)    3->2
  CSA(PP3, PP4, PP5) -> (S2, C2)    3->2
  Carry forward: PP6, PP7           2 unchanged
  Result: 6 vectors: S1,C1,S2,C2,PP6,PP7

Stage 2 (6 -> 4):
  CSA(S1, C1, S2) -> (S3, C3)
  CSA(C2, PP6, PP7) -> (S4, C4)
  Result: 4 vectors: S3,C3,S4,C4

Stage 3 (4 -> 3):
  CSA(S3, C3, S4) -> (S5, C5)
  Result: 3 vectors: S5, C5, C4

Stage 4 (3 -> 2):
  CSA(S5, C5, C4) -> (S6, C6)
  Result: 2 vectors: S6, C6

Final stage: CPA(S6, C6) -> Final product
```

**Delay:** O(log N) CSA stages × 1 FA delay + 1 CPA delay
For 8-bit multiplication: ~4 CSA stages + 1 × 16-bit CPA delay

**Compare to array multiplier:** Array multiplier: O(N) delays. Wallace tree: O(log N) delays. For N=64, this is 64 vs 6 — roughly 10× faster.

**Dadda multiplier:** A variant of the Wallace tree that minimises the number of full adders used (optimal reduction schedule), at the cost of slightly more complex wiring. Used in high-performance multiplier designs.

---

## Tier 3 — Advanced

### Question A1
**Derive carry lookahead equations for a 16-bit adder using 4-bit CLA blocks and group generate/propagate. Analyse the total delay.**

**Answer:**

**Two-level CLA architecture:**

A 16-bit CLA is built from four 4-bit CLA blocks (bits 0-3, 4-7, 8-11, 12-15), connected by a **group carry lookahead** unit (GCLA).

**Level 1 — 4-bit CLA block signals:**

Each 4-bit block generates group generate (GG) and group propagate (GP) signals:

For block 0 (bits 0-3), with individual signals g_i = G_i, p_i = P_i:

```
GG_0 = g3 + p3·g2 + p3·p2·g1 + p3·p2·p1·g0
GP_0 = p3·p2·p1·p0
```

Interpretation:
- GG_0 = 1 if the 4-bit block generates a carry out, regardless of carry in
- GP_0 = 1 if the 4-bit block propagates carry in to carry out (all bits propagate)

Similarly define GG_1, GP_1 (block 1, bits 4-7), GG_2, GP_2 (block 2, bits 8-11), GG_3, GP_3 (block 3, bits 12-15).

**Level 2 — Group carry lookahead:**

The inter-block carry equations are:
```
C_4  = GG_0 + GP_0 · C_0
C_8  = GG_1 + GP_1 · C_4
     = GG_1 + GP_1·GG_0 + GP_1·GP_0·C_0

C_12 = GG_2 + GP_2·GG_1 + GP_2·GP_1·GG_0 + GP_2·GP_1·GP_0·C_0

C_16 = GG_3 + GP_3·GG_2 + GP_3·GP_2·GG_1 + GP_3·GP_2·GP_1·GG_0
              + GP_3·GP_2·GP_1·GP_0·C_0
```

Each C_{4k} is computed simultaneously by the GCLA in 2 gate delays (AND-OR structure), just like a 4-bit CLA.

**Total delay breakdown:**

| Stage | Operation | Cumulative Delay |
|-------|-----------|-----------------|
| 1. Compute G_i, P_i from A_i, B_i | 1 AND, 1 XOR | 1 gate |
| 2. Compute GG_k, GP_k (4-bit CLA) | 2-level AND-OR | 2 gates |
| 3. Compute inter-block carries C_4,C_8,C_12,C_16 (GCLA) | 2-level AND-OR | 2 gates |
| 4. Distribute carries to within-block carry logic | Direct wire | +0 gates |
| 5. Compute intra-block carries C_1,C_2,C_3 etc. | 2-level AND-OR | +2 gates |
| 6. Compute sum bits S_i = P_i XOR C_i | XOR | +1 gate |
| **Total** | | **~8 gate delays** |

Note: Steps 2 and 5 can overlap partially. In an optimised implementation, total delay is 6-8 gate delays for 16-bit CLA, versus 32+ gate delays for 16-bit RCA.

**Verilog for 4-bit CLA block:**

```verilog
module cla_4bit (
    input  [3:0] A, B,
    input        Cin,
    output [3:0] S,
    output       Cout,
    output       GG,   // group generate
    output       GP    // group propagate
);
    wire [3:0] G, P;
    wire [4:0] C;

    assign G = A & B;           // generate
    assign P = A ^ B;           // propagate

    assign C[0] = Cin;
    // Carry lookahead
    assign C[1] = G[0] | (P[0] & C[0]);
    assign C[2] = G[1] | (P[1] & G[0]) | (P[1] & P[0] & C[0]);
    assign C[3] = G[2] | (P[2] & G[1]) | (P[2] & P[1] & G[0]) |
                  (P[2] & P[1] & P[0] & C[0]);
    assign C[4] = G[3] | (P[3] & G[2]) | (P[3] & P[2] & G[1]) |
                  (P[3] & P[2] & P[1] & G[0]) |
                  (P[3] & P[2] & P[1] & P[0] & C[0]);

    assign S    = P ^ C[3:0];  // sum bits
    assign Cout = C[4];
    assign GG   = G[3] | (P[3] & G[2]) | (P[3] & P[2] & G[1]) |
                  (P[3] & P[2] & P[1] & G[0]);  // GG = C4 with Cin=0
    assign GP   = P[3] & P[2] & P[1] & P[0];
endmodule
```

---

### Question A2
**Describe Modified Booth encoding (radix-4). How does it reduce partial products compared to radix-2 Booth? Work through a numerical example.**

**Answer:**

**Radix-4 Booth (Modified Booth) motivation:**

Radix-2 Booth examines 2-bit windows with 1-bit overlap, producing at most N partial products for an N-bit multiplier. Modified Booth examines 3-bit windows with 1-bit overlap, producing at most N/2 partial products — halving the summation tree.

**Radix-4 Booth encoding table:**

Examine triple {Q[2i+1], Q[2i], Q[2i-1]} for i = 0, 1, ..., N/2-1:

| Q[2i+1] | Q[2i] | Q[2i-1] | Value | Action |
|---------|-------|---------|-------|--------|
|    0    |   0   |    0    |   0   | 0 (no add) |
|    0    |   0   |    1    |  +1   | +M |
|    0    |   1   |    0    |  +1   | +M |
|    0    |   1   |    1    |  +2   | +2M (left-shift M by 1) |
|    1    |   0   |    0    |  -2   | -2M |
|    1    |   0   |    1    |  -1   | -M |
|    1    |   1   |    0    |  -1   | -M |
|    1    |   1   |    1    |   0   | 0 (no add) |

**Pattern explanation:**
- The 3-bit pattern encodes a signed digit in {-2, -1, 0, +1, +2}
- +2M is implemented as a 1-bit left-shift of M (cheap in hardware — just wire shift)
- -M is the 2's complement negation of M (one's complement + 1)
- -2M is the 2's complement of (M shifted left 1)

**Partial product count:** For an N-bit multiplier, radix-4 Booth produces N/2 partial products (examining N/2 windows of 3 bits, stepping by 2 bits at a time).

**Numerical example: 8 × 6 in 4-bit signed (but using 8-bit to avoid overflow)**

Let M = 0110 (= +6), Q = 1000 (= -8 in 4-bit 2's complement).

Extend Q to 5 bits with Q[-1]=0: Q = 01000 (extended MSB to maintain sign... wait:

Actually, for 4-bit Q=1000 (-8 in 2's complement):
Extend to allow grouping: append Q[-1]=0: {Q[3],Q[2],Q[1],Q[0],Q[-1]} = {1,0,0,0,0}

Group 0: {Q[1], Q[0], Q[-1]} = {0, 0, 0} → value 0 → PP_0 = 0
Group 1: {Q[3], Q[2], Q[1]} = {1, 0, 0} → value -2 → PP_1 = -2M << 2 = -2 × 6 × 4 = -48

Product = PP_0 + PP_1 = 0 + (-48) = -48

Check: 6 × (-8) = -48 ✓

**Advantages of Modified Booth:**
1. Half as many partial products as radix-2 Booth → smaller adder tree
2. Handles signed multiplication natively
3. The set of operations {0, ±M, ±2M} is small — 2M requires only a wire shift, -M requires a bit inversion + increment (managed at the partial product addition stage)

**Hardware cost of Modified Booth:**
- Encoder: small combinational circuit per 3-bit group
- Partial product generators: 5 possible values per group (0, +M, -M, +2M, -2M)
- Complement generation: -M = ~M + 1. The "+1" is handled by incorporating the correction into the final CPA, not per partial product (this is a common implementation optimisation)

**Common mistake:** Forgetting to handle the sign extension of partial products properly. Since partial products are signed and of different widths (the shifted +2M is wider), sign extension is needed before they are added in the Wallace/Dadda tree.

---

### Question A3
**Design and analyse an N-bit ALU supporting: ADD, SUB, AND, OR, XOR, NOR, SLT (set-less-than). Include the control logic table and overflow detection.**

**Answer:**

**ALU operation table:**

| ALUop[2:0] | Operation | Function |
|------------|-----------|----------|
| 000 | AND | A AND B |
| 001 | OR  | A OR B  |
| 010 | ADD | A + B   |
| 011 | XOR | A XOR B |
| 100 | NOR | A NOR B |
| 101 | — (unused) | — |
| 110 | SUB | A - B   |
| 111 | SLT | (A < B) ? 1 : 0 |

**Architecture:**

```
         A[N-1:0]   B[N-1:0]
              |          |
      +-------+----------+-------+
      |                          |
   [AND] [OR] [XOR] [NOR]  [ADD/SUB unit]
      |    |    |     |         |
      +----+----+-----+----+----+
                           |
                       [MUX_4 (ALUop selects result)]
                           |
                        Result[N-1:0]
```

**ADD/SUB unit** (reuses the adder with XOR-based inversion as in Q F3):
```
SUB = ALUop[2]   (bit 2 of opcode)
B_in = B XOR {N{SUB}}  (broadcast SUB to all N bits)
Cin  = SUB
Result_arith = A + B_in + Cin
```

**SLT (Set-Less-Than):**
SLT result = 1 if A < B (signed), else 0.

For signed comparison:
- Without overflow: A < B iff (A - B) is negative, i.e., MSB of (A-B) = 1
- With overflow: result must be inverted — overflow flips the apparent sign

```
SLT_result[0] = result_arith[N-1] XOR OVF
SLT_result[N-1:1] = 0   (all zeros except LSB)
```

**Overflow detection:**
```
OVF = Cout[N-1] XOR Cout[N]  (carry into MSB XOR carry out of MSB)
```

where Cout[N-1] is the carry into the sign bit and Cout[N] is the final carry out.

**Full ALU result selection MUX:**
```
case (ALUop)
    000: Result = A AND B
    001: Result = A OR  B
    010: Result = result_arith           (ADD)
    011: Result = A XOR B
    100: Result = NOT(A OR B)            (NOR)
    110: Result = result_arith           (SUB)
    111: Result = {zeros, SLT_result[0]} (SLT)
endcase
```

**Zero flag:** Z = NOR(Result[N-1:0]) — 1 if all result bits are 0.

**Verilog implementation:**

```verilog
module alu #(parameter N = 32) (
    input  [N-1:0] A, B,
    input  [2:0]   ALUop,
    output reg [N-1:0] Result,
    output Zero,
    output OVF
);
    wire [N-1:0] B_in;
    wire [N:0]   arith;    // N+1 bits
    wire          sub;

    assign sub   = ALUop[2];
    assign B_in  = B ^ {N{sub}};    // Conditionally invert B
    assign arith = {1'b0, A} + {1'b0, B_in} + sub; // ADD or SUB

    // Overflow: carry into MSB XOR carry out of MSB
    assign OVF   = arith[N] ^ arith[N-1] ^ A[N-1] ^ B_in[N-1];

    assign Zero  = ~|Result;  // NOR reduction

    always @(*) begin
        case (ALUop)
            3'b000: Result = A & B;
            3'b001: Result = A | B;
            3'b010: Result = arith[N-1:0];                       // ADD
            3'b011: Result = A ^ B;
            3'b100: Result = ~(A | B);                           // NOR
            3'b110: Result = arith[N-1:0];                       // SUB
            3'b111: Result = {{N-1{1'b0}}, arith[N-1] ^ OVF};  // SLT
            default: Result = {N{1'b0}};
        endcase
    end
endmodule
```

**Timing considerations:**
- The critical path is typically: B XOR inverters → adder carry chain → result MUX
- For a CLA-based adder, total ALU delay ≈ t_XOR + t_CLA + t_MUX ≈ 8-10 gate delays
- SLT is on the critical path: adder + OVF XOR + one more gate

---

## Quiz — Arithmetic Circuits

**Q1.** A full adder's carry-out expression is:

A) A XOR B XOR Cin
B) A AND B
C) (A AND B) OR (B AND Cin) OR (A AND Cin)
D) (A OR B) AND Cin

**Answer: C**

Explanation: Option A is the SUM (S), not the carry. Option B is a half-adder carry (ignores Cin). Option D is wrong by inspection: when A=1, B=0, Cin=0, the result should be Cout=0, but (1 OR 0) AND 0 = 0 — coincidentally correct for this case, but when A=1, B=1, Cin=0: (1 OR 1) AND 0 = 0, but correct Cout = 1 — fails. Option C is correct: Cout=1 if at least two of {A,B,Cin} are 1 (majority function).

---

**Q2.** In a ripple-carry adder, why does the MSB sum bit have the longest delay?

A) Because MSB logic gates are physically farther from the inputs
B) Because carry must propagate serially through all preceding adder stages
C) Because XOR gates are slower for MSB positions
D) Because the MSB uses different gate types

**Answer: B**

Explanation: All full adders in a ripple-carry adder are identical circuits. The MSB sum depends on the carry-in to the MSB stage, which in turn depends on the carry-out of every preceding stage. The carry must ripple sequentially through stages 0, 1, 2, ... N-1 before stage N-1 can produce its final sum and carry-out. Options A, C, and D are fabrication/physical details that are not relevant to the logical timing model.

---

**Q3.** For a 4-bit Booth-encoded multiplier (radix-2), what is the maximum number of partial products?

A) 2
B) 4
C) 8
D) 16

**Answer: B**

Explanation: Radix-2 Booth examines each bit of the 4-bit multiplier (one overlap bit per step), producing one partial product per bit: 4 partial products. This is the same count as a non-Booth array multiplier — the Booth advantage for radix-2 is in handling signed multiplication cleanly and reducing partial products for bit patterns with many consecutive 1s. Modified Booth (radix-4) would produce 2 partial products for a 4-bit multiplier.

---

**Q4.** Signed overflow in an N-bit adder occurs when:

A) The carry-out of the MSB is 1
B) The carry into the MSB differs from the carry out of the MSB
C) The result is all zeros
D) Both inputs have the same sign

**Answer: B**

Explanation: Carry-out of the MSB being 1 (option A) is a normal occurrence in unsigned arithmetic (e.g., 200+200 for 8-bit unsigned). For signed arithmetic, overflow is detected by carry_into_MSB XOR carry_out_of_MSB. When these differ, the sign of the result is wrong. Option C describes a zero result (not overflow). Option D is necessary but not sufficient for overflow — two positive numbers can add without overflow if the result is still positive.

---

**Q5.** A carry-select adder pre-computes which two results to reduce delay?

A) The carry-out for all possible input combinations
B) The sum assuming carry-in=0 AND the sum assuming carry-in=1
C) The sum using a fast CLA and a slow RCA, selecting the faster result
D) The positive and negative interpretations of the result

**Answer: B**

Explanation: A carry-select adder's key idea is to remove the carry-propagation wait from the critical path by pre-computing both possible outcomes (carry-in=0 and carry-in=1) for each group, then using a fast MUX to select the correct one when the actual carry arrives. Options A and C describe different techniques. Option D is a comparison/sign-detection operation, not an adder technique.

---

*End of Arithmetic Circuits*
