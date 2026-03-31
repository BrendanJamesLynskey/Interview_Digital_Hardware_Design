# Boolean Algebra and Logic Minimisation

## Prerequisites
- Basic logic gates (AND, OR, NOT, NAND, NOR, XOR, XNOR)
- Binary number representation
- Familiarity with truth tables

---

## Concept Reference

### Boolean Algebra Laws

| Law | AND form | OR form |
|-----|----------|---------|
| Identity | A · 1 = A | A + 0 = A |
| Null | A · 0 = 0 | A + 1 = 1 |
| Idempotent | A · A = A | A + A = A |
| Complement | A · A' = 0 | A + A' = 1 |
| Involution | (A')' = A | — |
| Commutative | A · B = B · A | A + B = B + A |
| Associative | (A·B)·C = A·(B·C) | (A+B)+C = A+(B+C) |
| Distributive | A·(B+C) = A·B + A·C | A+(B·C) = (A+B)·(A+C) |
| Absorption | A·(A+B) = A | A + A·B = A |
| De Morgan | (A·B)' = A' + B' | (A+B)' = A' · B' |
| Consensus | A·B + A'·C + B·C = A·B + A'·C | — |

### Canonical Forms

- **Sum of Products (SOP) / minterm form**: F = Sm(minterms) — each minterm is a product of ALL variables
- **Product of Sums (POS) / maxterm form**: F = PM(maxterms) — each maxterm is a sum of ALL variables
- A minterm where F=1 corresponds to a maxterm where F=0 at the same index

### Karnaugh Map Rules

1. Group cells containing 1s (for SOP) in powers of 2: 1, 2, 4, 8, 16, 32
2. Groups must be rectangular and may wrap around edges (the map is toroidal)
3. Maximise group size first, then minimise the number of groups
4. Every 1 must be covered by at least one group
5. Don't-care cells (X) may be included in groups to enlarge them
6. An essential prime implicant covers at least one minterm not covered by any other prime implicant

### Hazard Types

- **Static-1 hazard**: output should stay HIGH but glitches LOW during an input transition
- **Static-0 hazard**: output should stay LOW but glitches HIGH
- **Dynamic hazard**: output makes more than one transition when it should make exactly one
- **Root cause**: Different signal paths with unequal propagation delays
- **Fix for static hazards in two-level logic**: Add the consensus term (bridge adjacent prime implicant groups)

---

## Tier 1 — Fundamentals

### Question F1
**State De Morgan's theorems and verify them with a truth table for 2-input cases.**

**Answer:**

De Morgan's theorems:
1. (A · B)' = A' + B'   — "NAND equals bubbled OR"
2. (A + B)' = A' · B'   — "NOR equals bubbled AND"

Truth table verification:

| A | B | A·B | (A·B)' | A'+B' | A+B | (A+B)' | A'·B' |
|---|---|-----|--------|-------|-----|--------|-------|
| 0 | 0 |  0  |   1    |   1   |  0  |   1    |   1   |
| 0 | 1 |  0  |   1    |   1   |  1  |   0    |   0   |
| 1 | 0 |  0  |   1    |   1   |  1  |   0    |   0   |
| 1 | 1 |  1  |   0    |   0   |  1  |   0    |   0   |

Columns (A·B)' and A'+B' are identical — theorem 1 verified.
Columns (A+B)' and A'·B' are identical — theorem 2 verified.

**Why this matters:** De Morgan's theorems are the bridge between AND-OR logic and NAND-NOR logic. In CMOS technology, NAND and NOR gates are cheaper to fabricate (require fewer transistors and have better drive strength) than AND and OR gates. Essentially all real CMOS logic is implemented as NAND/NOR trees, derived from SOP/POS expressions via De Morgan transformations.

**Common mistake:** Forgetting to BOTH complement the operands AND change the operator. A frequent error is writing (A·B)' = A' · B' — this flips the complements but not the operator, which is wrong.

---

### Question F2
**Simplify F = A'B'C + A'BC + AB'C + ABC using a K-map.**

**Answer:**

This is a 3-variable function. Identify where F=1:
- A'B'C: A=0, B=0, C=1 → minterm index 1 (binary 001)
- A'BC:  A=0, B=1, C=1 → minterm index 3 (binary 011)
- AB'C:  A=1, B=0, C=1 → minterm index 5 (binary 101)
- ABC:   A=1, B=1, C=1 → minterm index 7 (binary 111)

F = Sm(1, 3, 5, 7)

K-map layout (Gray code ordering on columns):

```
        BC
        00  01  11  10
   A=0 |  0 |  1 |  1 |  0 |
   A=1 |  0 |  1 |  1 |  0 |
```

All four 1s (cells BC=01 and BC=11, for both values of A) form a single group of 4.
- A varies (0 and 1) — A is NOT constant, so A drops out
- B varies (0 and 1) — B is NOT constant, so B drops out
- C=1 in both BC=01 and BC=11 columns — C IS constant

Only C remains: **F = C**

Verification: Every minterm in the function has C=1, and every minterm with C=0 has F=0. The result is correct.

**Common mistake:** Students often find two separate groups of 2 — the column BC=01 giving B'C, and the column BC=11 giving BC — then write F = B'C + BC without checking whether these two groups of 2 can merge into a single group of 4. Always try to enlarge groups before accepting smaller ones.

---

### Question F3
**What is the difference between a minterm and a maxterm? Convert F = Sm(0,2,5) for 3 variables into POS form.**

**Answer:**

For n variables:
- **Minterm** m_i: a product term that equals 1 for exactly one input combination (row i in the truth table). A variable appears uncomplemented if its bit in index i is 1, complemented if 0.
- **Maxterm** M_i: a sum term that equals 0 for exactly one input combination. A variable appears uncomplemented if its bit in index i is 0, complemented if 1.

Example with 3 variables (A=MSB, B, C=LSB):
- m5 (index 5 = 101): A=1 (uncomplemented), B=0 (complemented), C=1 (uncomplemented) → m5 = AB'C
- M5 (index 5 = 101): A=1 (complemented in maxterm), B=0 (uncomplemented), C=1 (complemented) → M5 = (A' + B + C')

Note: m_i and M_i are complements of each other — m5' = M5.

**Relationship for conversion:**
F = Sm(0,2,5) means F=1 at minterms 0, 2, 5.
Therefore F=0 at minterms 1, 3, 4, 6, 7 — these are the maxterms.
POS form: F = PM(1,3,4,6,7)

Computing each maxterm (complement bit-for-bit relative to index, then sum):
- M1 (001): A=0→A, B=0→B, C=1→C' → (A + B + C')
- M3 (011): A=0→A, B=1→B', C=1→C' → (A + B' + C')
- M4 (100): A=1→A', B=0→B, C=0→C → (A' + B + C)
- M6 (110): A=1→A', B=1→B', C=0→C → (A' + B' + C)
- M7 (111): A=1→A', B=1→B', C=1→C' → (A' + B' + C')

**F = (A+B+C')(A+B'+C')(A'+B+C)(A'+B'+C)(A'+B'+C')**

---

### Question F4
**Simplify using Boolean algebra: F = AB + AB'C + A'B + B'C**

**Answer:**

Step 1: Combine AB and A'B using the complement law.
```
AB + A'B = B(A + A') = B · 1 = B
```

Step 2: F = B + AB'C + B'C

Step 3: Apply the identity X + X'Y = X + Y to (B + B'C):
```
B + B'C = B + C
```
(Proof: B + B'C = B + BC + B'C = B + C(B+B') = B + C)

Step 4: F = (B + C) + AB'C

Step 5: AB'C is subsumed by (B + C): whenever AB'C = 1, we need B=0 and C=1, so B+C = 0+1 = 1 already.
By absorption: (B + C) + AB'C = B + C

**F = B + C**

Verification spot-check:
- A=1, B=0, C=1: Original = 0+1+0+1=1; B+C=1 ✓
- A=1, B=1, C=0: Original = 1+0+0+0=1; B+C=1 ✓
- A=0, B=0, C=0: Original = 0+0+0+0=0; B+C=0 ✓
- A=1, B=0, C=0: Original = 0+0+0+0=0; B+C=0 ✓

---

### Question F5
**What is a don't-care condition? Give a practical example and show how it aids minimisation.**

**Answer:**

A **don't-care condition** (denoted X or d) is an input combination where either:
1. The combination can never occur in practice (input space restriction), or
2. The output value is irrelevant even if the combination does occur

Don't-cares can be treated as either 0 or 1 during minimisation — whichever leads to a simpler expression.

**Practical example — BCD digit detection:**

BCD (Binary Coded Decimal) uses 4 bits to represent digits 0-9. Input combinations 10-15 (1010-1111) never appear in a valid BCD stream. Design a circuit that outputs 1 when the BCD digit is 5 or greater (useful for rounding):

| ABCD | Decimal | F |
|------|---------|---|
| 0000 |    0    | 0 |
| 0001 |    1    | 0 |
| 0010 |    2    | 0 |
| 0011 |    3    | 0 |
| 0100 |    4    | 0 |
| 0101 |    5    | 1 |
| 0110 |    6    | 1 |
| 0111 |    7    | 1 |
| 1000 |    8    | 1 |
| 1001 |    9    | 1 |
| 1010 |   10    | X |
| 1011 |   11    | X |
| 1100 |   12    | X |
| 1101 |   13    | X |
| 1110 |   14    | X |
| 1111 |   15    | X |

K-map (AB rows, CD columns, Gray code order):

```
           CD
           00   01   11   10
AB   00  |  0  |  0  |  0  |  0  |
     01  |  0  |  1  |  1  |  1  |   <- digits 4-7 (m4=0, m5,m6,m7=1)
     11  |  X  |  X  |  X  |  X  |   <- don't-cares 12-15
     10  |  1  |  1  |  X  |  X  |   <- digits 8,9 and don't-cares 10,11
```

Grouping with don't-cares treated as 1 where helpful:

- Group 1: {m8,m9,m10(X),m11(X),m12(X),m13(X),m14(X),m15(X)} — entire A=1 half → term **A**
- Group 2: {m5,m7,m13(X),m15(X)} → B=1, D=1 → term **BD**
- Group 3: {m6,m7,m14(X),m15(X)} → B=1, C=1 → term **BC**

Check coverage: m5(BD), m6(BC), m7(both), m8-m15(A or don't-cares). What about m4? m4=0100: not covered by any group → F=0 for m4 ✓ (digit 4 correctly outputs 0).

**F = A + BD + BC = A + B(C + D)**

Without don't-cares, a more complex expression would result. Don't-cares allowed the large group covering all of A=1 half, dramatically simplifying the result.

---

### Question F6
**What is a static-1 hazard? Show an example circuit, a timing diagram of the glitch, and how to eliminate it.**

**Answer:**

A **static-1 hazard** occurs when the output is supposed to remain at logic 1 during an input transition, but momentarily glitches to 0 due to different propagation delays on different logic paths.

**Example circuit:** F = AB + A'C

This function equals 1 when B=1, C=1 (for any A). Consider the transition A: 1→0 with B=1, C=1 held constant:
- Before (A=1): F = 1·1 + 0·1 = 1 (from AB term)
- After  (A=0): F = 0·1 + 1·1 = 1 (from A'C term)
- During: AB drops to 0 immediately (A falls). A' has not yet risen (NOT gate delay). So temporarily: AB=0, A'C=0 → F=0.

**ASCII timing diagram:**

```
A      ‾‾‾‾‾‾‾|_____________    A transitions 1->0

               <- NOT delay ->
A'     ________|‾‾‾‾‾‾‾‾‾‾‾‾    A' transitions 0->1, delayed

AB     ‾‾‾‾‾‾‾|______________    AB drops immediately

A'C    _____________|‾‾‾‾‾‾‾    A'C rises after NOT delay

F      ‾‾‾‾‾‾‾|___|‾‾‾‾‾‾‾‾‾    Glitch to 0!
                  ^
              Static-1 hazard (glitch)
```

**Locating the hazard on a K-map:**

```
        BC
        00  01  11  10
   A=0 |  0 |  1 |  1 |  0 |   <- A'C covers BC=01 and BC=11 for A=0
   A=1 |  0 |  0 |  1 |  1 |   <- AB covers BC=11 and BC=10 for A=1
```

The two prime implicants (A'C and AB) share the cell BC=11, A=1 (minterm 7) and BC=11, A=0 (minterm 3), but they are separate groups. A transition on A between these groups causes the hazard.

**Elimination:** Add the consensus term **BC** that bridges the two groups:

```
        BC
        00  01  11  10
   A=0 |  0 |  1 |[1]|  0 |   <- BC covers column BC=11 (both rows)
   A=1 |  0 |  0 |[1]|  1 |
```

**Hazard-free expression: F = AB + A'C + BC**

The term BC is logically redundant (it does not change the truth table), but it ensures F stays 1 during A transitions whenever B=1 and C=1, regardless of how long the NOT gate takes.

**Common mistake:** Students sometimes try to fix static hazards by adding buffers to balance delays. This can work but is fragile — it depends on exact timing values. The Boolean algebra fix (adding the consensus term) is delay-independent and the correct structural solution.

---

### Question F7
**Convert the expression F = (A+B)(A'+C)(B+C) to SOP form and verify using a truth table.**

**Answer:**

**Step 1: Expand (A+B)(A'+C)**

```
(A+B)(A'+C) = AA' + AC + BA' + BC
            = 0 + AC + A'B + BC
            = AC + A'B + BC
```

By consensus theorem: AC + A'B + BC = AC + A'B (BC is the consensus of AC and A'B).
So (A+B)(A'+C) = AC + A'B.

**Step 2: Multiply by (B+C)**

```
(AC + A'B)(B+C) = ACB + ACC + A'BB + A'BC
                = ABC + AC + A'B + A'BC
```

Apply absorption: AC + ABC = AC, and A'B + A'BC = A'B:
```
F = AC + A'B
```

**Verification truth table (3 variables A, B, C):**

| A | B | C | (A+B) | (A'+C) | (B+C) | POS | AC | A'B | SOP |
|---|---|---|-------|--------|-------|-----|----|-----|-----|
| 0 | 0 | 0 |   0   |   1    |   0   |  0  |  0 |  0  |  0  |
| 0 | 0 | 1 |   0   |   1    |   1   |  0  |  0 |  0  |  0  |
| 0 | 1 | 0 |   1   |   1    |   1   |  1  |  0 |  1  |  1  |
| 0 | 1 | 1 |   1   |   1    |   1   |  1  |  0 |  1  |  1  |
| 1 | 0 | 0 |   1   |   0    |   0   |  0  |  0 |  0  |  0  |
| 1 | 0 | 1 |   1   |   1    |   1   |  1  |  1 |  0  |  1  |
| 1 | 1 | 0 |   1   |   0    |   1   |  0  |  0 |  0  |  0  |
| 1 | 1 | 1 |   1   |   1    |   1   |  1  |  1 |  0  |  1  |

POS and SOP columns match — F = AC + A'B is verified.

---

## Tier 2 — Intermediate

### Question I1
**Minimise F = Sm(0,1,2,5,8,9,10) for 4 variables using a K-map. Identify all prime implicants and essential prime implicants.**

**Answer:**

4-variable K-map (AB on rows, CD on columns, Gray code ordering):

Minterm positions:
- 0=0000, 1=0001, 2=0010, 5=0101, 8=1000, 9=1001, 10=1010

```
           CD
           00   01   11   10
AB   00  |  1  |  1  |  0  |  1  |   m0,m1,m2
     01  |  0  |  1  |  0  |  0  |   m5
     11  |  0  |  0  |  0  |  0  |
     10  |  1  |  1  |  0  |  1  |   m8,m9,m10
```

**Identifying prime implicants:**

PI1: {m0(0000), m1(0001), m8(1000), m9(1001)} — group of 4
  - A varies (0,1); B=0 fixed; C=0 fixed; D varies (0,1)
  - Term: **B'C'**

PI2: {m0(0000), m2(0010), m8(1000), m10(1010)} — group of 4
  - A varies; B=0 fixed; C varies; D=0 fixed
  - Term: **B'D'**

PI3: {m1(0001), m5(0101)} — group of 2
  - A=0 fixed; B varies; C=0 fixed; D=1 fixed
  - Term: **A'C'D**

Can any pair extend to a group of 4?
- {m1,m5} and {m9, ?}: m9=1001. m9 and m13=1101? m13 is not in function. Cannot extend PI3.

All sub-pairs within PI1 and PI2 are subsumed by those groups.

**Prime Implicant Chart:**

```
              | m0 | m1 | m2 | m5 | m8 | m9 | m10 |
PI1 (B'C')   |  X |  X |    |    |  X |  X |     |
PI2 (B'D')   |  X |    |  X |    |  X |    |  X  |
PI3 (A'C'D)  |    |  X |    |  X |    |    |     |
```

**Essential PI analysis:**
- m2 is covered only by PI2 → **PI2 (B'D') is essential**
- m5 is covered only by PI3 → **PI3 (A'C'D) is essential**
- m9 is covered only by PI1 → **PI1 (B'C') is essential**

All minterms covered by the three essential PIs:
- PI1 covers m0, m1, m8, m9 ✓
- PI2 covers m0, m2, m8, m10 ✓
- PI3 covers m1, m5 ✓

**Minimal SOP: F = B'C' + B'D' + A'C'D**

Can factor: B'C' + B'D' = B'(C'+D') if product-of-sums form is acceptable, but the minimal SOP has 3 terms.

---

### Question I2
**Explain the Quine-McCluskey (tabular) method. Apply it to F = Sm(0,4,8,10,11,12,14,15).**

**Answer:**

**Quine-McCluskey (Q-M) Method:**

Q-M is a systematic, algorithmic alternative to K-maps. It works correctly for any number of variables and is suitable for computer implementation. It fails to scale exponentially only in the worst case — in practice, synthesis tools use it for subcircuit minimisation.

**Phase 1 — Generate all prime implicants:**
1. List all minterms in groups by number of 1-bits
2. Compare each group with the next group; combine pairs differing in exactly one bit (replace that bit with '-')
3. Repeat until no further combinations possible
4. Any term that was never combined is a prime implicant

**Phase 2 — Find minimum cover:**
Use a prime implicant chart (PI chart) to select the minimum set of PIs.

**Application: F = Sm(0,4,8,10,11,12,14,15)**

Binary representations (ABCD):
```
0  = 0000   (0 ones)
4  = 0100   (1 one)
8  = 1000   (1 one)
10 = 1010   (2 ones)
11 = 1011   (3 ones)
12 = 1100   (2 ones)
14 = 1110   (3 ones)
15 = 1111   (4 ones)
```

**Column 1 — Single minterms grouped by 1-count:**

| Group | Minterm | ABCD |
|-------|---------|------|
| 0     | 0       | 0000 |
| 1     | 4       | 0100 |
|       | 8       | 1000 |
| 2     | 10      | 1010 |
|       | 12      | 1100 |
| 3     | 11      | 1011 |
|       | 14      | 1110 |
| 4     | 15      | 1111 |

**Column 2 — Pairs (differ by exactly 1 bit):**

| Minterms | ABCD | Used |
|----------|------|------|
| 0,4      | 0-00 | ✓ |
| 0,8      | -000 | ✓ |
| 4,12     | -100 | ✓ |
| 8,10     | 10-0 | ✓ |
| 8,12     | 1-00 | ✓ |
| 10,11    | 101- | ✓ |
| 10,14    | 1-10 | ✓ |
| 12,14    | 11-0 | ✓ |
| 11,15    | 1-11 | ✓ |
| 14,15    | 111- | ✓ |

**Column 3 — Quads (combine pairs that differ by 1 bit in one position):**

- (8,10) = 10-0 and (12,14) = 11-0: differ in B → **1--0** covers {8,10,12,14}
- (8,12) = 1-00 and (10,14) = 1-10: differ in C → **1--0** (same group, both marked used)
- (10,11) = 101- and (14,15) = 111-: differ in B → **1-1-** covers {10,11,14,15}
- (10,14) = 1-10 and (11,15) = 1-11: differ in D → **1-1-** (same group)

Pairs (0,4)=0-00 and (8,12)=1-00: differ in A and C — TWO bits differ → cannot combine.
Pairs (0,8)=-000 and (4,12)=-100: differ in B only → **--00** covers {0,4,8,12} ✓

Revised column 3:

| Minterms      | ABCD  | Expression |
|---------------|-------|-----------|
| 0,4,8,12      | --00  | C'D'      |
| 8,10,12,14    | 1--0  | AD'       |
| 10,11,14,15   | 1-1-  | AC        |

Check: (4,12) = -100 and (0,4) = 0-00 — these two have pattern mismatches in more than one position when combined, so only the pairs that directly combine are listed above.

Pairs not combined into quads (prime implicants from column 2):
- (0,4)=0-00 and (0,8)=-000: already subsumed by (0,4,8,12)
- (10,11)=101- and (12,14)=11-0: differ in A, C, D — cannot combine
- (11,15)=1-11 and (14,15)=111-: only combined into (10,11,14,15)

Remaining unused pairs from column 2: (10,11)=101- is subsumed by 1-1-; (11,15)=1-11 is subsumed by 1-1-; (14,15)=111- is subsumed by 1-1-.

Actually let me check: can (12,14)=11-0 combine with (14,15)=111-? These differ in C and D — two bits — cannot combine.

**Prime Implicants:**

| PI | Term | Covers |
|----|------|--------|
| P1 | C'D' | 0,4,8,12 |
| P2 | AD'  | 8,10,12,14 |
| P3 | AC   | 10,11,14,15 |

**Prime Implicant Chart:**

```
         | 0 | 4 | 8 | 10| 11| 12| 14| 15|
P1 (C'D')| X | X | X |   |   |  X|   |   |
P2 (AD') |   |   | X | X |   |  X|  X|   |
P3 (AC)  |   |   |   | X | X |   |  X|  X|
```

**Essential PIs:**
- m0: only P1 → **P1 essential**
- m4: only P1 → (confirmed)
- m11: only P3 → **P3 essential**
- m15: only P3 → (confirmed)

P1 and P3 selected. Remaining uncovered: {8,10,12,14}. P2 covers all of them.
- m8: P1 and P2. m12: P1 and P2. m10: P2 and P3. m14: P2 and P3.
Select **P2** to cover m10 and m14 (since m8 and m12 are covered by P1, but m10 needs P2 or P3 — P3 already selected covers m10 too). Actually P3 covers m10 ✓ and m14 ✓, so do we need P2?

Check: After P1 and P3: covered = {0,4,8,12,10,11,14,15}. All minterms covered! P2 is not needed.

**Minimal SOP: F = C'D' + AC**

Verification: F = C'D' + AC
- m0(0000): C'D'=1 ✓, m4(0100): C'D'=1 ✓, m8(1000): C'D'=1 ✓, m12(1100): C'D'=1 ✓
- m10(1010): AC=1 ✓, m11(1011): AC=1 ✓, m14(1110): AC=1 ✓, m15(1111): AC=1 ✓

---

### Question I3
**Describe multi-level logic optimisation. What are the trade-offs vs two-level logic?**

**Answer:**

**Two-level logic** (SOP or POS): any Boolean function implemented as one level of AND gates driving one OR gate (plus input inverters). Properties:
- Exactly 2 gate delays on any path (predictable timing)
- Can require exponentially many literals for complex functions
- Simple to synthesise; direct output of K-map/Q-M minimisation
- Technology: implemented in PLAs, PALs, and any standard cell library

**Multi-level logic**: gates are connected in chains of arbitrary depth. A key motivation is identifying **shared sub-expressions** — computing a sub-function once and reusing the result in multiple places, reducing total gate count and wire count.

**Key techniques:**

1. **Factoring** — extract a common factor from multiple terms:
   ```
   F = ABC + ABD + ACD  ->  F = A(BC + BD + CD)  ->  F = A(B(C+D) + CD)
   Literal count: 9  ->  7  ->  5
   ```

2. **Extraction** — identify a sub-expression present in multiple functions and compute it once:
   ```
   F1 = AB + AC + D       F2 = AB + AE
   Extract X = AB:
   F1 = X + AC + D        F2 = X + AE
   One AND gate shared instead of two.
   ```

3. **Decomposition** — split one function into a cascade of simpler functions:
   ```
   F(A,B,C,D,E) = G(A,B,H)  where  H = C'D + CE
   Allows F to be implemented as smaller, cascaded blocks.
   ```

4. **Substitution** — replace a signal with its Boolean expression (or vice versa) to find simplification opportunities.

**Trade-off comparison:**

| Property | Two-Level SOP | Multi-Level |
|----------|--------------|-------------|
| Delay | Low (2 levels fixed) | Higher (depth increases) |
| Area (gate/literal count) | Can be very large | Often much smaller |
| Power | Higher (more switching activity) | Lower (fewer gates, less capacitance) |
| Wiring complexity | High fan-in at output OR gate | More distributed |
| Design complexity | Systematic (Q-M, Espresso) | Requires algorithms (ABC, Espresso-II) |
| Technology mapping | Simple | Complex |
| Predictability | Deterministic timing | Path-dependent timing |

**When to choose each:**
- Two-level: timing-critical combinational paths, simple glue logic, PLA-based designs, when maximum speed matters more than area
- Multi-level: area-constrained ASICs, complex functions with natural sharing (arithmetic, control), FPGA LUT mapping (LUTs naturally implement small multi-level functions)

---

### Question I4
**Prove using Boolean algebra: AB + A'C + BC = AB + A'C (Consensus Theorem).**

**Answer:**

We want to prove BC is a redundant (consensus) term.

**Proof:**

```
BC = BC · 1                     [identity law]
   = BC · (A + A')              [complement law: A + A' = 1]
   = ABC + A'BC                 [distributive law]
```

Substitute into the full expression:
```
AB + A'C + BC = AB + A'C + ABC + A'BC
```

Apply absorption (P + PQ = P):
```
AB + ABC = AB(1 + C) = AB       [null law: 1+C = 1]
A'C + A'BC = A'C(1 + B) = A'C  [null law: 1+B = 1]
```

Therefore:
```
AB + A'C + BC = AB + A'C
```
**QED**

**Intuition — case analysis:**

Consider all cases for variable A:
- A=1: BC is covered by AB when B=1. When B=0, C doesn't matter because the remaining terms handle everything (AB=0, A'C=0). The BC term adds nothing new.
- A=0: BC is covered by A'C when C=1. When C=0, the BC term is 0 anyway.

In no case does BC contribute a 1 that is not already contributed by AB or A'C.

**Applications:**
1. **Hazard elimination**: BC is the bridge term between AB and A'C. Adding it eliminates the static-1 hazard that occurs when A transitions while B=C=1.
2. **Prime implicant redundancy**: The consensus theorem formally identifies which prime implicants can be removed from a minimum cover.
3. **Espresso irredundant step**: Detecting and removing consensus terms is central to finding minimal covers.

---

### Question I5
**A 4-variable function has minterms F = Sm(1,5,6,12,13) with don't-cares d(2,4). Find the minimal SOP.**

**Answer:**

K-map population (AB rows, CD columns, Gray code order):

Binary values: 1=0001, 2=0010(X), 4=0100(X), 5=0101, 6=0110, 12=1100, 13=1101

```
           CD
           00   01   11   10
AB   00  |  0  |  1  |  0  |  X  |   m0=0, m1=1, m3=0, m2=X
     01  |  X  |  1  |  0  |  1  |   m4=X, m5=1, m7=0, m6=1
     11  |  1  |  1  |  0  |  0  |   m12=1, m13=1, m15=0, m14=0
     10  |  0  |  0  |  0  |  0  |   all 0s
```

**Finding prime implicants (grouping 1s and Xs):**

Group A: {m4(X), m5, m12, m13} — AB=01 and AB=11, CD=00 and CD=01
  - A varies, B=1 fixed, C=0 fixed, D varies
  - Term: **BC'** (size 4)

Group B: {m1, m5, m4(X), m0=0?} — m4 has D=0 so won't join m1,m5. Try {m1,m5}:
  - m1=0001, m5=0101: A=0, C=0, D=1, B varies
  - Term: **A'C'D** (size 2)

Group C: {m4(X), m6} — m4=0100, m6=0110: A=0, B=1, D=0, C varies
  - Term: **A'BD'** (size 2)

Group D: {m2(X), m6} — m2=0010, m6=0110: A=0, C=1, D=0, B varies
  - Term: **A'CD'** (size 2)

Can we find larger groups? {m4(X), m6, m12, m14=0}: m14=0, cannot include. {m4(X), m6, m2(X), m0=0}: m0=0. No size-4 group for m6.

**Essential PI analysis:**

| Minterm | BC' | A'C'D | A'BD' | A'CD' |
|---------|-----|-------|-------|-------|
| m1      |     |   X   |       |       |
| m5      |  X  |   X   |       |       |
| m6      |     |       |   X   |   X   |
| m12     |  X  |       |       |       |
| m13     |  X  |       |       |       |

- m1 covered only by A'C'D → **A'C'D is essential**
- m12 covered only by BC' → **BC' is essential**
- m6 covered only by A'BD' or A'CD' — need to choose one

After selecting BC' (covers m5,m12,m13) and A'C'D (covers m1,m5):
Remaining uncovered: m6.
Both A'BD' and A'CD' cover m6 with equal cost (2 literals each). Both use a don't-care (m4 or m2).

Choose either; let's choose **A'BD'** (uses don't-care m4).

**Minimal SOP: F = BC' + A'C'D + A'BD'**

Literal count: 2 + 3 + 3 = 8 literals, 3 product terms.

---

### Question I6
**What is the difference between a prime implicant and an essential prime implicant? Why does the minimum cover always include all essential PIs?**

**Answer:**

**Prime implicant (PI):** A product term (implicant) such that removing any literal from it causes it to cover at least one minterm where F=0. In other words, it is a maximal implicant — it cannot be made larger while remaining an implicant of F.

**Essential prime implicant (EPI):** A prime implicant that is the ONLY prime implicant covering at least one minterm. If a minterm is covered by exactly one PI, that PI must be included in any valid cover — hence it is "essential."

**Why every EPI must be in the minimum cover:**

Proof by contradiction: Suppose there exists a minimum cover C that does NOT include essential PI P. By definition of EPI, there is some minterm m that only P covers. Since C does not include P, no other PI in C covers m. But then C is not a valid cover (m is uncovered) — contradiction. Therefore, every valid cover must include every EPI.

**Practical consequence:** In the Quine-McCluskey / prime implicant chart method:
1. Select all EPIs first
2. Remove from the chart all minterms covered by EPIs
3. Solve the remaining chart (secondary cover) — this is where it can become hard (the remaining problem may require branch-and-bound)

**The secondary cover problem** (after removing EPIs and dominated rows/columns) is in general NP-hard. For practical circuits it is usually small enough to solve by inspection or with simple heuristics (choose the PI covering the most uncovered minterms).

---

## Tier 3 — Advanced

### Question A1
**Explain dynamic hazards: conditions for occurrence, mechanism, and elimination strategy.**

**Answer:**

A **dynamic hazard** occurs when a signal output that should make exactly ONE transition (0→1 or 1→0) instead makes three or more transitions (e.g., 0→1→0→1). This differs from a static hazard, where a constant output glitches once.

**Necessary condition:** Dynamic hazards can ONLY occur in logic with **three or more levels of gates**. A correctly implemented two-level SOP/POS circuit, even with static hazards, cannot produce dynamic hazards.

**Mechanism:**

Consider an output F driven by three paths P1, P2, P3 with delays t1 < t2 < t3, responding to an input transition X: 0→1.

- Path P1 (fastest, delay t1): contributes a change that drives F HIGH
- Path P2 (intermediate, delay t2): contributes a change that drives F LOW
- Path P3 (slowest, delay t3): contributes a change that drives F HIGH (to its final stable value)

```
X      ___|‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾

F (ideal)  ___|‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾    One 0->1 transition

F (actual) ___|‾|_|‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾   Three transitions
                ^ ^
                | +-- third transition (P3 arrives)
                +---- second transition (P2 arrives, momentarily drives back low)
```

**Elimination strategies:**

1. **Reduce to two-level logic for the critical path**: A two-level implementation cannot have dynamic hazards. If the multi-level circuit can be partially flattened at the output stage, dynamic hazards are eliminated.

2. **Hazard-free decomposition**: Use algorithms (such as Seitz's approach) that factor multi-level logic while preserving hazard freedom. The key invariant is: always factor in a way that does not introduce new pairs of complementary paths.

3. **Synchronous design**: In fully synchronous circuits, dynamic hazards are generally tolerated. The glitches must settle before the setup time window of the next register. As long as worst-case path delay (including all glitches) meets setup time, the circuit is functionally correct. Dynamic hazards only cause extra power consumption (more switching), not functional errors.

4. **Asynchronous circuits**: Dynamic hazards are critical to avoid because there is no clock edge to "filter" them. Speed-independent and delay-insensitive design styles use specific gate primitives (C-elements) and circuit disciplines to guarantee hazard freedom.

**Common mistake:** Confusing dynamic hazards with oscillation. A dynamic hazard settles to the correct final value; an oscillating circuit never settles. Dynamic hazards are bounded in duration by the longest path delay.

---

### Question A2
**Compare exact minimisation (Quine-McCluskey) vs. Espresso. Why is exact minimisation NP-hard? What heuristics make Espresso efficient?**

**Answer:**

**Exact minimisation (Quine-McCluskey):**

Quine-McCluskey finds the provably minimum SOP cover — fewest product terms (primary objective), then fewest literals (secondary objective). The two-phase algorithm is:
1. Generate all prime implicants (exhaustive comparison)
2. Solve the prime implicant cover problem (minimum weighted set cover)

**Why it is NP-hard:**

Phase 1 can be exponential: a function of n variables can have up to 3^n / n prime implicants (a result from combinatorics — the Shannon expansion shows this bound). Generating all PIs from 2^n minterms requires O(n · 2^n) comparisons in the worst case.

Phase 2 is the **weighted minimum set cover problem**, which is NP-complete. The PI chart has minterms as rows and PIs as columns; finding the minimum-weight subset of columns covering all rows is equivalent to set cover. Unless P=NP, no polynomial-time exact algorithm exists.

**Espresso heuristics:**

Espresso (Brayton et al., 1984) finds near-minimal (typically optimal) solutions in polynomial time via iterative improvement on a "cover" (a set of cubes/implicants):

**Core operations:**

1. **Expand**: Enlarge each cube as much as possible without covering any OFF-set minterm (a point where F=0). This tends to generate prime implicants. Implementation: greedily drop literals one at a time, checking feasibility against the complement of F.

2. **Irredundant**: Given a set of (possibly redundant) prime implicants, find a minimum subset that still covers all ON-set minterms. Identifies "relatively essential" cubes (essential given the current cover) and removes the rest.

3. **Reduce**: Shrink each cube to be as small as possible while maintaining overall coverage. This de-primes cubes, allowing Expand in the next iteration to find different (potentially better) prime implicants. Reduce enables Espresso to escape local minima.

The algorithm iterates Expand-Irredundant-Reduce until no improvement is found.

**Supporting operations:**
- **Complement**: Computes the OFF-set (where F=0), required by Expand
- **Complement** uses the sharp (#) and disjoint sharp (##) operators on cube covers

**Practical performance comparison:**

| Property | Quine-McCluskey | Espresso |
|----------|-----------------|---------|
| Optimality guarantee | Exact minimum | Near-minimum (usually optimal) |
| Worst-case complexity | Exponential | Polynomial per iteration |
| Practical scalability | Impractical above ~16 variables | Works for 50+ variable functions |
| Don't-care handling | Supported | Fully supported (ON/OFF/DC sets) |
| Application | Teaching; small circuits | Industrial synthesis (Synopsys, Cadence) |

**Common mistake:** Assuming Espresso always finds the global minimum. On pathological inputs it can find suboptimal covers. For safety-critical exact minimisation, branch-and-bound exact solvers (such as those in the ABC synthesis system) are used.

---

### Question A3
**A 5-variable function F = Sm(0,4,8,12,16,20,24,28) is presented. Recognise the pattern and find the minimal SOP without drawing a full K-map.**

**Answer:**

**Step 1: Write minterms in binary (ABCDE, A=MSB).**

```
0  = 00000
4  = 00100
8  = 01000
12 = 01100
16 = 10000
20 = 10100
24 = 11000
28 = 11100
```

**Step 2: Observe the pattern.**

Every minterm has D=0 and E=0. The last two bits are always 00.

The remaining 3 bits (ABC) take values: 000, 001, 010, 011, 100, 101, 110, 111 — all 8 combinations.

**Step 3: Conclude.**

F = 1 whenever D=0 and E=0, regardless of A, B, C.

**Minimal SOP: F = D'E'**

This is a single product term covering a group of 8 (half the 5-variable space). The K-map would show 8 ones all in the D=0, E=0 corner, forming one large group.

**Verification:** The function has exactly 2^3 = 8 minterms (all combinations of ABC with DE=00), which is exactly Sm(0,4,8,12,16,20,24,28). ✓

**General principle:** When minterms are spaced by a constant power-of-2 interval starting from 0, they often correspond to a function where only the lower-order bits matter (or don't matter). In this case, the stride of 4 = 2^2 and starting at 0 suggests the last two bits (D,E) are both 0.

---

### Question A4
**Explain the Unate Covering Problem and its relationship to finding a minimum SOP cover.**

**Answer:**

**Definitions:**

A function f(x₁,...,xₙ) is **positive unate** in variable xᵢ if: whenever f=1, changing xᵢ from 0 to 1 (all others held fixed) cannot make f=0. Formally: for all points where xᵢ is the only variable changed, f never decreases. Equivalently, f can be written without xᵢ' (only xᵢ appears, not its complement).

A function is **negative unate** in xᵢ if it is monotone decreasing in xᵢ.

A function is **unate** if it is unate (positive or negative) in every variable. Unate functions are particularly well-behaved in minimisation: their prime implicant tables have special structure.

**The Unate Covering Problem (UCP):**

Given the prime implicant table M (rows = minterms, columns = PIs, M[i][j]=1 if PI j covers minterm i), find a minimum-cost set of columns S such that every row has at least one selected column.

This is equivalent to weighted minimum set cover, which is NP-complete in general. However, when the instance has the structure of a "unate" cover problem (the function represented by the PI table is unate), efficient algorithms exist:

- **Row dominance reduction**: If row i is dominated by row k (every PI covering i also covers k), then covering i automatically covers k — row k is redundant and can be removed.
- **Column dominance reduction**: If PI j dominates PI k (j covers everything k covers, with equal or lower cost), then k can be safely eliminated.

These reductions can often reduce the problem to trivial size for unate functions. For non-unate (binate) functions, branching is required.

**Branch-and-bound for the full problem:**

Most synthesis tools use a combination of:
1. **Essential PI selection** (always correct)
2. **Row/column dominance reductions** (always safe to apply)
3. **Binate branching**: select the column that appears most in the remaining table (best = most coverage) and branch on including/excluding it, pruning branches that cannot improve on the current best solution
4. **LP relaxation** for lower bounds: the LP relaxation of the integer set cover gives a lower bound on the optimal solution, used for pruning

**Connection to practical synthesis:**

Modern logic synthesis tools (Synopsys Design Compiler, Cadence Genus) break large circuits into sub-circuits of manageable size, apply Espresso-style heuristics for SOP minimisation, then use technology mapping algorithms (also covering problems) to select library cells. Understanding UCP illuminates why:
- Don't-cares dramatically help: they add "flexible" rows that can be satisfied by more columns, making the cover problem easier
- Shared sub-expressions (multi-level logic) fundamentally change the cover problem structure — it becomes a covering problem over a logic network, not just a PI table

---

## Quiz — Boolean Algebra and Minimisation

**Q1.** Which of the following correctly states De Morgan's theorem?

A) (A + B)' = A' + B'
B) (A · B)' = A' · B'
C) (A + B)' = A' · B'
D) (A · B)' = A + B

**Answer: C**

Explanation:
- A: Wrong — this mistakenly applies the complement to each operand but keeps the OR operator. Both the operands AND the operator must transform.
- B: Wrong — the operator AND must become OR. (A·B)' = A' + B', not A'·B'.
- C: Correct — (A+B)' = A'·B'. NOR equals bubbled AND.
- D: Wrong — (A·B)' = A'+B', not A+B (operands must be complemented).

---

**Q2.** In a K-map, a group of cells must have a size that is:

A) Any positive integer
B) A power of 2 (1, 2, 4, 8, ...)
C) A multiple of 4
D) An even number

**Answer: B**

Explanation: Groups must be powers of 2. Each doubling of group size eliminates exactly one variable (that variable appears both complemented and uncomplemented within the group, so it drops out of the product term). A non-power-of-2 group would correspond to a sum of product terms, not a single product term. Option C excludes valid group size 2. Option D excludes valid group size 1.

---

**Q3.** A 3-variable function has all 8 minterms set to 1. Its minimal SOP is:

A) F = A'B'C' + A'B'C + A'BC' + A'BC + AB'C' + AB'C + ABC' + ABC
B) F = A + B + C
C) F = 1
D) F = A' + B' + C'

**Answer: C**

Explanation: When all minterms are 1, the function is the constant 1, regardless of inputs. Option A is the full canonical (non-minimal) SOP. Option B is wrong: when A=0, B=0, C=0, A+B+C=0 but F should be 1. Option D is wrong: when A=1, B=1, C=1, A'+B'+C'=0 but F should be 1.

---

**Q4.** Adding the consensus term BC to the expression F = AB + A'C produces which effect?

A) Changes the truth table of F
B) Adds new 1-minterms to F
C) Eliminates a static-1 hazard without changing the function
D) Creates a static-0 hazard

**Answer: C**

Explanation: By the consensus theorem, BC is logically redundant — it is already implied by AB + A'C. The truth table is unchanged (no new minterms). However, BC acts as a "bridge" between the AB and A'C groups, ensuring the output stays HIGH during transitions on A when B=C=1. This directly eliminates the static-1 hazard. Option D is wrong — adding the consensus term eliminates, not creates, hazards.

---

**Q5.** Why is exact Boolean minimisation (e.g., Quine-McCluskey) not used for functions with 30+ variables in industrial synthesis?

A) It gives worse results than heuristic methods
B) The number of prime implicants and the minimum cover problem are both potentially exponential
C) It cannot handle don't-care conditions
D) It only works for two-variable functions

**Answer: B**

Explanation: Q-M is provably correct and handles don't-cares (option C is wrong; option D is wrong). However, an n-variable function can have up to 3^n/n prime implicants — for n=30 this is astronomically large. Furthermore, the minimum PI cover problem (selecting minimum PIs to cover all minterms) is NP-complete (equivalent to weighted set cover). For large designs, heuristic methods like Espresso give near-optimal results in practical time. They are not "worse" in any systematic sense for most real functions (option A is misleading).

---

*End of Boolean Algebra and Logic Minimisation*
