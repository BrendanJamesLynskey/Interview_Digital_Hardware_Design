# Clock and Reset Design

## Overview

Clock and reset design underlies every sequential circuit. In interviews, this topic tests whether a candidate understands not just textbook theory but the practical challenges of building reliable hardware: metastability, glitch-free switching, synchronizer failure rates, and reset topology. These topics appear in both junior and senior-level interviews.

---

## Fundamentals

### Q1. What is clock skew and clock jitter? How do they affect setup and hold timing?

**Answer:**

**Clock skew** is the spatial variation in clock arrival time at different flip-flops in the same clock domain, caused by different routing delays in the clock distribution network.

**Clock jitter** is the temporal variation in clock edge arrival time at a single node, caused by noise on the power supply, substrate coupling, PLL phase noise, and thermal effects.

**Effect on setup time:**

```
Setup slack = T_clk - T_skew_penalty - T_jitter - T_setup - T_comb_delay

Where:
  T_skew_penalty = skew that reduces effective clock period
                 = arrival_time(destination FF clock) - arrival_time(source FF clock)
                 (positive skew = destination clock arrives later = tightens setup)
  T_jitter = total jitter (peak-to-peak or sigma-based value from STA)
```

**Effect on hold time:**

```
Hold slack = T_comb_delay + T_source_FF_Cq - T_skew - T_hold

Where T_skew now helps (destination clock arriving earlier than source tightens hold)
```

**Key insight:** Setup and hold violations have opposite sensitivity to clock skew. A clock distribution network with positive skew (destination clock later) helps setup but hurts hold. This is why hold time violations are fixed with buffer insertion (adding delay to the data path) rather than clock adjustment.

**Clock uncertainty in STA:** STA tools apply a "clock uncertainty" value that encompasses both jitter and a margin for any unmodeled variation. Typical values: 50-200 ps for on-chip clocks; can exceed 1 ns for clocks crossing PCB.

---

### Q2. What is a clock tree and why is it needed?

**Answer:**

A **clock tree** (or clock distribution network) is a hierarchical network of buffers and wires that distributes a single clock source to all flip-flops in a chip with controlled, minimized skew.

**Why a clock tree is necessary:**

Without a clock tree, a single driver would need to drive thousands to millions of flip-flop clock pins simultaneously. This creates two problems:

1. **Excessive fanout load:** A standard buffer can drive ~40 fF of load. A million flip-flops present ~40 nF total, requiring the driver to source ~40 mA instantaneously. Wire resistance and capacitance cause the clock edge to be severely degraded.

2. **Skew from wire length:** Different flip-flops are at different distances from the clock source. Without buffering and equalization, the clock edge at a far flip-flop might arrive 5+ nanoseconds later than at a near flip-flop.

**Clock tree structure:**

```
Clock Source (PLL output)
        |
   [Global Buffer]
    /          \
[Regional]  [Regional]
  Buffer      Buffer
  /   \       /   \
[Leaf][Leaf] [Leaf][Leaf]  <- final buffers driving FF clock pins
  |     |      |     |
 FF    FF     FF    FF
```

**CTS (Clock Tree Synthesis)** is the EDA step (after placement, before routing) that automatically builds this tree. The tool targets:
- Minimum skew (often < 50 ps for modern designs).
- Minimum insertion delay (added latency from source to FF clock pin).
- Balanced power consumption across branches.

**Clock buffers vs clock inverters:** Clock trees frequently use inverter pairs (two inverters = one buffer) because CMOS inverters have better driving capability than buffers for the same area. Pairs maintain polarity.

---

### Q3. What is a two-flop synchronizer? When must it be used and what are its limitations?

**Answer:**

A **two-flop synchronizer** (2FF synchronizer) is the standard circuit for safely transferring a single-bit asynchronous signal from one clock domain to another:

```verilog
module sync_2ff (
    input  wire clk_dst,   // Destination domain clock
    input  wire rst_n,
    input  wire data_in,   // Signal from source clock domain
    output wire data_out   // Synchronized output in destination domain
);
    reg ff1, ff2;

    always @(posedge clk_dst or negedge rst_n) begin
        if (!rst_n) begin
            ff1 <= 1'b0;
            ff2 <= 1'b0;
        end else begin
            ff1 <= data_in;    // First stage: may be metastable
            ff2 <= ff1;        // Second stage: metastability resolved (with high probability)
        end
    end

    assign data_out = ff2;
endmodule
```

**Why two flops?** The first flip-flop samples data_in asynchronously to its clock. If the setup or hold time is violated, its output enters a **metastable** state -- an indeterminate voltage between 0 and 1. Metastability resolves exponentially with time. The second flip-flop gives the first flip-flop one full clock cycle to resolve before sampling it. After one period of a typical modern flip-flop, the probability of remaining metastable is negligibly small (~10^-20 or less).

**Failure rate calculation:**

```
MTBF = exp(T_resolve / tau) / (f_src x f_dst x T_window)

Where:
  T_resolve = one destination clock period - setup time of FF2
  tau       = metastability time constant of the flip-flop (~10-30 ps)
  f_src     = frequency of source domain
  f_dst     = frequency of destination domain
  T_window  = aperture window (setup + hold time of FF1, ~50-100 ps)
```

For a well-designed synchronizer at 1 GHz, MTBF > 10^10 years, which is acceptable.

**Limitations:**
1. Only safe for single-bit signals. Multi-bit buses crossing clock domains require a different approach (Gray coding or FIFOs).
2. Adds 1-2 cycle latency.
3. The two flip-flops MUST be placed physically adjacent (to avoid routing delays between them that would reduce T_resolve) and must not be separated by the synthesis tool. Use `dont_touch` or false path constraints appropriately.

---

### Q4. How do you safely cross a multi-bit bus across clock domains?

**Answer:**

Multi-bit signals cannot use a simple 2FF synchronizer because the bits might change at different times and be captured in inconsistent states (e.g., a 32-bit counter incrementing from 0x0000FFFF to 0x00010000 might be captured as 0x00010000 or 0x0000FFFF or 0x0001FFFF or 0x0000FFFE depending on which bits have crossed).

**Three safe approaches:**

**1. Gray code encoding (for counters and binary values):**
- Convert the binary value to Gray code (only 1 bit changes per increment).
- Synchronize each bit independently with a 2FF synchronizer.
- Convert back to binary in the destination domain.
- Valid only for monotonically incrementing/decrementing values.
- FIFO read/write pointers are the canonical application.

```verilog
// Binary to Gray
assign gray = (binary >> 1) ^ binary;

// Gray to Binary
always @(*) begin
    binary_out[MSB] = gray_in[MSB];
    for (i = MSB-1; i >= 0; i--)
        binary_out[i] = binary_out[i+1] ^ gray_in[i];
end
```

**2. Handshake protocol (for infrequent, multi-bit data):**
- Source domain asserts REQ and presents stable data.
- REQ is synchronized to destination domain.
- Destination samples data, asserts ACK.
- ACK is synchronized back to source domain.
- Source deasserts REQ on seeing ACK.
- Latency: ~4-6 destination clock periods + 4-6 source clock periods.
- Use for: slow-changing configuration registers, status signals.

**3. Asynchronous FIFO (for streaming data):**
- Data is written by the source clock domain and read by the destination clock domain.
- Read and write pointers are maintained in their respective domains as Gray-coded values.
- Each pointer is synchronized (2FF) to the other domain for full/empty detection.
- Used for: AXI clock domain crossing bridges, serial interface FIFOs, audio sample rate conversion.

**Common mistake:** Using two 2FF synchronizers independently for two bits that must be captured as an atomic pair (e.g., a valid bit and its data). The valid bit synchronizer and data bit synchronizer have independent metastability resolution. If valid resolves 1 but data resolves 0, the receiver captures invalid data alongside a valid indication. Use a FIFO or handshake instead.

---

### Q5. What is clock gating? How is an ICG (Integrated Clock Gate) cell implemented?

**Answer:**

**Clock gating** disables the clock to a group of flip-flops when those flip-flops are not needed, eliminating the dynamic power from unnecessary clock edge transitions (which can be 30-40% of total chip power).

**Naive (incorrect) implementation:**

```verilog
// WRONG: Creates a glitch if enable changes while clk is high
assign gated_clk = clk & enable;
```

This can create a glitch (a short spurious pulse) if `enable` transitions while `clk` is high, because the AND gate output immediately reflects the AND result.

**Correct implementation: Latch-based ICG cell**

```verilog
// ICG: Integrated Clock Gate
// The enable is latched on the FALLING edge of clk (when clk is low)
// This ensures enable is stable during the rising edge and cannot cause glitches

module icg (
    input  wire clk,
    input  wire enable,
    input  wire test_enable,    // For DFT: force clock on during scan
    output wire gated_clk
);
    reg enable_latch;

    // Level-sensitive latch, transparent when clk is LOW
    always @(clk or enable or test_enable) begin
        if (!clk)
            enable_latch <= enable | test_enable;
    end

    assign gated_clk = clk & enable_latch;
endmodule
```

**Why latch on falling edge?**
- When CLK is low: latch is transparent, enable_latch tracks enable.
- When CLK is high: latch is opaque, enable_latch is frozen. The AND gate output cannot change while CLK is high, preventing glitches.
- The enable_latch can only change when CLK goes from high to low. By the time CLK rises again, enable_latch has been stable for half a clock period.

**Design rules:**
- ICG cells must be placed close to the flip-flops they gate (short gated clock wire).
- The enable signal must meet setup time to the ICG latch's falling-edge sample point. STA must check this path.
- Test_enable (or scan_enable) input allows DFT tools to force the clock on during scan chain testing.

---

## Intermediate

### Q6. How do you implement glitch-free clock multiplexing?

**Answer:**

A clock multiplexer selects between two (or more) clock sources. If implemented naively (2:1 mux), switching the select signal while a clock is running can create a glitch -- a pulse narrower than the hold time of downstream flip-flops, causing incorrect behavior.

**Glitch-free mux design:**

The key idea is to de-assert the current clock only when it is low (gate it off with a latch), then assert the new clock only when it is also low. Both conditions must be satisfied before the switch occurs.

```verilog
module glitch_free_mux (
    input  wire clk0,
    input  wire clk1,
    input  wire select,     // 0: clk0, 1: clk1
    output wire clk_out
);
    reg latch0, latch1;
    wire select_sync0, select_sync1;

    // Synchronize select to each clock domain
    // (2FF sync for each, abbreviated here)
    assign select_sync0 = ~select & ~latch1;  // Use clk0 only if clk1 not yet active
    assign select_sync1 =  select & ~latch0;  // Use clk1 only if clk0 not yet active

    // Latch-based enable: transparent when clock is LOW
    always @(clk0 or select_sync0)
        if (!clk0) latch0 <= select_sync0;

    always @(clk1 or select_sync1)
        if (!clk1) latch1 <= select_sync1;

    assign clk_out = (clk0 & latch0) | (clk1 & latch1);
endmodule
```

**Operation:**
1. Initially: select=0, latch0=1, latch1=0. clk_out = clk0.
2. Switch to select=1: select_sync0 goes low. On next clk0 falling edge, latch0 = 0. clk0 contribution ceases.
3. Now select_sync1 can assert. On next clk1 falling edge, latch1 = 1. clk1 contribution starts.
4. Both gates use falling-edge-latched enables, so the OR of two gated clocks is glitch-free.

**Key rule:** The OR of two non-overlapping gated clocks is glitch-free as long as each individual gated clock is glitch-free (uses ICG cells) and they never overlap (both latches are never 1 simultaneously).

---

### Q7. Describe asynchronous reset with synchronous de-assertion. Why is this the preferred reset strategy?

**Answer:**

**The problem with pure asynchronous reset:**
A global asynchronous reset (active-low RST_N tied directly to all flip-flop reset pins) has a de-assertion timing hazard: when RST_N goes high, different flip-flops see the rising edge at slightly different times (due to routing skew on the reset net). If some flip-flops exit reset while others have not yet started executing the same clock edge, the chip can enter an undefined state.

**The problem with pure synchronous reset:**
- Requires an active clock to exit reset. If the clock is not running (e.g., power-on reset before PLL locks), the chip cannot be reset.
- Requires the reset signal to meet setup time to every flip-flop. The reset is just another data input from the timing tool's perspective, requiring extensive routing effort.

**Asynchronous Assert, Synchronous De-Assert (AASD):**

This hybrid approach gets the benefits of both:
- **Assert** is asynchronous: the chip enters reset immediately on RST_N falling edge, regardless of clock state. This is critical for power-on and fault conditions.
- **De-assert** is synchronous: a 2FF synchronizer on the reset release path ensures all flip-flops exit reset on the same clock edge.

```verilog
module reset_sync (
    input  wire clk,
    input  wire rst_n_async,    // Asynchronous reset input (from POR, watchdog)
    output wire rst_n_sync      // Synchronous de-asserted reset for all flip-flops
);
    reg ff1, ff2;

    always @(posedge clk or negedge rst_n_async) begin
        if (!rst_n_async) begin
            ff1 <= 1'b0;   // Async assert: instantly drive 0
            ff2 <= 1'b0;
        end else begin
            ff1 <= 1'b1;   // On clock edge: propagate 1 (de-assert) through pipeline
            ff2 <= ff1;
        end
    end

    assign rst_n_sync = ff2;
endmodule
```

**Why preferred:**
1. Instantaneous reset entry (asynchronous assert) handles power-on and fault scenarios.
2. Synchronized reset exit eliminates reset skew, ensuring all logic starts from a known state simultaneously.
3. STA can analyze the de-assertion timing (ff1 to ff2 to driven flip-flops) as a normal synchronous path.

---

### Q8. What is reset domain crossing (RDC) and how is it handled?

**Answer:**

**Reset Domain Crossing (RDC)** occurs when a signal crosses between logic in different reset domains -- regions of the chip that are reset by different reset signals or at different times.

**Why it is problematic:**

If Domain A and Domain B share a datapath but have different resets:
- During Domain A's reset: Domain A flip-flops hold 0, but Domain B flip-flops may hold arbitrary state.
- On Domain A's reset release: Domain A starts sending data to Domain B. If Domain B logic is not synchronized to this release, it may sample garbage from the brief period when Domain A is still initializing.
- More critically: if Domain B's reset releases AFTER Domain A's reset, Domain B flip-flops that are receiving signals from Domain A will sample those signals during their own initialization, potentially entering an illegal state.

**RDC analysis:**

EDA tools (Cadence JasperGold, Synopsys VC Formal) perform formal RDC checking:
1. Identify all domains and their reset signals.
2. Flag any path from a flip-flop in domain A to a flip-flop in domain B that may be active before both resets have released.

**Mitigation techniques:**

1. **Staggered reset release:** Ensure Domain B resets release only AFTER Domain A has fully initialized. Use a counter or handshake to sequence reset releases.

2. **Isolation cells during reset:** When Domain A is in reset and Domain B is not, use isolation cells on the A-to-B interface to hold the interface at a known safe value (0 or 1) rather than whatever Domain A's partially-reset logic drives.

3. **Synchronizers on control signals:** Even with matched reset timing, any control signal (enable, valid) crossing the domain boundary must be synchronized.

4. **Global reset controller:** A dedicated reset controller FSM manages the reset sequence across all domains, ensuring a defined power-up and fault recovery sequence.

---

### Q9. What is an asynchronous FIFO? Describe its pointer management.

**Answer:**

An asynchronous FIFO allows data to be written at one clock rate (write clock domain) and read at a different clock rate (read clock domain). It is the primary mechanism for bulk data transfer across clock domain crossings.

**Structure:**
- Dual-port SRAM (or register array) for storage.
- Write pointer (wptr): maintained in write clock domain, increments on each write.
- Read pointer (rptr): maintained in read clock domain, increments on each read.
- Full flag: generated in write domain (rptr synchronized to write domain).
- Empty flag: generated in read domain (wptr synchronized to read domain).

**Pointer width:** For N-entry FIFO, use N+1 bit pointers (one extra bit for full/empty disambiguation). With N=8 (depth), pointers are 4 bits wide:

- **Empty:** wptr_sync == rptr (both pointers are equal: MSBs match, lower bits match)
- **Full:** wptr_sync[MSB] != rptr[MSB] AND wptr_sync[MSB-1:0] == rptr[MSB-1:0] (pointers are exactly N apart)

**Gray code synchronization:**

```verilog
// Write domain: binary write pointer -> Gray code -> synchronize to read domain
wire [ADDR_WIDTH:0] wptr_gray;
assign wptr_gray = wptr_bin ^ (wptr_bin >> 1);

// 2FF sync of wptr_gray into read domain
always @(posedge rclk or negedge rst_n) begin
    wptr_gray_sync1 <= wptr_gray;
    wptr_gray_sync2 <= wptr_gray_sync1;  // Use wptr_gray_sync2 in read domain
end

// Convert synchronized Gray pointer back to binary for comparison
// (binary read pointer compared with binary version of synchronized write pointer)
```

**Why Gray code?** The N+1 bit pointer increments by 1 each cycle. In binary, an increment from 0111 to 1000 changes all 4 bits simultaneously. If the 2FF synchronizer captures this mid-transition, it sees 0000, 1111, or any invalid intermediate value. Gray code ensures only 1 bit changes per increment, so the synchronizer either captures the old value or the new value -- never an illegal combination.

---

## Advanced

### Q10. Derive the MTBF (Mean Time Between Failures) formula for a 2FF synchronizer and explain what parameters a designer can control.

**Answer:**

**Metastability physics:**

When a flip-flop's setup or hold time is violated, its output voltage settles to an intermediate value (the metastable point, approximately VDD/2 for a CMOS inverter latch). The probability that the flip-flop remains metastable after time T decays exponentially:

```
P(still metastable after T) = exp(-T / tau)

tau = metastability time constant (process-dependent, ~10-50 ps for modern FinFET)
```

**Failure rate derivation:**

A failure occurs if FF1 goes metastable AND fails to resolve within the resolution time T_r available before FF2 samples FF1's output.

```
T_r = T_clk_dst - t_setup(FF2) - T_routing(FF1 Q to FF2 D)

Failure rate = f_src x f_dst x t_aperture x exp(-T_r / tau)

MTBF = 1 / Failure_rate = exp(T_r / tau) / (f_src x f_dst x t_aperture)
```

Where t_aperture is the window during which a setup or hold violation can occur (~50-100 ps, equal to setup + hold of FF1).

**Numerical example:**

```
f_src = f_dst = 1 GHz
T_clk = 1 ns
t_setup(FF2) = 0.05 ns
T_routing = 0.05 ns
T_r = 1 - 0.05 - 0.05 = 0.9 ns
tau = 20 ps = 0.02 ns
t_aperture = 100 ps = 0.1 ns

Failure rate = 10^9 x 10^9 x 10^-10 x exp(-0.9/0.02)
             = 10^8 x exp(-45)
             = 10^8 x 2.86 x 10^-20
             = 2.86 x 10^-12 failures/second

MTBF = 1 / (2.86 x 10^-12) ≈ 3.5 x 10^11 seconds ≈ 11,000 years
```

**Designer-controlled parameters:**

1. **T_r (maximize):** Use fast flip-flops. Place synchronizer flip-flops physically adjacent to minimize routing delay. STA must close timing on the FF1-to-FF2 path with margin.
2. **tau (minimize):** Use flip-flop cells characterized by the foundry for best metastability tau. Library teams characterize these per process corner.
3. **f_src and f_dst (minimize crossing events):** Reduce the rate of signal transitions crossing the domain (debounce, level detection rather than edge detection before the synchronizer).
4. **Add a third stage:** A 3FF synchronizer adds T_clk of additional resolution time. MTBF improves by exp(T_clk/tau) -- approximately 10^20 improvement at 1 GHz/20 ps tau. Use for safety-critical systems.

---

### Q11. How does Clock Tree Synthesis (CTS) work? What are useful skew and local skew?

**Answer:**

**CTS (Clock Tree Synthesis)** is an EDA flow step that automatically constructs the clock distribution network after placement. It takes the placed netlist and a set of timing constraints, then inserts clock buffers/inverters to distribute the clock with controlled skew and insertion delay.

**CTS algorithm (simplified):**

1. **Timing endpoint grouping:** Group all clock sinks (FF clock pins, ICG clock pins) by clock domain.
2. **Target skew definition:** The designer specifies the maximum allowable skew (e.g., 50 ps for a critical domain).
3. **H-tree or balanced tree construction:** The tool builds a hierarchically balanced buffer tree. The ideal is an H-tree (geometric symmetry guarantees equal wire length to all leaves), but real designs use non-uniform topologies to accommodate the actual FF placement.
4. **Buffer sizing:** Larger buffers drive more load but consume more power and area. The tool iteratively sizes buffers to achieve target transition times (slew).
5. **Skew optimization:** Iterative insertion delay matching. If a branch has too little delay, the tool adds buffers or lengthens wires. If too much, it removes buffers or uses faster cells.
6. **Hold time fixing:** After CTS, hold violations often appear because the skew budget changed. The tool inserts delay cells (buffer pairs) in data paths to fix hold violations.

**Useful skew:** Intentionally making the destination FF's clock arrive slightly later than the source FF's clock (positive skew). This effectively increases the setup time budget on that path -- the path borrows time from the clock period. Used judiciously on critical paths to ease timing closure.

**Local skew vs global skew:**
- **Local skew:** Clock difference between two flip-flops that have a direct timing path between them. This is what STA's setup/hold analysis uses.
- **Global skew:** Maximum clock difference across the entire design. Includes FF pairs with no direct paths -- largely irrelevant to timing but affects test (scan shift frequency).

---

### Q12. What CDC (Clock Domain Crossing) verification methods are available? How is formal CDC analysis different from simulation?

**Answer:**

**CDC violations are among the most common and most dangerous bugs in SoC designs.** They often pass simulation (rare race conditions that depend on exact timing) but fail in silicon.

**Simulation-based CDC verification:**

- Set up random timing offsets between clock domains.
- Run RTL simulation with tools that inject X-propagation (indeterminate) values at CDC points when setup/hold violations are detected.
- Limitation: simulation only exercises the paths that are activated by the testbench. Rare corners (e.g., domain boundary crossing during a specific bus transaction) may never be exercised.

**Formal CDC analysis (structural):**

Tools (Cadence Jasper CDC, Synopsys VC CDC, Mentor Questa CDC) analyze the netlist structurally:

1. **Clock domain identification:** The tool identifies all clock domains by tracing clocks from their sources (PLL outputs, input pads) through logic.
2. **CDC path identification:** Every flip-flop whose output feeds a flip-flop in a different clock domain is flagged as a CDC crossing.
3. **Synchronizer verification:** The tool checks that each CDC path passes through a recognized synchronizer (2FF, handshake, FIFO). Any path without a synchronizer is a CDC violation.
4. **Data stability checking:** For multi-bit crossings with gray-code or handshake, the tool verifies that all bits of the data bus are stable when the synchronizing control signal (valid, enable) is asserted.
5. **FIFO pointer checking:** Formal tools verify that FIFO read/write pointers are Gray-coded and that full/empty flags cannot indicate a false full or empty condition.

**Why formal is better than simulation for CDC:** Formal analysis is exhaustive -- it considers all possible input stimulus combinations, including extremely rare ones that simulation never exercises. A CDC bug that appears once every 10^8 cycles is undetectable in simulation but is found immediately by formal analysis.

**Design guidelines:**
- Define clock domains explicitly in constraints (create_clock, create_generated_clock in SDC).
- Use set_clock_groups to tell STA which clock groups have no timing relationship.
- Add synchronizer waivers with documentation so automated tools do not re-flag known-good synchronizers.
- Include CDC intent documentation in RTL comments (// CDC: 2FF sync on enable) to aid both human review and automated analysis.

---

## Summary: Clock Domain Crossing Techniques

| Scenario | Recommended Technique | Notes |
|---|---|---|
| Single-bit control signal | 2FF synchronizer | Standard approach |
| Multi-bit counter | Gray code + 2FF synchronizer per bit | Only for monotonic values |
| Multi-bit data, infrequent | Handshake (4-phase or 2-phase) | Higher latency, any data |
| Multi-bit data, streaming | Asynchronous FIFO | Most general; use Gray-coded pointers |
| Slow-changing register | Write-in-domain + read-strobe | With stable period guaranteed by protocol |
| Multi-bit, safety-critical | Formal verification + redundancy | Safety systems: triple synchronizers |

## Summary: Reset Design Best Practices

| Rule | Rationale |
|---|---|
| Always use async assert, sync de-assert | Handles no-clock reset; eliminates skew on release |
| Synchronize reset per clock domain | Each domain gets its own reset sync chain driven by its own clock |
| Define reset sequencing for power domains | Different power domains may power up/down in different orders |
| Add reset verification in simulation | Include reset assertion during active operation in testbench |
| Formal RDC checking | Simulation misses reset domain crossing races |
