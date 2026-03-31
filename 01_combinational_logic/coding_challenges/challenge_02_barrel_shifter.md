# Challenge 02: Barrel Shifter

## Problem Statement

Design and implement an N-bit barrel shifter supporting:
1. Logical left shift
2. Logical right shift
3. Arithmetic right shift (sign-extending)
4. Left rotation and right rotation

Your solution must cover:
- MUX-based log2(N) stage architecture with full derivation
- Gate count and critical path analysis
- Verilog and VHDL implementations for N=8 (parameterisable)
- Comparison with shift-register (sequential) approach

**Constraints:**
- Combinational implementation only — no sequential logic.
- Shift amount is a log2(N)-bit input; for N=8, shift amount is 3 bits [2:0].
- All shift and rotate operations unified in a single circuit.

---

## Background

### What is a Barrel Shifter?

A barrel shifter shifts or rotates an N-bit word by an arbitrary amount (0 to N-1)
in a single combinational step. Unlike a shift register that takes N clock cycles to
shift N positions, a barrel shifter achieves any shift in one propagation delay through
a log2(N)-stage MUX tree.

**Applications:**
- ALU shift/rotate operations in processors (ARM, RISC-V, x86)
- Bit manipulation in cryptography (AES SubBytes, SHA rotation constants)
- Data alignment for memory controllers (aligning misaligned loads/stores)
- Fixed-point scaling (shift by k = multiply/divide by 2^k)

---

## Part 1: Architecture

### Log2(N) Stage MUX Design

The key insight: decompose the shift amount S into binary and apply one MUX stage
per bit of S. For an 8-bit barrel shifter, S[2:0] ranges from 0 to 7:

```
Stage 0: controlled by S[0] — shift by 0 or 1 position
Stage 1: controlled by S[1] — shift by 0 or 2 positions
Stage 2: controlled by S[2] — shift by 0 or 4 positions

Total shift = 4*S[2] + 2*S[1] + 1*S[0]   (binary decomposition)
Stages = log2(8) = 3, each has 8 two-input MUX cells
Total MUX count = N * log2(N) = 8 * 3 = 24 two-input MUXes
```

### Block Diagram (8-bit Logical Left Shift)

```
Input D[7:0]
     |
     v
+-----------+
|  Stage 0  |  S[0]=0: pass through unchanged
| (by 0/1)  |  S[0]=1: shift left 1, insert 0 at bit 0
+-----------+
     |
     v
+-----------+
|  Stage 1  |  S[1]=0: pass through unchanged
| (by 0/2)  |  S[1]=1: shift left 2, insert 0s at bits [1:0]
+-----------+
     |
     v
+-----------+
|  Stage 2  |  S[2]=0: pass through unchanged
| (by 0/4)  |  S[2]=1: shift left 4, insert 0s at bits [3:0]
+-----------+
     |
Output D_shifted[7:0]
```

### Stage Logic Equations

For stage k (shift amount 2^k), each output bit i is:

**Logical Left Shift:**
```
out[i] = S[k] ? (i >= 2^k ? in[i - 2^k] : 0) : in[i]
```

**Logical Right Shift:**
```
out[i] = S[k] ? (i + 2^k < N ? in[i + 2^k] : 0) : in[i]
```

**Arithmetic Right Shift** (vacated MSBs filled with sign bit):
```
out[i] = S[k] ? (i + 2^k < N ? in[i + 2^k] : sign_bit) : in[i]
where sign_bit = original_input[N-1]   -- MUST be the pre-shift sign bit
```

**Left Rotation** (wraps around, no fill):
```
out[i] = S[k] ? in[(i - 2^k + N) mod N] : in[i]
```

**Right Rotation:**
```
out[i] = S[k] ? in[(i + 2^k) mod N] : in[i]
```

---

## Part 2: Gate Count and Delay Analysis

### Gate Count

| Component                         | N=8   | N=32  | N=64  |
|-----------------------------------|-------|-------|-------|
| 2:1 MUXes per stage               | 8     | 32    | 64    |
| Stages = log2(N)                  | 3     | 5     | 6     |
| Total 2:1 MUXes (one operation)   | 24    | 160   | 384   |
| Gates per 2:1 MUX (NAND-based)    | 4     | 4     | 4     |
| Total NAND-equivalent gates       | 96    | 640   | 1536  |

### Propagation Delay

Critical path traverses log2(N) MUX stages in series:

```
t_barrel = log2(N) * t_MUX

N=8:   3 * t_MUX   (e.g., 3 * 0.08 ns = 0.24 ns at 7nm)
N=32:  5 * t_MUX
N=64:  6 * t_MUX
```

**Comparison with sequential shift register:**

| Approach          | Latency for 32-bit, shift by 31 | Area    |
|-------------------|---------------------------------|---------|
| Sequential shift  | 31 clock cycles                 | N FFs   |
| Barrel shifter    | 5 * t_MUX (~0.5 ns)             | N*log2N MUXes |

The barrel shifter trades silicon area (~5x) for ~60x lower latency (at 500 MHz clock,
31 cycles = 62 ns vs 0.5 ns combinational).

**Funnel shifter extension:** A 64-bit funnel shifter concatenates two 64-bit words into a
128-bit input and extracts any 64-bit window using log2(128)=7 MUX stages. A single funnel
shifter implements both left and right shifts without an operation select MUX.

---

## Part 3: Explicit 8-bit Verilog (Gate-Level Clarity)

```verilog
// Explicit 8-bit unified barrel shifter
// OP encoding:
//   3'b000: logical left shift (LLS)
//   3'b001: logical right shift (LRS)
//   3'b010: arithmetic right shift (ARS)
//   3'b011: left rotate (LRT)
//   3'b100: right rotate (RRT)

module barrel_shifter_8 (
    input  wire [7:0] data_in,
    input  wire [2:0] shift_amt,
    input  wire [2:0] op,
    output reg  [7:0] data_out
);
    // Sign bit captured before any shifting
    wire sign_bit = data_in[7];

    // Stage wires for each operation
    reg [7:0] lls0, lls1;  // logical left shift after stage 0, 1
    reg [7:0] lrs0, lrs1;
    reg [7:0] ars0, ars1;
    reg [7:0] lrt0, lrt1;
    reg [7:0] rrt0, rrt1;

    // -------------------------------------------------------
    // Stage 0: shift by 0 or 1 (controlled by shift_amt[0])
    // -------------------------------------------------------
    always @(*) begin
        // Logical left shift by 1: MSB lost, LSB filled with 0
        lls0 = shift_amt[0] ? {data_in[6:0], 1'b0}       : data_in;
        // Logical right shift by 1: LSB lost, MSB filled with 0
        lrs0 = shift_amt[0] ? {1'b0, data_in[7:1]}        : data_in;
        // Arithmetic right shift by 1: LSB lost, MSB filled with sign
        ars0 = shift_amt[0] ? {sign_bit, data_in[7:1]}    : data_in;
        // Left rotate by 1: MSB wraps to LSB
        lrt0 = shift_amt[0] ? {data_in[6:0], data_in[7]}  : data_in;
        // Right rotate by 1: LSB wraps to MSB
        rrt0 = shift_amt[0] ? {data_in[0], data_in[7:1]}  : data_in;
    end

    // -------------------------------------------------------
    // Stage 1: shift by 0 or 2 (controlled by shift_amt[1])
    // -------------------------------------------------------
    always @(*) begin
        lls1 = shift_amt[1] ? {lls0[5:0], 2'b00}          : lls0;
        lrs1 = shift_amt[1] ? {2'b00, lrs0[7:2]}           : lrs0;
        ars1 = shift_amt[1] ? {{2{sign_bit}}, ars0[7:2]}   : ars0;
        lrt1 = shift_amt[1] ? {lrt0[5:0], lrt0[7:6]}       : lrt0;
        rrt1 = shift_amt[1] ? {rrt0[1:0], rrt0[7:2]}       : rrt0;
    end

    // -------------------------------------------------------
    // Stage 2: shift by 0 or 4 (controlled by shift_amt[2])
    // -------------------------------------------------------
    always @(*) begin
        case (op)
            3'b000: data_out = shift_amt[2] ? {lls1[3:0], 4'b0000}        : lls1;
            3'b001: data_out = shift_amt[2] ? {4'b0000, lrs1[7:4]}         : lrs1;
            3'b010: data_out = shift_amt[2] ? {{4{sign_bit}}, ars1[7:4]}   : ars1;
            3'b011: data_out = shift_amt[2] ? {lrt1[3:0], lrt1[7:4]}       : lrt1;
            3'b100: data_out = shift_amt[2] ? {rrt1[3:0], rrt1[7:4]}       : rrt1;
            default: data_out = data_in;
        endcase
    end

endmodule
```

### Parameterisable Version

```verilog
// Parameterisable barrel shifter using generate construct
// Demonstrates how synthesis tools unroll the log2(N) stage structure

module barrel_shifter #(
    parameter N      = 8,
    parameter STAGES = 3    // Must equal $clog2(N)
) (
    input  wire [N-1:0]      data_in,
    input  wire [STAGES-1:0] shift_amt,
    input  wire [2:0]        op,
    output reg  [N-1:0]      data_out
);
    // Stage arrays: [stage][bit]
    // Using 2D reg — synthesis unrolls completely
    reg [N-1:0] stage [0:STAGES];
    reg [N-1:0] stage_rs [0:STAGES];  // right shift
    reg [N-1:0] stage_ar [0:STAGES];  // arithmetic right shift
    reg [N-1:0] stage_lr [0:STAGES];  // left rotate
    reg [N-1:0] stage_rr [0:STAGES];  // right rotate

    wire sign_in = data_in[N-1];
    integer k, i;

    always @(*) begin
        stage[0]    = data_in;
        stage_rs[0] = data_in;
        stage_ar[0] = data_in;
        stage_lr[0] = data_in;
        stage_rr[0] = data_in;

        for (k = 0; k < STAGES; k = k + 1) begin
            for (i = 0; i < N; i = i + 1) begin
                // Logical left shift
                if (shift_amt[k])
                    stage[k+1][i]    = (i >= (1<<k)) ? stage[k][i-(1<<k)] : 1'b0;
                else
                    stage[k+1][i]    = stage[k][i];

                // Logical right shift
                if (shift_amt[k])
                    stage_rs[k+1][i] = (i+(1<<k) < N) ? stage_rs[k][i+(1<<k)] : 1'b0;
                else
                    stage_rs[k+1][i] = stage_rs[k][i];

                // Arithmetic right shift
                if (shift_amt[k])
                    stage_ar[k+1][i] = (i+(1<<k) < N) ? stage_ar[k][i+(1<<k)] : sign_in;
                else
                    stage_ar[k+1][i] = stage_ar[k][i];

                // Left rotate
                if (shift_amt[k])
                    stage_lr[k+1][i] = stage_lr[k][(i-(1<<k)+N) % N];
                else
                    stage_lr[k+1][i] = stage_lr[k][i];

                // Right rotate
                if (shift_amt[k])
                    stage_rr[k+1][i] = stage_rr[k][(i+(1<<k)) % N];
                else
                    stage_rr[k+1][i] = stage_rr[k][i];
            end
        end

        case (op)
            3'b000:  data_out = stage[STAGES];
            3'b001:  data_out = stage_rs[STAGES];
            3'b010:  data_out = stage_ar[STAGES];
            3'b011:  data_out = stage_lr[STAGES];
            3'b100:  data_out = stage_rr[STAGES];
            default: data_out = data_in;
        endcase
    end
endmodule
```

### Testbench

```verilog
module tb_barrel_shifter_8;
    reg  [7:0] data_in;
    reg  [2:0] shift_amt, op;
    wire [7:0] data_out;

    barrel_shifter_8 dut (.data_in(data_in), .shift_amt(shift_amt),
                          .op(op), .data_out(data_out));

    task verify;
        input [7:0] din;
        input [2:0] sh, operation;
        input [7:0] expected;
        input [63:0] label;
        begin
            data_in = din; shift_amt = sh; op = operation;
            #5;
            if (data_out !== expected)
                $display("FAIL [%s]: in=0x%02h sh=%0d => got 0x%02h, exp 0x%02h",
                         label, din, sh, data_out, expected);
            else
                $display("PASS [%s]: in=0x%02h sh=%0d => 0x%02h", label, din, sh, data_out);
        end
    endtask

    initial begin
        // Logical left shift
        verify(8'h01, 3, 3'b000, 8'h08, "LLS");  // 0x01 << 3 = 0x08
        verify(8'hFF, 4, 3'b000, 8'hF0, "LLS");  // 0xFF << 4 = 0xF0
        verify(8'h81, 1, 3'b000, 8'h02, "LLS");  // MSB lost

        // Logical right shift
        verify(8'h80, 3, 3'b001, 8'h10, "LRS");  // 0x80 >> 3 = 0x10
        verify(8'hFF, 4, 3'b001, 8'h0F, "LRS");

        // Arithmetic right shift (sign extension)
        verify(8'h80, 3, 3'b010, 8'hF0, "ARS");  // sign=1: fill with 1s
        verify(8'h40, 3, 3'b010, 8'h08, "ARS");  // sign=0: fill with 0s

        // Left rotate
        verify(8'h81, 1, 3'b011, 8'h03, "LRT");  // 1000_0001 ROL1 = 0000_0011
        verify(8'h81, 4, 3'b011, 8'h18, "LRT");  // 1000_0001 ROL4 = 0001_1000

        // Right rotate
        verify(8'h81, 1, 3'b100, 8'hC0, "RRT");  // 1000_0001 ROR1 = 1100_0000
        verify(8'h81, 4, 3'b100, 8'h18, "RRT");  // 1000_0001 ROR4 = 0001_1000

        $finish;
    end
endmodule
```

---

## Part 4: VHDL Implementation

```vhdl
library ieee;
use ieee.std_logic_1164.all;

entity barrel_shifter_8 is
    port (
        data_in   : in  std_logic_vector(7 downto 0);
        shift_amt : in  std_logic_vector(2 downto 0);
        op        : in  std_logic_vector(2 downto 0);
        data_out  : out std_logic_vector(7 downto 0)
    );
end entity barrel_shifter_8;

architecture rtl of barrel_shifter_8 is
    -- Stage signals after each of the three MUX stages
    signal lls0, lls1 : std_logic_vector(7 downto 0);
    signal lrs0, lrs1 : std_logic_vector(7 downto 0);
    signal ars0, ars1 : std_logic_vector(7 downto 0);
    signal lrt0, lrt1 : std_logic_vector(7 downto 0);
    signal rrt0, rrt1 : std_logic_vector(7 downto 0);
    signal sign_bit   : std_logic;
begin
    sign_bit <= data_in(7);

    -- Stage 0: shift/rotate by 0 or 1
    lls0 <= data_in(6 downto 0) & '0'             when shift_amt(0) = '1' else data_in;
    lrs0 <= '0' & data_in(7 downto 1)             when shift_amt(0) = '1' else data_in;
    ars0 <= sign_bit & data_in(7 downto 1)         when shift_amt(0) = '1' else data_in;
    lrt0 <= data_in(6 downto 0) & data_in(7)       when shift_amt(0) = '1' else data_in;
    rrt0 <= data_in(0) & data_in(7 downto 1)       when shift_amt(0) = '1' else data_in;

    -- Stage 1: shift/rotate by 0 or 2
    lls1 <= lls0(5 downto 0) & "00"               when shift_amt(1) = '1' else lls0;
    lrs1 <= "00" & lrs0(7 downto 2)               when shift_amt(1) = '1' else lrs0;
    ars1 <= sign_bit & sign_bit & ars0(7 downto 2) when shift_amt(1) = '1' else ars0;
    lrt1 <= lrt0(5 downto 0) & lrt0(7 downto 6)   when shift_amt(1) = '1' else lrt0;
    rrt1 <= rrt0(1 downto 0) & rrt0(7 downto 2)   when shift_amt(1) = '1' else rrt0;

    -- Stage 2: shift/rotate by 0 or 4; feed into operation select MUX
    process(shift_amt, op, lls1, lrs1, ars1, lrt1, rrt1, sign_bit)
        variable lls2, lrs2, ars2, lrt2, rrt2 : std_logic_vector(7 downto 0);
    begin
        if shift_amt(2) = '1' then
            lls2 := lls1(3 downto 0) & "0000";
            lrs2 := "0000" & lrs1(7 downto 4);
            ars2 := sign_bit & sign_bit & sign_bit & sign_bit & ars1(7 downto 4);
            lrt2 := lrt1(3 downto 0) & lrt1(7 downto 4);
            rrt2 := rrt1(3 downto 0) & rrt1(7 downto 4);
        else
            lls2 := lls1;
            lrs2 := lrs1;
            ars2 := ars1;
            lrt2 := lrt1;
            rrt2 := rrt1;
        end if;

        case op is
            when "000"  => data_out <= lls2;
            when "001"  => data_out <= lrs2;
            when "010"  => data_out <= ars2;
            when "011"  => data_out <= lrt2;
            when "100"  => data_out <= rrt2;
            when others => data_out <= data_in;
        end case;
    end process;

end architecture rtl;
```

---

## Summary

| Design Aspect | Barrel Shifter | Sequential Shift Register |
|---|---|---|
| Latency | log2(N) * t_MUX (combinational) | Up to N clock cycles |
| Area | N * log2(N) MUXes | N flip-flops |
| Operations | All in one cycle | One position per cycle |
| Suitable for | ALU, cryptography, alignment | Serial data streams |

**Common interview mistakes:**
1. Using the current stage's sign bit for arithmetic right shift — the sign bit must
   be captured from the original input before any stage modifies it. Stages 1 and 2
   must use `data_in[N-1]`, not the sign bit of the stage-0 or stage-1 output.
2. Confusing rotation direction — left rotation moves bits toward the MSB; the bit
   shifted off the top wraps to bit 0.
3. Forgetting the `+N` term in left-rotate modulo: `(i - 2^k + N) mod N` is needed
   because `i - 2^k` can be negative.
4. Claiming the barrel shifter has zero delay — it has log2(N) MUX delays, just
   independent of the shift amount.
