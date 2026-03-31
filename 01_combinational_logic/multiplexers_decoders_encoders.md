# Multiplexers, Decoders, and Encoders

## Prerequisites
- Boolean algebra and basic gate logic
- Minterm/maxterm representation
- Binary and Gray code numbering

---

## Concept Reference

### Multiplexer (MUX)

A 2^n-to-1 MUX selects one of 2^n data inputs D[0..2^n-1] based on n select signals S[n-1..0] and routes it to output Y.

```
Y = S1'S0'·D0 + S1'S0·D1 + S1·S0'·D2 + S1·S0·D3  (4-to-1 MUX)
```

- MUX as universal logic: a 2^n-to-1 MUX can implement ANY function of n+1 variables (or any function of n variables by fixing data inputs to 0/1).
- MUX trees: multiple smaller MUXes cascaded to build larger ones.

### Decoder

An n-to-2^n decoder activates exactly one of 2^n outputs based on n input bits.
Output i is HIGH when the binary input equals i (with enable=1).

```
-- 2-to-4 decoder:
Y0 = E · A1' · A0'    Y1 = E · A1' · A0
Y2 = E · A1  · A0'    Y3 = E · A1  · A0
```

- With an active-low enable, a decoder becomes a DEMUX.
- Decoders implement minterms directly: output i = minterm i.
- Any SOP function can be built by OR-ing the decoder outputs for the desired minterms.

### Encoder

An encoder converts a one-hot (single active input) signal to a binary code.

- A 4-to-2 encoder assumes exactly one input is active.
- A **priority encoder** resolves multiple simultaneous active inputs by selecting the highest-priority (typically highest-index) active input.

### 7-Segment Display Decoder

Maps a 4-bit BCD input to 7 segment-drive signals (a-g) for displaying decimal digits 0-9 on a 7-segment LED display. Don't-cares exist for BCD inputs 10-15.

---

## Tier 1 — Fundamentals

### Question F1
**Describe the operation of a 4-to-1 multiplexer. Write its Boolean expression and draw the truth table.**

**Answer:**

A 4-to-1 MUX has:
- 4 data inputs: D0, D1, D2, D3
- 2 select inputs: S1 (MSB), S0 (LSB)
- 1 output: Y
- (Optional) Enable input E

Operation: the select inputs form a 2-bit binary address. The output Y follows the data input whose index matches that address.

**Truth table:**

| S1 | S0 | Y  |
|----|----|----|
|  0 |  0 | D0 |
|  0 |  1 | D1 |
|  1 |  0 | D2 |
|  1 |  1 | D3 |

**Boolean expression:**

```
Y = S1'·S0'·D0 + S1'·S0·D1 + S1·S0'·D2 + S1·S0·D3
```

Each term is a product of:
- The minterm of the select variables (which select line is active)
- The corresponding data input (gating the selected data through)

**Gate-level implementation:**

```
S1' ----|           |
S0' ----|  AND_0    |
D0  ----|           |---\
                         |
S1' ----|           |    |
S0  ----|  AND_1    |    |
D1  ----|           |----+-----> Y
                         |
S1  ----|           |    |
S0' ----|  AND_2    |    |
D2  ----|           |---/
                         |
S1  ----|           |    |
S0  ----|  AND_3    |    |
D3  ----|           |---/
         (4-input OR gate at output)
```

**Why this matters:** The MUX structure directly mirrors the minterm expansion of a Boolean function. This makes MUXes extremely versatile as universal logic elements.

---

### Question F2
**Implement the function F(A,B,C) = Sm(1,3,5,6) using an 8-to-1 MUX.**

**Answer:**

An 8-to-1 MUX has 3 select inputs and 8 data inputs D0 through D7. Connect:
- Select inputs S2=A, S1=B, S0=C
- Data input Di = value of F at minterm i

Truth table of F:

| A | B | C | F | MUX input |
|---|---|---|---|-----------|
| 0 | 0 | 0 | 0 | D0 = 0    |
| 0 | 0 | 1 | 1 | D1 = 1    |
| 0 | 1 | 0 | 0 | D2 = 0    |
| 0 | 1 | 1 | 1 | D3 = 1    |
| 1 | 0 | 0 | 0 | D4 = 0    |
| 1 | 0 | 1 | 1 | D5 = 1    |
| 1 | 1 | 0 | 1 | D6 = 1    |
| 1 | 1 | 1 | 0 | D7 = 0    |

**Connection:**
- S2=A, S1=B, S0=C
- D0=0, D1=1, D2=0, D3=1, D4=0, D5=1, D6=1, D7=0

This is the most direct MUX-based implementation: the MUX acts as a lookup table (LUT). This is literally how FPGA logic cells work — the 8-to-1 MUX is a 3-input LUT where the data inputs are the SRAM configuration bits.

**Common mistake:** Assigning select inputs in the wrong order (e.g., S2=C instead of S2=A). The MSB select must correspond to the MSB variable (A in this case) to correctly address each minterm.

---

### Question F3
**Implement the same function F(A,B,C) = Sm(1,3,5,6) using a 4-to-1 MUX (not an 8-to-1 MUX). You may use gates for the data inputs.**

**Answer:**

A 4-to-1 MUX has 2 select inputs. Use A and B as selects, and express F as a function of C for each (A,B) combination.

For each combination of A and B, determine F as a function of C:

| A | B | F when C=0 | F when C=1 | F as f(C) |
|---|---|------------|------------|-----------|
| 0 | 0 |     0      |     1      | F = C     |
| 0 | 1 |     0      |     1      | F = C     |
| 1 | 0 |     0      |     1      | F = C     |
| 1 | 1 |     1      |     0      | F = C'    |

**MUX connections:**
- S1=A, S0=B
- D0 = C  (when A=0, B=0: F=C)
- D1 = C  (when A=0, B=1: F=C)
- D2 = C  (when A=1, B=0: F=C)
- D3 = C' (when A=1, B=1: F=C')

This uses only one NOT gate in addition to the 4-to-1 MUX, which is much cheaper than an 8-to-1 MUX. The key insight: any 3-variable function can be implemented with a 4-to-1 MUX by using the third variable (or its complement or constants 0/1) as data inputs.

**General rule:** Any function of n+1 variables can be implemented with a 2^n-to-1 MUX using the remaining variable (and possibly its complement) as data inputs.

---

### Question F4
**Explain how a 3-to-8 decoder can implement any SOP function.**

**Answer:**

A 3-to-8 decoder with inputs A2, A1, A0 produces 8 outputs Y0 through Y7, where Yi = 1 if and only if the binary input equals i (with enable active).

**Key property:** Each output Yi is exactly the **minterm** m_i of the 3 input variables.
- Y0 = A2'·A1'·A0' = m0
- Y1 = A2'·A1'·A0  = m1
- ...
- Y7 = A2·A1·A0    = m7

**Implementing an SOP function:** Any SOP function is a sum (OR) of minterms. To implement F = Sm(1,3,5,6):
- Connect the outputs Y1, Y3, Y5, Y6 to a 4-input OR gate
- The OR gate output is F

```
A2 ---|       |--- Y0
A1 ---|  3-to-8|--- Y1 ---\
A0 ---|  Dec  |--- Y2     |
      |       |--- Y3 ----+---[4-input OR]--- F
      |       |--- Y4     |
      |       |--- Y5 ----/
      |       |--- Y6 ----/
      |       |--- Y7
```

**Advantages:**
- Simple, direct implementation: just wire the required outputs to an OR gate
- Can implement multiple functions simultaneously by using different OR combinations of the same decoder outputs
- Area-efficient when multiple functions share the same input variables (the decoder is shared)

**Disadvantage:** Requires a 2^n decoder for n-variable functions, which grows exponentially. For large n, this is impractical.

**NAND implementation:** If the decoder has active-low outputs (as many real decoders do), use a NAND gate instead of OR: NAND(Y1', Y3', Y5', Y6') = (Y1·Y3·Y5·Y6)' = ... Actually, for active-low outputs: the outputs are Yi' = 1 when input ≠ i. To get the SOP with active-low outputs: use NAND gate inputs — NAND(Y1', Y3', Y5', Y6') produces F' via De Morgan if we are careful. More simply: OR-ing active-high decoder outputs gives the SOP directly.

---

### Question F5
**What is a priority encoder? Design a 4-to-2 priority encoder (highest input index wins) and write its truth table.**

**Answer:**

A **priority encoder** accepts multiple simultaneous active inputs and outputs the binary code of the highest-priority (here: highest-index) active input. Unlike a simple encoder, it is valid even when multiple inputs are simultaneously active.

For a 4-to-2 priority encoder with inputs I3, I2, I1, I0 (I3 = highest priority) and outputs Y1, Y0 (plus a Valid output V indicating at least one input is active):

**Priority truth table** (X = don't-care, highest active index wins):

| I3 | I2 | I1 | I0 | Y1 | Y0 | V |
|----|----|----|----|----|----|---|
| 0  | 0  | 0  | 0  |  0 |  0 | 0 |
| 0  | 0  | 0  | 1  |  0 |  0 | 1 |
| 0  | 0  | 1  | X  |  0 |  1 | 1 |
| 0  | 1  | X  | X  |  1 |  0 | 1 |
| 1  | X  | X  | X  |  1 |  1 | 1 |

**Boolean expressions (from truth table / K-map):**

```
Y1 = I3 + I2
Y0 = I3 + I2'·I1
V  = I3 + I2 + I1 + I0
```

**Verification:**
- I3=1, I2=1, I1=0, I0=0: Y1=1+1=1, Y0=1+0=1 → output 11 = 3 ✓ (I3 wins)
- I3=0, I2=1, I1=1, I0=0: Y1=0+1=1, Y0=0+0·1=0 → output 10 = 2 ✓ (I2 wins)
- I3=0, I2=0, I1=1, I0=1: Y1=0+0=0, Y0=0+1·1=1 → output 01 = 1 ✓ (I1 wins)
- I3=0, I2=0, I1=0, I0=1: Y1=0, Y0=0+1·0=0 → output 00 = 0 ✓ (I0 wins)

**Common mistake:** Forgetting the valid (V) output. Without V, the all-zero output is ambiguous — it could mean I0 is active OR no inputs are active. The valid signal disambiguates.

---

### Question F6
**Design the logic for a single segment (segment 'a') of a 7-segment display decoder for BCD input.**

**Answer:**

A 7-segment display has segments labeled a through g:

```
 _
|_|   a = top horizontal
|_|   b = top-right vertical
      c = bottom-right vertical
      d = bottom horizontal
      e = bottom-left vertical
      f = top-left vertical
      g = middle horizontal
```

Segment 'a' is the TOP horizontal bar. It is ON (1) for digits: 0,2,3,5,6,7,8,9 and OFF for digits 1,4.

Truth table for segment 'a' (BCD input DCBA, common-anode display, segment HIGH = ON):

| D | C | B | A | Digit | a |
|---|---|---|---|-------|---|
| 0 | 0 | 0 | 0 |   0   | 1 |
| 0 | 0 | 0 | 1 |   1   | 0 |
| 0 | 0 | 1 | 0 |   2   | 1 |
| 0 | 0 | 1 | 1 |   3   | 1 |
| 0 | 1 | 0 | 0 |   4   | 0 |
| 0 | 1 | 0 | 1 |   5   | 1 |
| 0 | 1 | 1 | 0 |   6   | 1 |
| 0 | 1 | 1 | 1 |   7   | 1 |
| 1 | 0 | 0 | 0 |   8   | 1 |
| 1 | 0 | 0 | 1 |   9   | 1 |
| 1 | 0 | 1 | 0 |  10   | X |
| 1 | 0 | 1 | 1 |  11   | X |
| 1 | 1 | 0 | 0 |  12   | X |
| 1 | 1 | 0 | 1 |  13   | X |
| 1 | 1 | 1 | 0 |  14   | X |
| 1 | 1 | 1 | 1 |  15   | X |

K-map for 'a' (D,C rows; B,A columns):

```
           BA
           00   01   11   10
DC   00  |  1  |  0  |  1  |  1  |
     01  |  0  |  1  |  1  |  1  |
     11  |  X  |  X  |  X  |  X  |
     10  |  1  |  1  |  X  |  X  |
```

Groupings:
- {m0,m2,m8,m10(X)}: D varies, C=0, B varies, A=0 → **C'A'**  (wait: m0=0000,m2=0010,m8=1000,m10=1010: C=0,A=0,B varies,D varies → C'A')
- {m5,m7,m13(X),m15(X)}: C=1,A=1,B varies,D varies → **CA**
- {m2,m3,m6,m7}: D=0,C varies,B=1,A varies... m2=0010,m3=0011,m6=0110,m7=0111: D=0,B=1 → **D'B**
- {m8,m9,m10(X),m11(X)}: D=1,C=0,B varies,A varies → **DC'**

Let me verify coverage: a=1 at {0,2,3,5,6,7,8,9}
- C'A' covers: m0,m2,m8 (and X:m10) ✓ — covers 0,2,8
- D'B covers: m2,m3,m6,m7 ✓ — covers 2,3,6,7
- CA covers: m5,m7 (and X:m13,m15) ✓ — covers 5,7
- DC' covers: m8,m9 (and X:m10,m11) ✓ — covers 8,9

Check: 0(C'A')✓, 2(C'A',D'B)✓, 3(D'B)✓, 5(CA)✓, 6(D'B)✓, 7(D'B,CA)✓, 8(C'A',DC')✓, 9(DC')✓. All covered.

**Segment 'a' = C'A' + D'B + CA + DC'**

This can be factored: C'A' + CA = (C XOR A)' — but let's leave it in SOP.

**Common mistake:** Not using don't-cares for BCD inputs 10-15. Without don't-cares, the expression is more complex, requiring more gates than necessary.

---

## Tier 2 — Intermediate

### Question I1
**Build a 16-to-1 MUX from 4-to-1 MUXes. How many 4-to-1 MUXes are needed? Draw the tree structure.**

**Answer:**

**Required MUX count:**

A 16-to-1 MUX requires 4 select bits (2^4 = 16). Using 4-to-1 MUXes (2 select bits each):

- Level 1: 4 MUXes, each selecting from 4 data inputs — 4 × 4-to-1 = 16 inputs, 4 outputs. Select bits S1, S0 control all level-1 MUXes.
- Level 2: 1 MUX, selecting from the 4 level-1 outputs. Select bits S3, S2 control this MUX.

**Total: 5 four-to-1 MUXes**

**Tree structure:**

```
D[0..3]   ---> MUX_A (sel: S1,S0) --\
D[4..7]   ---> MUX_B (sel: S1,S0) ---+---> MUX_OUT (sel: S3,S2) ---> Y
D[8..11]  ---> MUX_C (sel: S1,S0) ---/
D[12..15] ---> MUX_D (sel: S1,S0) --/
```

**Signal routing:**
- S1, S0 (2 LSBs) are shared by all 4 level-1 MUXes — they select WHICH input within each group of 4
- S3, S2 (2 MSBs) select WHICH group of 4

**Delay analysis:**
- 2-level tree: 2 × t_MUX (where t_MUX is the delay through one 4-to-1 MUX)
- Direct 16-to-1 implementation: also 1 stage, but t_MUX is larger due to higher fan-in

**General formula:** To build a 2^n-to-1 MUX from 2^k-to-1 MUXes:
- Levels required: ceil(n/k)
- MUXes per level l from top: (2^n) / (2^k)^l
- Total MUXes: (2^n - 1) / (2^k - 1)

For n=4, k=2: Total = (16-1)/(4-1) = 15/3 = 5 ✓

---

### Question I2
**Implement the function F(A,B,C,D) = Sm(0,2,4,6,8,10,12,14) using the minimum-size MUX possible (smaller than 16-to-1).**

**Answer:**

**Step 1: Recognise the pattern.**

All minterms are even numbers (D=0). The function is:
- F=1 when D=0, regardless of A, B, C

This suggests F = D', which is just a NOT gate. But the question asks for a MUX implementation.

**Step 2: Use a 2-to-1 MUX with D as select.**

A 2-to-1 MUX: Y = S'·D0 + S·D1

Connect: S=D, D0=1, D1=0
- D=0: Y = 1·1 + 0·0 = 1 ✓
- D=1: Y = 0·1 + 1·0 = 0 ✓

**A single 2-to-1 MUX with D as select, D0=1, D1=0 implements F = D'.**

This is the minimum-size MUX solution. The simplification is possible because F depends only on one variable (D). Recognising variable independence is key to MUX minimisation.

**Alternative with 8-to-1 MUX (if independence not recognised):**

Use A, B, C as selects. For each (A,B,C) combination, F depends only on D:
- When A=0,B=0,C=0: F = D' → D0 = D'? No: minterms 0(D=0→F=1) and 1(D=1→F=0) → F=D'. But MUX data must be constants or D.
- Wait — the 8-to-1 MUX with 3 select bits would need 8 data inputs. Each input would be D' (the function of D for every (A,B,C) combination). So all 8 data inputs = D' → the output is D' always. This works but wastes 8 inputs.

**Lesson:** Always look for variable independence before choosing MUX size. A function of k variables can be implemented with a 2^(k-1)-to-1 MUX (using the remaining variable as a data input).

---

### Question I3
**Show how a 3-to-8 decoder can be used for address decoding in a memory system with the following memory map: RAM (0x0000-0x1FFF), ROM (0x2000-0x3FFF), I/O (0x4000-0x5FFF), and Unused (0x6000-0x7FFF).**

**Answer:**

**Address space:** 15-bit address (0x0000 to 0x7FFF = 32 KB total).

The top 3 bits (A14, A13, A12) select the 8 KB region (since 2^13 = 8 KB = 0x2000 increment).

Wait: the regions are 8 KB each (0x2000 = 8192 bytes). Addresses 0x0000-0x1FFF use A14..A0 where A14=0, A13=0 → top 2 bits = 00.

With 15-bit addresses, bits A[14:13] select the 16 KB region:
- A[14:13] = 00 → 0x0000-0x3FFF
- A[14:13] = 01 → 0x4000-0x7FFF

But we have 4 regions of 8 KB each. Bits A[14:12] (top 3 bits) select the 8 KB region:
- A[14:12] = 000 → 0x0000-0x1FFF → RAM
- A[14:12] = 001 → 0x2000-0x3FFF → ROM
- A[14:12] = 010 → 0x4000-0x5FFF → I/O
- A[14:12] = 011 → 0x6000-0x7FFF → Unused
- A[14:12] = 100..111 → 0x8000-0xFFFF → not in our map

**Decoder connection:**

```
A14 --> [S2]              Y0 = CS_RAM (active high chip select for RAM)
A13 --> [S1] 3-to-8 Dec  Y1 = CS_ROM (chip select for ROM)
A12 --> [S0]  (EN=1)     Y2 = CS_IO  (chip select for I/O)
                          Y3 = UNUSED
                          Y4..Y7 = not used in this range
```

In practice, chip selects are active-low. Use decoder with active-low outputs:
- Connect decoder outputs directly to active-low CS pins of RAM, ROM, and I/O peripherals
- Y0' = CS_RAM# (asserted low when address is in RAM range)

**Propagation consideration:** The decoder must resolve before the address is presented to the selected memory device. This is why A[14:12] (the high-order bits that don't change within a burst) are typically decoded faster than the lower address bits used for row/column addressing.

**Expanding the decoder:** To decode a 16-bit address space with multiple regions, cascade two 3-to-8 decoders:
- Use A15 to enable one decoder (A15=0) and the other decoder via A15' (A15=1)
- This gives 16 decoded outputs for all 8 KB regions of a 64 KB space

---

### Question I4
**Compare the area and delay of implementing F(A,B,C,D) = Sm(0,1,2,5,8,9,10,11,12,13,14,15) using: (a) a 16-to-1 MUX, (b) a 4-to-1 MUX with gates, and (c) minimised two-level logic.**

**Answer:**

**Step 1: Minimise F.**

K-map (AB rows, CD columns):

```
           CD
           00   01   11   10
AB   00  |  1  |  1  |  0  |  1  |   m0,m1,m2
     01  |  0  |  1  |  0  |  0  |   m5
     11  |  1  |  1  |  1  |  1  |   m12-m15 (all)
     10  |  1  |  1  |  1  |  1  |   m8-m11 (all)
```

Groups:
- {m8-m15}: A=1 → term **A** (group of 8)
- {m0,m1,m2,m12,m13,m14}: D=0 or A=1... Let me re-examine.
  - m0=0000,m1=0001,m2=0010: three separate minterms in AB=00
  - m5=0101: single minterm

Actually: AB=10 row (m8,m9,m10,m11 = 1000,1001,1010,1011) all 1s.
AB=11 row (m12,m13,m14,m15 = 1100,1101,1110,1111) all 1s.

Group 1: Entire bottom two rows (A=1): {m8,m9,m10,m11,m12,m13,m14,m15} → **A**

Remaining: m0,m1,m2,m5 (in AB=00 and AB=01 rows).

Group 2: {m0,m1}: A=0,B=0,C=0,D varies → A'B'C'
Group 3: {m0,m2}: A=0,B=0,D=0,C varies → A'B'D'
  → {m0,m1,m2} can't form a group of 4 (not a power of 2 covering these exact 3).
  Best pair groups: {m0,m1}=A'B'C' and {m0,m2}=A'B'D' — both PI2 and PI3 with m0 covered twice.

Group for m5: {m1,m5}: A=0,C=0,D=1,B varies → A'C'D

Actually let me recheck. m0=0, m1=1, m2=2, m5=5.
- {m0,m1}: differ in D only → A'B'C'
- {m0,m2}: differ in C only → A'B'D'
- {m1,m5}: differ in B only → A'C'D
- Can {m0,m1,m2} extend? No (3 is not a power of 2).

EPI: m2 only covered by A'B'D'. m5 only covered by A'C'D. m1 covered by A'B'C' and A'C'D.

Essential: A, A'B'D', A'C'D. These cover m8-m15, m0,m2, m1,m5.
Remaining: just m0 — covered by A'B'D' ✓. All covered.

**F = A + A'B'D' + A'C'D**

**(a) 16-to-1 MUX implementation:**
- Connect S3=A, S2=B, S1=C, S0=D
- Data inputs: D0=1, D1=1, D2=1, D3=0, D4=0, D5=1, D6=0, D7=0, D8..D15=1
- Area: 1 large MUX (typically ~16 AND gates + 1 OR gate for gate-level implementation, plus 4 inverters)
- Delay: t_MUX (single MUX delay, 1 level of selection logic)
- Pros: no design time, no minimisation needed; functions as a LUT

**(b) 4-to-1 MUX with additional gates:**

Use A,B as selects, express F as function of C,D for each (A,B):

| A | B | F(C,D) | C D: 00 01 11 10 | Expression |
|---|---|--------|------------------|------------|
| 0 | 0 | varies | 1  1  0  1 | C'D'+C'D+CD' = D'+C'... = C'+D'? No. m=Sm(0,1,2)=C'D'+C'D+CD'=C'(D'+D)+CD'=C'+CD'=C'+D' |
| 0 | 1 | varies | 0  1  0  0 | C'D |
| 1 | 0 | 1      | 1  1  1  1 | 1 (all 1s) |
| 1 | 1 | 1      | 1  1  1  1 | 1 (all 1s) |

So:
- D0 = C' + D' (needs 1 AND + 1 OR + 2 NOT, or equivalently C'D NAND'd: (C·D)')
- D1 = C'D (needs 1 AND + 1 NOT)
- D2 = 1
- D3 = 1

Total: 4-to-1 MUX + 1 NAND gate + 1 AND gate + 1 NOT gate ≈ 4 gates
Delay: max(t_input_logic) + t_MUX = 1 gate + 1 MUX delay

**(c) Two-level logic: F = A + A'B'D' + A'C'D**

Implementation: 1 NOT (A'), 1 NOT (B'), 1 NOT (C'), 1 NOT (D'), 3 AND gates + 1 OR gate
Area: approximately 8 gates (with shared inverters: maybe 4 inverters + 3 ANDs + 1 OR = 8 gates)
Delay: t_NOT + t_AND + t_OR = 3 gate delays

**Comparison summary:**

| Method | Area | Delay | Design Effort |
|--------|------|-------|--------------|
| 16-to-1 MUX | Largest (16 ANDs + OR) | 1 MUX delay | Zero (copy truth table) |
| 4-to-1 MUX + gates | Medium (1 MUX + 4 gates) | 1 gate + 1 MUX | Moderate |
| Minimised two-level | Smallest (~8 gates) | 3 gate delays | Highest |

MUX-based designs trade area for design simplicity. Minimised logic trades design effort for reduced area. FPGAs use the LUT (16-to-1 MUX) approach because the design effort is handled by synthesis tools.

---

### Question I5
**Design a 4-bit binary-to-Gray code converter and a Gray-to-binary converter using XOR gates. Explain why XOR is the natural operation for Gray code.**

**Answer:**

**Gray code** is a sequence of n-bit codes where adjacent codes differ in exactly one bit. Gray code eliminates the multiple-bit glitches that occur in binary counting (e.g., 3=011 → 4=100 changes three bits simultaneously).

**Binary to Gray conversion:**

The relationship:
```
G[3] = B[3]               (MSB is unchanged)
G[2] = B[3] XOR B[2]
G[1] = B[2] XOR B[1]
G[0] = B[1] XOR B[0]     (adjacent bits XOR'd)
```

General formula: G[i] = B[i+1] XOR B[i] for i < n-1; G[n-1] = B[n-1]

**Verification (3→4 transition):**
- Binary 3 = 0011: Gray = 0 XOR 0, 0 XOR 1, 1 XOR 1 = {0,0,1,0} but G[3]=B[3]=0 → Gray(3) = 0010
- Binary 4 = 0100: G[3]=0, G[2]=0 XOR 1=1, G[1]=1 XOR 0=1, G[0]=0 XOR 0=0 → Gray(4) = 0110
- Difference: 0010 vs 0110 — only bit G[2] differs ✓ (single bit change)

**Gray to Binary conversion:**

The inverse relationship (must propagate from MSB):
```
B[3] = G[3]
B[2] = G[3] XOR G[2]   = B[3] XOR G[2]
B[1] = B[2] XOR G[1]
B[0] = B[1] XOR G[0]
```

General formula: B[i] = B[i+1] XOR G[i] (ripple from MSB to LSB)

Alternatively: B[i] = XOR of all Gray bits from MSB down to position i.
```
B[3] = G[3]
B[2] = G[3] XOR G[2]
B[1] = G[3] XOR G[2] XOR G[1]
B[0] = G[3] XOR G[2] XOR G[1] XOR G[0]
```

**Why XOR is natural:**

Gray code is defined by the property: G[i] tells you whether bit i in the binary representation changed from the previous count. The XOR operation detects change (outputs 1 when inputs differ), so it directly encodes the Gray property. The inverse (Gray→binary) involves accumulating all changes from the MSB, which is a running XOR (prefix-XOR scan).

**Verilog implementation:**

```verilog
// Binary to Gray
module bin2gray #(parameter N = 4) (
    input  [N-1:0] bin,
    output [N-1:0] gray
);
    assign gray = bin ^ (bin >> 1);  // Shift and XOR — elegant one-liner
endmodule

// Gray to Binary
module gray2bin #(parameter N = 4) (
    input  [N-1:0] gray,
    output [N-1:0] bin
);
    integer i;
    reg [N-1:0] bin_r;
    always @(*) begin
        bin_r[N-1] = gray[N-1];           // MSB unchanged
        for (i = N-2; i >= 0; i = i - 1)
            bin_r[i] = bin_r[i+1] ^ gray[i]; // Ripple XOR
    end
    assign bin = bin_r;
endmodule
```

---

## Tier 3 — Advanced

### Question A1
**Prove that a 2^n-to-1 MUX is functionally complete (universal). What is the minimum MUX size needed to implement any Boolean function of n variables?**

**Answer:**

**Claim:** A 2^n-to-1 MUX with n select inputs can implement any Boolean function of n variables.

**Proof:**

Any Boolean function F(x_{n-1}, ..., x_1, x_0) of n variables is completely defined by its truth table — a sequence of 2^n output values, one for each of the 2^n input combinations.

A 2^n-to-1 MUX with select inputs S_{n-1}=x_{n-1}, ..., S_0=x_0 has data inputs D_0, D_1, ..., D_{2^n - 1}. Its output is:
```
Y = sum over all i of [minterm_i(x_{n-1},...,x_0) · D_i]
```

Setting D_i = F(i) (the value of F at minterm i, which is either 0 or 1), we get:
```
Y = sum over all i of [minterm_i · F(i)]
```

This is the canonical minterm expansion of F, which equals F exactly for all input combinations.

Since F is arbitrary and we can set each D_i independently to 0 or 1, the MUX can implement ANY function of n variables. **QED**

**Minimum MUX size for n variables:**

The 2^n-to-1 MUX above is the naive solution. We can do better:

**A 2^(n-1)-to-1 MUX can implement any function of n variables** using one variable (and possibly its complement) as data inputs.

**Proof:** Let x_0 be the "residue" variable. For each assignment of (x_{n-1},...,x_1), the function F is a function of x_0 alone — and any function of one variable is one of: 0, 1, x_0, or x_0'.

Use (x_{n-1},...,x_1) as the 2^(n-1) select inputs and for each selection address i, set the data input D_i to the appropriate function of x_0:
- F(i,0)=0, F(i,1)=0: D_i = 0 (constant 0)
- F(i,0)=1, F(i,1)=1: D_i = 1 (constant 1)
- F(i,0)=0, F(i,1)=1: D_i = x_0 (pass x_0)
- F(i,0)=1, F(i,1)=0: D_i = x_0' (pass x_0')

So a 2^(n-1)-to-1 MUX with one possible inverter is sufficient for any n-variable function.

**Can we do better?** In theory, a 2^(n-2)-to-1 MUX can implement functions of n variables using 2-variable functions (of x_1,x_0) as data inputs, but those 2-variable sub-functions require additional gates, partially defeating the purpose.

**Minimum for specific cases:**
- Any function of 3 variables: 4-to-1 MUX (with one possible inverter on the third variable)
- Any function of 4 variables: 8-to-1 MUX (with functions of one variable as data)
- Any function of n variables: 2^(n-1)-to-1 MUX

**Connection to FPGAs:** Modern FPGA logic elements use 6-input LUTs, which are 64-to-1 MUXes. This means they can implement any Boolean function of up to 6 variables directly, with no additional logic.

---

### Question A2
**Design a 32-to-5 priority encoder for a 32-level interrupt controller. Discuss implementation strategies: tree structure, iterative approach, and cascading 8-to-3 encoders. Estimate gate count and delay.**

**Answer:**

**Problem:** 32 interrupt inputs I[31:0] (I[31] = highest priority). Output: 5-bit binary code of the highest-active input, plus a valid signal.

**Strategy 1: Tree structure using 8-to-3 priority encoders**

Build from 4-to-2 primitives or 8-to-3 encoders cascaded in a tree.

**8-to-3 priority encoder** with group-enable outputs: takes 8 inputs I[7:0], outputs 3-bit code Y[2:0] and GS (group select, asserted if any input is active).

**Level 1 (four 8-to-3 encoders):**
- PE0: handles I[7:0]   — produces Y0[2:0], GS0
- PE1: handles I[15:8]  — produces Y1[2:0], GS1
- PE2: handles I[23:16] — produces Y2[2:0], GS2
- PE3: handles I[31:24] — produces Y3[2:0], GS3 (highest priority group)

**Level 2 (one 4-to-2 priority encoder):**
Takes GS3, GS2, GS1, GS0 as inputs, produces 2-bit group code G[1:0] indicating which group has the highest-priority active interrupt.

**Output assembly:**
```
Y[4:3] = G[1:0]               (which group wins — top 2 bits)
Y[2:0] = selected PE's Y[2:0] (position within winning group)
VALID  = GS3 | GS2 | GS1 | GS0
```

The output MUX selects Y[2:0] from the winning PE:
```verilog
always @(*) begin
    case (G)
        2'b11: Y[2:0] = Y3;
        2'b10: Y[2:0] = Y2;
        2'b01: Y[2:0] = Y1;
        2'b00: Y[2:0] = Y0;
    endcase
end
```

**Gate count estimate:**
- Each 8-to-3 PE: ~15-20 gates (using cascaded 2-to-1 priority cells)
- 4-to-2 PE: ~8 gates
- Output MUX (4-to-1, 3-bit): ~15 gates
- Total: 4×18 + 8 + 15 ≈ 95 gates

**Delay:** 2 PE delays + 1 MUX delay ≈ 3 logic levels

**Strategy 2: Iterative (linear chain)**

```
Compare I[31] with remaining:
if I[31]: output = 31
else compare I[30] with remaining: ...
```

This is implemented as a priority chain with each cell passing priority to the next:

```
Cell_i: EO_i = EI_i · I_i'    (EI = enable-in, EO = enable-out)
         Y_i  = EI_i · I_i     (this input wins if enabled)
```

Chain: EI_31 = 1 (always enabled), EO_31 = EI_30 = I_31', EO_30 = EI_29 = I_31'·I_30', ...

Binary encoding from Y[31:0] requires another encoder stage.

**Delay:** O(n) — 32 gate delays for 32 levels. This is too slow.

**Strategy 3: Full parallel tree (Wallace-tree style)**

Use a 4-level binary tree where each level combines adjacent priority outputs:
- Level 0: 16 two-input priority comparators (I[2k+1] vs I[2k]) → 16 priority outputs
- Level 1: 8 comparators on level-0 winners
- Level 2: 4 comparators
- Level 3: 2 comparators
- Level 4: 1 comparator → final winner

Plus a 5-level OR-AND tree for binary encoding.

**Delay:** O(log n) = 5 levels — much better than linear.

**Production implementation (Verilog):**

```verilog
module priority_enc_32 (
    input  [31:0] req,      // interrupt requests, req[31] = highest priority
    output reg [4:0] code,  // binary code of highest priority request
    output valid            // at least one request active
);
    assign valid = |req;    // OR-reduction: any bit set?

    always @(*) begin
        // Priority encoded using casez (z = don't-care, matches 0 or 1)
        casez (req)
            32'b1???_????_????_????_????_????_????_????: code = 5'd31;
            32'b01??_????_????_????_????_????_????_????: code = 5'd30;
            32'b001?_????_????_????_????_????_????_????: code = 5'd29;
            32'b0001_????_????_????_????_????_????_????: code = 5'd28;
            // ... (continue for all 32 levels)
            32'b0000_0000_0000_0000_0000_0000_0000_0001: code = 5'd0;
            default: code = 5'd0;
        endcase
    end
endmodule
```

The synthesis tool will implement the casez as a priority encoder tree automatically.

---

### Question A3
**You need to decode a 20-bit address bus into 64 chip-select signals, each selecting 16 KB of memory. Describe the decoder architecture, including how to handle partial decoding and the implications for system design.**

**Answer:**

**Address space analysis:**
- 20-bit address → 2^20 = 1 MB total address space
- 64 regions of 16 KB each: 64 × 16 KB = 1 MB (covers entire space exactly)
- 16 KB = 2^14 bytes → lower 14 bits (A[13:0]) are the offset within each region
- Upper 6 bits (A[19:14]) select among 64 regions → need a 6-to-64 decoder

**Architecture:**

A 6-to-64 decoder can be built as a 2-level tree:
- Level 1: Two 3-to-8 decoders — one for A[19:17] and one for A[16:14]
- Level 2: 64 AND gates, one per output, each combining one output from each level-1 decoder

```
A[19:17] ---> 3-to-8 Decoder A (outputs: row[7:0])
A[16:14] ---> 3-to-8 Decoder B (outputs: col[7:0])

CS[i*8 + j] = row[i] AND col[j]   for i,j in {0..7}
```

This requires 2 decoders + 64 AND gates. Total gates: 2×(3 NOT + 8 AND_3) + 64 AND_2 ≈ 6 + 16 + 64 = 86 gates.

**Delay:** 2 gate levels (3-to-8 decoder) + 1 AND gate = 3 gate delays

**Partial decoding:**

Partial decoding uses fewer address bits than needed to fully uniquely identify each region — typically ignoring some lower address bits. This means a single physical device responds to multiple address ranges ("mirrors").

**Example:** A 4 KB RAM that only decodes A[19:12] (8 bits) but not A[11] appears at addresses 0x00000 and 0x00800 (mirrored at every 4 KB boundary if only 12 bits are decoded).

**Implications:**
1. **Address aliasing / mirroring**: Reads and writes to different addresses hit the same physical memory. Can simplify hardware (fewer decoder inputs) but complicates software (programmer must know the mapping).
2. **Debugging hazard**: A bug that writes to an "unused" address may corrupt memory if it falls in a mirrored region.
3. **Bus snooping / cache coherency**: Partial decoding can confuse cache controllers that assume each physical address maps to exactly one location.
4. **Security**: In embedded systems, partial decoding can expose registers to unintended access from nearby addresses.

**Full decoding best practice:**
For clean system design, always decode all relevant address bits. The 6-to-64 decoder above fully decodes A[19:14], leaving A[13:0] as the intra-region offset — no aliasing within the 1 MB space.

**Enable chain for multiple devices:**

In a real system, a global enable (from the memory controller's chip-select timing logic) gates the decoder:
- Add EN input to both level-1 decoders
- Only assert EN during the correct bus cycle phase
- This prevents glitches during address bus transitions from falsely activating chip selects

---

## Quiz — Multiplexers, Decoders, and Encoders

**Q1.** A 4-to-1 MUX is used to implement F(A,B,C). A and B are connected to the select inputs. Which of the following can NOT appear as a data input?

A) 0 (logic constant)
B) 1 (logic constant)
C) C
D) A (used again as data input)

**Answer: D**

Explanation: The data inputs to a MUX must be functions of the variables NOT used as select inputs. Since A is already a select input, using A as a data input would create a dependency mismatch (the selection itself depends on A, so using A as data would create an algebraic dependency that changes the semantics). Practically, A as data and A as select would mean the selection and the value depend on the same signal — while this is not strictly illegal in hardware, it defeats the systematic approach of using the third variable (C here) or constants as data. The valid data inputs are: 0, 1, C, C'.

---

**Q2.** A 3-to-8 decoder with outputs Y0..Y7 is used to implement F = Sm(2,5,7). Which outputs should be OR-ed together?

A) Y0, Y1, Y3, Y4, Y6
B) Y2, Y5, Y7
C) Y2', Y5', Y7'
D) All outputs except Y2, Y5, Y7

**Answer: B**

Explanation: A decoder output Yi is HIGH when the input equals i (minterm i is true). To implement F = Sm(2,5,7), connect Y2, Y5, and Y7 to an OR gate. The output is 1 whenever any of minterm 2, 5, or 7 is active — which is exactly F. Option A gives the complement function (F'). Option C gives the AND of complements, which by De Morgan equals (Y2+Y5+Y7)' = F'. Option D is equivalent to A (the complement).

---

**Q3.** A priority encoder has inputs I3=1, I2=1, I1=0, I0=1 (I3 = highest priority). The output code is:

A) 00 (representing I0)
B) 01 (representing I1)
C) 10 (representing I2)
D) 11 (representing I3)

**Answer: D**

Explanation: A priority encoder outputs the code of the HIGHEST priority active input. I3 is the highest priority and it is active (1), so the output is 11 (binary for 3), representing I3. The other active inputs (I2, I0) are ignored because I3 has higher priority. A simple encoder would be undefined or give wrong results when multiple inputs are active — priority encoders solve this.

---

**Q4.** How many 4-to-1 MUXes are needed to build a 64-to-1 MUX?

A) 16
B) 20
C) 21
D) 64

**Answer: C**

Explanation: Using the formula (2^n - 1)/(2^k - 1) where n=6 (log2(64)) and k=2 (log2(4)):
Total = (64-1)/(4-1) = 63/3 = 21.
Breakdown: Level 1 has 16 MUXes (64 inputs → 16 outputs). Level 2 has 4 MUXes (16 → 4). Level 3 has 1 MUX (4 → 1). Total: 16+4+1 = 21.

---

**Q5.** In a 7-segment decoder for BCD digits, unused input combinations (1010-1111) are treated as:

A) Logic errors that must output a specific pattern
B) Don't-care conditions that simplify logic minimisation
C) Active patterns that illuminate all segments
D) Conditions requiring output = 0 on all segments

**Answer: B**

Explanation: BCD digits only use inputs 0000-1001. Inputs 1010-1111 never occur in a valid BCD system, so they are don't-care conditions. Treating them as don't-cares (X) allows the K-map minimiser to include or exclude them from groups as convenient, typically resulting in simpler expressions. Options A, C, and D all fix the output for invalid inputs to a specific value, which wastes the don't-care flexibility and results in more complex logic.

---

*End of Multiplexers, Decoders, and Encoders*
