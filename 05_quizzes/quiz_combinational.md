# Quiz: Combinational Logic

Assessment questions covering Boolean algebra, logic minimisation, multiplexers, decoders, and arithmetic circuits.

**Instructions:** Select the single best answer for each question. Read all options before choosing. Detailed explanations follow each question to reinforce understanding of both correct and incorrect choices.

---

## Section 1 — Boolean Algebra and Logic Minimisation

---

### Question 1

**Which Boolean identity correctly states De Morgan's theorem for a three-input AND gate?**

- A) `(A · B · C)' = A' · B' · C'`
- B) `(A · B · C)' = A' + B' + C'`
- C) `(A · B · C)' = A + B + C`
- D) `(A · B · C)' = (A + B)' · C'`

**Correct answer: B**

**Explanation:**

De Morgan's theorem generalises to any number of inputs: the complement of a product equals the sum of the complements, and the complement of a sum equals the product of the complements. For three inputs: `(A · B · C)' = A' + B' + C'`.

- **A** is wrong: that formula applies to the dual form `(A + B + C)' = A' · B' · C'` — complement of a sum, not a product. Candidates frequently swap the two De Morgan forms under exam pressure.
- **C** is wrong: `A + B + C` without complements has no basis in De Morgan's law. This catches candidates who remember "swap the operator" but forget to also complement each individual variable.
- **D** is wrong: `(A + B)'` is a partial De Morgan application to only two of the three variables, yielding an incorrect factoring. De Morgan's requires complementing every individual variable and swapping the one operator that joined them all.

---

### Question 2

**A 3-variable Boolean function F has minterms at positions {0, 2, 5, 7} (variable order A, B, C with A as MSB). Which simplified SOP expression is correct?**

- A) `F = A'C' + AC`
- B) `F = B'C' + BC`
- C) `F = A'B' + AB`
- D) `F = A'C + AC'`

**Correct answer: A**

**Explanation:**

Lay the minterms on a 3-variable K-map (A on rows, BC on columns in Gray-code order 00, 01, 11, 10):

```
         BC: 00  01  11  10
A = 0:  [ 0]  1   0   2
           1   0   0   1
A = 1:    4   5   7   6
           0   1   1   0
```

Minterm positions marked: 0 (A=0, BC=00), 2 (A=0, BC=10), 5 (A=1, BC=01), 7 (A=1, BC=11).

Group 1: cells {0, 2} — A=0, C=0 in both (B varies) → term `A'C'`
Group 2: cells {5, 7} — A=1, C=1 in both (B varies) → term `AC`

Minimal SOP: `F = A'C' + AC`

- **B** is wrong: `B'C' + BC` covers minterms {0, 4, 3, 7} — not the given set.
- **C** is wrong: `A'B' + AB` covers minterms {0, 1, 6, 7} — again does not match.
- **D** is wrong: `A'C + AC'` is the XOR `A ⊕ C`, covering minterms {1, 2, 5, 4} — a tempting distractor because it contains minterms 2 and 5 from the target set, but also includes 1 and 4 which are not in the set, and misses 0 and 7.

---

### Question 3

**A K-map for a 4-variable function contains a group of 8 adjacent cells. How many literals appear in the corresponding prime implicant term?**

- A) 4
- B) 3
- C) 2
- D) 1

**Correct answer: D**

**Explanation:**

In an n-variable K-map, a group of 2^k cells eliminates k variables (those that change within the group), leaving n − k literals. Here n = 4, group size = 8 = 2^3, so k = 3 variables are eliminated, leaving 4 − 3 = **1 literal**.

- **A** (4 literals) would correspond to a group of size 1 (a single minterm with no simplification at all).
- **B** (3 literals) corresponds to a group of 2 cells (2^1), eliminating one variable.
- **C** (2 literals) corresponds to a group of 4 cells (2^2), eliminating two variables.

Understanding this relationship directly predicts how much each grouping reduces the SOP complexity and helps quickly evaluate whether a given cover is minimal.

---

### Question 4

**Applying the consensus theorem to `F = AB + A'C + BC`, which simplified expression results?**

- A) `F = AB + A'C + BC` — the expression cannot be simplified
- B) `F = AB + A'C` (BC is the consensus term and is redundant)
- C) `F = AB + BC` (A'C is made redundant)
- D) `F = A'C + BC` (AB is made redundant)

**Correct answer: B**

**Explanation:**

The consensus theorem states `XY + X'Z + YZ = XY + X'Z`. The term `YZ` (the consensus term) is always covered by the union of `XY` and `X'Z`: when X=1, `XY` covers it; when X=0, `X'Z` covers it. Mapping to the given function: X=A, Y=B, Z=C, so BC is the consensus term and is redundant.

- **A** is wrong: the expression can be reduced from three terms to two.
- **C** is wrong: A'C is an essential prime implicant here — removing it would drop coverage of minterms where A=0 and C=1 but B=0, which AB does not cover.
- **D** is wrong: AB is also essential — it covers minterms where A=1 and B=1 but C=0, which A'C does not cover.

---

### Question 5

**Which of the following correctly identifies a static-1 hazard and its fix in two-level SOP logic?**

- A) A static-1 hazard occurs when the output permanently settles to 0. Fix: add an inverter on the offending input.
- B) A static-1 hazard occurs when the output glitches LOW during a transition that should keep it HIGH. Fix: add the consensus term bridging the two prime implicant groups involved in the transition.
- C) A static-1 hazard occurs when the output glitches HIGH during a transition that should keep it LOW. Fix: switch to a NOR-based implementation.
- D) A static-1 hazard is caused by fan-out exceeding the drive strength of a gate and is fixed by inserting buffers.

**Correct answer: B**

**Explanation:**

A static-1 hazard arises when an input transition moves from one prime implicant group to another without overlapping coverage. For a brief interval, neither AND gate output is HIGH, causing the OR output to momentarily glitch LOW even though the function value is 1 for both input states. Adding the consensus (bridge) term creates a group that overlaps both prime implicants, maintaining continuous HIGH output throughout the transition.

- **A** confuses a static hazard with a stuck-at fault. A hazard is a transient glitch, not a permanent incorrect output.
- **C** describes a static-0 hazard, not a static-1 hazard. Static-0 hazards occur in POS (product of sums) implementations and are fixed by bridging maxterm groups.
- **D** describes a loading or drive strength problem — a different class of issue unrelated to the logical hazard caused by unequal path delays between competing product terms.

---

## Section 2 — Multiplexers, Decoders, and Encoders

---

### Question 6

**A 4-to-1 multiplexer has data inputs D0–D3 and select lines S1 (MSB) and S0 (LSB). Which output expression is correct?**

- A) `Y = S1'S0'·D0 + S1'S0·D1 + S1S0'·D2 + S1S0·D3`
- B) `Y = S1'S0'·D3 + S1'S0·D2 + S1S0'·D1 + S1S0·D0`
- C) `Y = (S1 OR S0)·D0 + (S1 OR S0')·D1 + (S1' OR S0)·D2 + (S1' OR S0')·D3`
- D) `Y = S1·D0 + S0·D1 + S1'·D2 + S0'·D3`

**Correct answer: A**

**Explanation:**

A 4-to-1 MUX routes Di to the output when the binary select code equals i. With S1 as MSB: select 00 routes D0, 01 routes D1, 10 routes D2, 11 routes D3. Each data input is gated by the minterm of the select lines corresponding to its index.

- **B** reverses the input-to-select mapping, routing D0 when S1S0=11 instead of 00.
- **C** uses OR (sum-of-variables) gating instead of AND (product/minterm) gating. OR-based selects would enable multiple inputs simultaneously for most select combinations.
- **D** uses single select variables (S1, S0, S1', S0') rather than two-variable minterms, so inputs D0 and D2 are both enabled when S1=1, S0=0 — incorrect.

---

### Question 7

**You need to implement a 32-to-1 MUX from 4-to-1 MUX components only. What is the minimum number of chips required?**

- A) 8
- B) 9
- C) 10
- D) 11

**Correct answer: D**

**Explanation:**

Build a selection tree. A 4-to-1 MUX handles 2 select bits. Selecting 1 of 32 requires 5 select bits.

- **Level 1:** 8 MUXes × 4 inputs each = 32 inputs handled, producing 8 intermediate outputs.
- **Level 2:** 2 MUXes × 4 inputs each = 8 intermediate signals reduced to 2 outputs.
- **Level 3:** 1 MUX selects between those 2 outputs (2 inputs used, 2 left at don't-care).

Total: 8 + 2 + 1 = **11 chips**.

- **A (8)** accounts only for the first level — the 8 intermediate outputs still require further selection.
- **B (9)** is a common off-by-one resulting from incorrectly computing the second level (thinking only 1 chip is needed instead of 2).
- **C (10)** misses the final single output stage by combining level 2 and 3 incorrectly.

---

### Question 8

**A 3-to-8 decoder with active-high outputs and active-high enable has EN=1 and address A2A1A0 = 101. Which output is HIGH?**

- A) Y4
- B) Y5
- C) Y6
- D) Y7

**Correct answer: B**

**Explanation:**

`A2A1A0 = 101` binary = 5 decimal. The decoder asserts the output whose index matches the binary address, so Y5 goes HIGH. All other outputs remain LOW.

- **A (Y4)** requires address `100` = 4.
- **C (Y6)** requires address `110` = 6.
- **D (Y7)** requires address `111` = 7.

Decoders function as minterm generators: each output Yi is the ith minterm of the address inputs. In memory systems this is used to generate chip-select signals, making the address-to-output mapping critical knowledge.

---

### Question 9

**A priority encoder monitors inputs I7–I0 where I7 is the highest priority. Current input state: I5=1, I4=1, all others 0. What binary code does the encoder output?**

- A) `100` (decimal 4)
- B) `101` (decimal 5)
- C) `110` (decimal 6)
- D) `111` (decimal 7)

**Correct answer: B**

**Explanation:**

A priority encoder outputs the binary index of the highest-priority asserted input. Both I5 and I4 are HIGH, but I5 has higher priority (index 5 > index 4). The encoder outputs `101` (binary for 5).

- **A** would be correct if only I4 were asserted. I5 overrides I4 because it has higher priority.
- **C (110 = 6)** would require I6 to be asserted — it is 0 here.
- **D (111 = 7)** would require I7 to be asserted — also 0.

Priority encoders are fundamental to interrupt controllers, arbiters, and scheduling circuits. Confusing standard encoders (which assume only one input is HIGH) with priority encoders (which handle multiple simultaneous assertions) is a common interview mistake.

---

### Question 10

**How many select lines does a 16-to-1 multiplexer require?**

- A) 3
- B) 4
- C) 8
- D) 16

**Correct answer: B**

**Explanation:**

A 2^n-to-1 MUX requires n select lines to uniquely address each of the 2^n inputs. For 16 = 2^4 inputs, 4 select lines are needed. The select lines act as a binary address into the input array.

- **A (3)** provides only 2^3 = 8 unique addresses — insufficient for 16 inputs.
- **C (8)** over-specifies the number of select lines by a factor of 2. This might be confused with the number of select lines for a 256-to-1 MUX.
- **D (16)** confuses the number of data inputs with the number of select lines — a common error for candidates who have not internalised the logarithmic relationship.

---

## Section 3 — Arithmetic Circuits

---

### Question 11

**In a ripple-carry adder, what determines the worst-case (critical path) propagation delay?**

- A) The time to compute the XOR of the two MSB operand bits
- B) The time to propagate the carry signal through all stages from LSB to MSB
- C) The time for the AND gates at each stage to compute partial generates
- D) The time to drive the final sum output from the MSB full adder

**Correct answer: B**

**Explanation:**

In an n-bit ripple-carry adder, each full adder must wait for the carry-in from the previous stage before it can produce its carry-out. The carry signal ripples through all n stages sequentially. Total delay is approximately `n × t_carry`, where `t_carry` is the carry propagation delay of one full adder cell. The MSB sum cannot be computed until the carry has traversed all n−1 preceding stages.

- **A** is wrong: computing the MSB XOR is fast once the carry arrives, but the bottleneck is waiting for that carry to ripple up from the LSB.
- **C** is wrong: AND gates (generates) at individual stages compute quickly, but the cascade through all stages is the dominant delay — the chain is the problem, not each individual link.
- **D** is wrong: output driving delay is a loading concern, not the structural cause of the ripple-carry's poor timing. It is the carry chain that makes ripple-carry adders scale poorly with bit width.

---

### Question 12

**A carry-lookahead adder uses generate (G) and propagate (P) signals. Which definitions are correct?**

- A) `Gi = Ai + Bi`, `Pi = Ai · Bi`
- B) `Gi = Ai · Bi`, `Pi = Ai XOR Bi`
- C) `Gi = Ai XOR Bi`, `Pi = Ai · Bi`
- D) `Gi = Ai + Bi`, `Pi = Ai XOR Bi`

**Correct answer: B**

**Explanation:**

- **Generate (G):** A carry is generated at bit i when BOTH inputs are 1, regardless of carry-in: `Gi = Ai · Bi`. This carry is "born" at this stage.
- **Propagate (P):** A carry is propagated when the carry-in passes through: `Pi = Ai XOR Bi`. XOR (not OR) is correct because when both inputs are 1 the carry is *generated*, not propagated from the previous stage.

The carry-out equation is then: `Ci+1 = Gi + Pi · Ci`.

- **A** swaps the two definitions and uses OR for generate — a carry is not generated when only one input is 1.
- **C** correctly identifies that propagate uses XOR, but swaps the definitions — XOR is for propagate, not generate.
- **D** has the correct propagate expression but uses OR for generate, which would assert a generate when only one input is 1 — incorrect, as a single 1 only propagates an existing carry, not generates a new one.

---

### Question 13

**Which statement about Booth's multiplication algorithm is correct?**

- A) Booth's algorithm only works for unsigned integers
- B) Booth's algorithm handles two's complement operands natively and reduces partial products by recoding the multiplier
- C) Booth's algorithm always reduces partial product count regardless of multiplier bit pattern
- D) Radix-4 (modified) Booth encoding doubles the number of partial products versus Radix-2

**Correct answer: B**

**Explanation:**

Booth's algorithm recodes the multiplier by examining bit pairs (Radix-2) or triplets (Radix-4 / modified Booth) to determine whether to add, subtract, or skip at each step. It handles two's complement natively because the recoding encodes negative runs of bits (sequences of 1s) as a subtraction, which is exactly how two's complement represents negative values.

- **A** is wrong: Booth's algorithm was specifically designed for signed two's complement. Unsigned multiplication does not benefit from its recoding scheme.
- **C** is wrong: for Radix-2 Booth, multipliers with alternating 0-1 patterns (e.g., 01010101) produce the same number of partial products as a naive approach — no reduction. Modified Booth (Radix-4) guarantees halving.
- **D** is wrong: Radix-4 Booth *halves* the partial product count compared to Radix-2 Booth (from n/2 to n/4 for an n-bit multiplier), at the cost of more complex partial product generation logic requiring +0, ±1, ±2 multiples.

---

### Question 14

**A 4-bit ripple-carry adder computes 0111 + 0111 (both inputs unsigned). What is the result and is carry-out asserted?**

- A) Result = 1110, carry-out = 1
- B) Result = 1110, carry-out = 0
- C) Result = 0110, carry-out = 1
- D) Result = 1111, carry-out = 0

**Correct answer: B**

**Explanation:**

```
  0111  (7 decimal)
+ 0111  (7 decimal)
------
  1110  (14 decimal)
```

7 + 7 = 14. The 4-bit unsigned range is 0–15, so 14 fits without overflow. The 4-bit result is 1110 = 14, and no carry propagates out of bit 3 because 14 < 16.

- **A** is wrong: carry-out requires the sum to exceed 15 (i.e., bit 4 would be needed). 14 does not require bit 4.
- **C** is wrong: 0110 = 6, which is arithmetically incorrect.
- **D** is wrong: 1111 = 15, also arithmetically incorrect.

Note: if interpreted as signed two's complement, 1110 represents −2, which would indicate signed overflow (two positive numbers summing to a negative). Carry-out and signed overflow are distinct flags — a common confusion point in interviews.

---

### Question 15

**What is the primary architectural purpose of a carry-save adder (CSA) in high-speed multiplier designs?**

- A) To compute the final sum faster than a carry-ripple adder at the output stage
- B) To reduce a tree of many partial products to two rows (sum and carry vectors) without inter-bit carry propagation at each reduction level
- C) To eliminate the need for a final carry-propagate adder stage entirely
- D) To handle signed partial product sign extension in Booth-encoded designs

**Correct answer: B**

**Explanation:**

A CSA takes three n-bit operands and produces two n-bit outputs (partial sum and carry vectors) in O(1) time, deferring carry propagation entirely. In a Wallace tree or Dadda tree, successive CSA levels reduce a stack of partial product rows down to just two rows in O(log n) levels. The two remaining rows are then summed by a single fast carry-propagate adder (e.g., Kogge-Stone).

- **A** is wrong: a CSA operates on three operands simultaneously but is not faster than a carry-propagate adder for two-operand final summation. Its advantage is handling many operands in parallel.
- **C** is wrong: CSA reduction always concludes with a mandatory carry-propagate stage. Without it, the two output vectors do not yield a binary result.
- **D** is wrong: sign extension for signed partial products is handled separately by modified Booth encoding or explicit sign extension bits — the CSA itself is agnostic to signedness.

---

## Section 4 — Logic Hazards and Practical Design

---

### Question 16

**A full adder has three inputs: A, B, Cin. Which set of equations correctly defines Sum and Cout?**

- A) `Sum = A · B · Cin`, `Cout = A XOR B XOR Cin`
- B) `Sum = A XOR B XOR Cin`, `Cout = AB + Cin(A XOR B)`
- C) `Sum = A XOR B XOR Cin`, `Cout = AB · Cin`
- D) `Sum = A + B + Cin`, `Cout = (A + B) · Cin`

**Correct answer: B**

**Explanation:**

The full adder truth table gives Sum = 1 when an odd number of inputs are 1 (XOR of all three), and Cout = 1 when at least two inputs are 1. The factored carry equation `AB + Cin(A XOR B)` is equivalent to `AB + BCin + ACin` but uses only 5 gates (2 XOR, 2 AND, 1 OR):

```
G1 = A XOR B          (propagate signal)
Sum = G1 XOR Cin
AND1 = A · B          (generate signal)
AND2 = G1 · Cin       (propagate · carry-in)
Cout = AND1 + AND2
```

- **A** reverses Sum and Cout — AND produces a carry term, not a sum.
- **C** uses AND (not OR) for Cout: `AB · Cin` is HIGH only when all three inputs are 1, missing cases like A=1, B=0, Cin=1 which should also produce Cout=1.
- **D** uses OR for Sum (1+1+1=1 under OR, but the correct sum for all-1s is 1 with Cout=1 — accidentally matches for that case) but fails for other input combinations, e.g., A=1, B=1, Cin=0 gives Sum=1 but should give Sum=0.

---

### Question 17

**Which of the following correctly describes a dynamic hazard?**

- A) The output makes multiple transitions when it should make exactly one transition
- B) The output stays at 0 when it should stay at 1
- C) The output glitches HIGH momentarily when it should stay LOW
- D) A sequential element captures data before the setup time window has elapsed

**Correct answer: A**

**Explanation:**

A dynamic hazard occurs in circuits with three or more levels of logic where the output changes value but makes extra, spurious transitions before settling. For example, instead of making a single 0→1 transition, the output might go 0→1→0→1. Dynamic hazards arise from multiple competing paths with different delays providing conflicting intermediate drive signals.

- **B** describes a stuck-at-0 fault, which is a permanent incorrect output, not a hazard.
- **C** describes a static-0 hazard (glitch HIGH while output should remain LOW), not a dynamic hazard.
- **D** describes a setup time violation in sequential logic — a completely separate class of problem from combinational hazards.

---

### Question 18

**You need to implement the function `F(A,B,C) = Sigma_m(1,2,4,7)` using a 3-to-8 decoder (active-high outputs) and an OR gate. Which decoder outputs are ORed together?**

- A) Y0, Y3, Y5, Y6
- B) Y1, Y2, Y4, Y7
- C) Y1, Y3, Y5, Y7
- D) Y0, Y2, Y4, Y6

**Correct answer: B**

**Explanation:**

A 3-to-8 decoder generates all eight minterms of a 3-variable function: output Yi is HIGH only when the address input equals i, making Yi = minterm_i. To implement any SOP expression as a sum of minterms, simply OR the decoder outputs corresponding to the minterms where F=1. For `F = Sigma_m(1,2,4,7)`, OR outputs Y1, Y2, Y4, and Y7.

- **A** ORs outputs Y0, Y3, Y5, Y6 — this implements `F = Sigma_m(0,3,5,6)`, the complement of the given function.
- **C** ORs odd-indexed outputs Y1, Y3, Y5, Y7 — this implements the odd-minterm function, not the specified one.
- **D** ORs even-indexed outputs Y0, Y2, Y4, Y6 — this implements the even-minterm function.

This technique — decoder plus OR gate — can implement any arbitrary Boolean function in two levels of logic, which is why decoders are called minterm generators.

---

### Question 19

**A 2-input NAND gate can implement which set of Boolean functions by itself or with fixed inputs?**

- A) AND and OR only
- B) AND, OR, NOT, and therefore any Boolean function (NAND is universal)
- C) NOT only
- D) XOR and XNOR

**Correct answer: B**

**Explanation:**

NAND is a functionally complete (universal) gate — any Boolean function can be implemented using only NAND gates:

- NOT A: `NAND(A, A)` (tie both inputs together)
- AND(A,B): `NAND(NAND(A,B), NAND(A,B))` — NOT of NAND
- OR(A,B): `NAND(NAND(A,A), NAND(B,B))` — NOT of each input, then NAND

From these three primitives, any logic function can be constructed. NOR is also universal by analogous arguments. AND, OR, and XOR individually are not universal.

- **A** is incomplete — NAND can also implement NOT, and from those primitives, all logic.
- **C** is too limited — NAND produces NOT when inputs are tied, but it can do much more.
- **D** is wrong: XOR and XNOR are not directly implementable with a single NAND gate; they require multiple NAND gates, and claiming NAND only produces XOR/XNOR mis-states its capability.

---

### Question 20

**What is the gate-level implementation of a 1-bit half adder, and what are its minimum gate requirements using AND and XOR?**

- A) `Sum = A AND B`, `Cout = A XOR B` — 1 AND + 1 XOR = 2 gates
- B) `Sum = A XOR B`, `Cout = A AND B` — 1 XOR + 1 AND = 2 gates
- C) `Sum = A XOR B`, `Cout = A OR B` — 1 XOR + 1 OR = 2 gates
- D) `Sum = A XNOR B`, `Cout = A AND B` — 1 XNOR + 1 AND = 2 gates

**Correct answer: B**

**Explanation:**

A half adder adds two single-bit binary inputs and produces a 2-bit result {Cout, Sum}:

| A | B | Sum | Cout |
|---|---|-----|------|
| 0 | 0 |  0  |  0   |
| 0 | 1 |  1  |  0   |
| 1 | 0 |  1  |  0   |
| 1 | 1 |  0  |  1   |

Sum is 1 when exactly one input is 1 (XOR). Cout is 1 when both inputs are 1 (AND). Two gates suffice.

- **A** reverses Sum and Cout — AND gives the carry, XOR gives the sum, not the other way around.
- **C** uses OR for Cout: OR(A,B) is 1 when either input is 1, but carry should only be generated when both are 1. This gives Cout=1 for the A=1,B=0 case, which is incorrect (1+0=1, no carry).
- **D** uses XNOR (equivalence) for Sum: XNOR is 1 when inputs are equal (0,0 or 1,1), producing Sum=1 for 0+0=0 — clearly wrong.

---

*End of Quiz: Combinational Logic*

**Score interpretation:**

| Score | Readiness level |
|-------|----------------|
| 18–20 | Strong command of combinational design — ready for advanced timing and optimisation discussions |
| 14–17 | Good fundamentals — review K-map grouping rules and arithmetic circuit internals |
| 10–13 | Revisit Boolean algebra laws, MUX/DEMUX structure, and full adder derivations |
| Below 10 | Work through the topic files in `01_combinational_logic/` before retaking this quiz |
