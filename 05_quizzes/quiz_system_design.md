# Quiz: System Design

Assessment questions covering bus protocols, memory architectures, clock design, reset strategies, and power management.

**Instructions:** Select the single best answer for each question. Read all options before choosing. Detailed explanations follow each question to reinforce understanding of both correct and incorrect choices.

---

## Section 1 — Bus Protocols (AXI, APB, AHB)

---

### Question 1

**Which statement correctly describes the key architectural difference between AHB and AXI4 bus protocols?**

- A) AHB supports multiple outstanding transactions via transaction IDs; AXI4 is limited to one transaction at a time
- B) AXI4 has fully decoupled read and write channels allowing multiple outstanding transactions; AHB is a single shared bus supporting pipelined but in-order transactions
- C) AHB operates at higher clock frequencies than AXI4 because it has fewer signal channels
- D) AXI4 requires a centralised arbiter; AHB uses distributed arbitration at each slave

**Correct answer: B**

**Explanation:**

AHB is a shared bus with a single address/data channel. It supports pipelining (the address phase of the next transfer can overlap with the data phase of the current one) but all transactions must complete in order. Only one master can own the bus at a time, requiring centralised arbitration.

AXI4 uses five independent channels: write address (AW), write data (W), write response (B), read address (AR), and read data (R). These channels are fully decoupled — a master can issue multiple read or write transactions and receive responses out of order, identified by transaction IDs. This allows significant bus utilisation improvements in systems with variable-latency slaves such as DRAM.

- **A** reverses the protocols — AXI4 uses transaction IDs for out-of-order completion; AHB is the in-order protocol.
- **C** is wrong: operating frequency is determined by design and process technology, not protocol channel count. AXI4's increased signalling overhead can make it harder to meet timing in some implementations.
- **D** is wrong: AXI4 uses an interconnect (crossbar or network) that typically includes arbiter logic. AHB uses a centralised arbiter (HMASTER/HGRANT). Neither uses purely distributed arbitration.

---

### Question 2

**An APB (Advanced Peripheral Bus) write transfer to a peripheral requires a minimum of how many clock cycles?**

- A) 1
- B) 2
- C) 3
- D) 4

**Correct answer: B**

**Explanation:**

Every APB transfer consists of two mandatory phases:

1. **SETUP phase (1 cycle):** The master asserts PSEL, PADDR, PWRITE, PWDATA, and deasserts PENABLE.
2. **ACCESS phase (1 cycle):** PENABLE is asserted. The slave latches the data. PREADY indicates completion.

If PREADY is HIGH at the end of the ACCESS phase, the transfer completes in exactly 2 cycles. The slave can insert wait states by holding PREADY LOW, extending the ACCESS phase, but the minimum is 2 cycles.

- **A (1 cycle)** is insufficient — APB requires at least a SETUP and an ACCESS phase, which are two separate cycles by protocol definition.
- **C (3 cycles)** corresponds to one wait state being inserted (PREADY LOW for one extra ACCESS phase cycle).
- **D (4 cycles)** corresponds to two wait states.

The 2-cycle minimum makes APB well-suited for low-bandwidth peripherals where simplicity is valued over performance.

---

### Question 3

**In AXI4, what is the purpose of the AWID/WID/BID transaction ID fields?**

- A) To select which slave is the target of a write transaction
- B) To allow the interconnect to route write responses back to the correct master when multiple outstanding transactions are in flight
- C) To identify the clock domain of the initiating master
- D) To encode the burst type (INCR, WRAP, FIXED) for the transaction

**Correct answer: B**

**Explanation:**

AXI4 allows multiple outstanding transactions (the write address channel and write data channel can operate independently). Transaction IDs (AWID for write address, BID on write response) allow the interconnect and master to match each write response (channel B) to the specific transaction that generated it. Without IDs, out-of-order or interleaved responses could not be attributed to the correct request.

In multi-master systems, the interconnect may augment the ID with master-identification bits so that responses are routed back to the correct master.

- **A** is wrong: slave selection is performed by address decoding in the interconnect, not by ID fields.
- **C** is wrong: AXI4 does not encode clock domain information in transaction IDs. Clock domain crossing is handled by CDC logic in the interconnect.
- **D** is wrong: burst type is encoded in the AWBURST field (INCR=01, WRAP=10, FIXED=00), not the ID field.

---

### Question 4

**Which AXI4 signal combination initiates a read address transaction, and what indicates the slave has accepted it?**

- A) ARVALID HIGH from master; ARREADY HIGH from slave — handshake completes on the cycle both are HIGH
- B) ARVALID HIGH from master; RVALID HIGH from slave — the slave responds with data immediately
- C) AWVALID HIGH from master; AWREADY HIGH from slave — write address is used for reads too
- D) RREADY HIGH from master; RVALID HIGH from slave — this handshake initiates the transaction

**Correct answer: A**

**Explanation:**

AXI4 uses a VALID/READY handshake on every channel. The initiating side asserts VALID to indicate it has presented valid information; the accepting side asserts READY when it can accept. A transfer occurs on the clock edge when both VALID and READY are HIGH simultaneously.

For a read address transaction: the master asserts ARVALID (read address valid) and the slave asserts ARREADY (read address ready). The address is transferred on the cycle both are HIGH.

- **B** is wrong: RVALID/RDATA are on the read data channel (R channel) — the slave uses these to return data after the address is accepted. RVALID being HIGH does not initiate the address phase.
- **C** is wrong: AWVALID/AWREADY are the write address channel signals — completely separate from read operations.
- **D** is wrong: RREADY/RVALID handshake completes a data transfer on the read data channel, not initiates the address phase.

---

### Question 5

**A DMA controller needs to transfer a block of data from a peripheral to memory with minimal CPU involvement. Which sequence correctly describes the DMA transfer flow?**

- A) CPU → peripheral → DMA → memory
- B) CPU programs the DMA, then DMA requests bus mastership, transfers data directly from peripheral to memory, and asserts an interrupt on completion
- C) DMA interrupts the CPU for each word, the CPU reads from the peripheral and writes to memory, DMA tracks progress
- D) DMA can only perform memory-to-memory transfers; peripheral access always requires CPU involvement

**Correct answer: B**

**Explanation:**

The DMA controller's purpose is to offload data movement from the CPU. The standard flow:

1. CPU configures the DMA with source address, destination address, transfer size, and burst configuration.
2. CPU enables the DMA transfer.
3. DMA requests bus mastership from the arbiter.
4. DMA autonomously transfers data (burst reads from peripheral, burst writes to memory) without per-word CPU involvement.
5. On completion (or error), DMA asserts an interrupt line to the CPU.
6. CPU services the interrupt and processes the transferred data.

- **A** is wrong: the CPU does not sit in the data transfer path after programming the DMA. That would defeat the purpose of DMA.
- **C** describes programmed I/O (PIO) mode, where the CPU handles each word — this is the mode DMA replaces, not how DMA works.
- **D** is wrong: DMA controllers are specifically designed for peripheral-to-memory and memory-to-peripheral transfers, not only memory-to-memory. The ability to handle peripheral FIFOs (using DREQ/DACK handshake signals) is a core DMA feature.

---

## Section 2 — Memory Architectures

---

### Question 6

**A direct-mapped cache with 4 KB capacity, 32-byte cache lines, and 32-bit physical addresses — how many index bits and offset bits are required?**

- A) 5 offset bits, 7 index bits
- B) 5 offset bits, 128 index bits
- C) 7 offset bits, 7 index bits
- D) 6 offset bits, 6 index bits

**Correct answer: A**

**Explanation:**

Step-by-step address field derivation:

1. **Offset bits:** log2(cache line size) = log2(32) = **5 bits** (to address one byte within a 32-byte line)
2. **Number of cache sets (direct-mapped = 1 way):** 4 KB / 32 bytes = 128 sets
3. **Index bits:** log2(128) = **7 bits** (to select one of 128 cache lines)
4. **Tag bits:** 32 − 5 − 7 = 20 bits

Address breakdown: [Tag: 20 bits | Index: 7 bits | Offset: 5 bits]

- **B** is wrong: 128 is the number of cache sets, not the number of index bits. This is a common dimensional confusion.
- **C** is wrong: 7 offset bits would imply 128-byte cache lines (2^7 = 128), which contradicts the 32-byte line size.
- **D** is wrong: 6 offset bits would imply 64-byte cache lines, and 6 index bits would imply only 64 sets — inconsistent with 4 KB capacity using 64-byte lines (64 × 64 = 4 KB — actually this could work for a different configuration, but does not match the given 32-byte line size).

---

### Question 7

**What is the key advantage of a 4-way set-associative cache over a direct-mapped cache of the same total size?**

- A) Lower hit latency because fewer tag comparisons are needed
- B) Reduced conflict misses, because up to 4 cache lines from different addresses that map to the same set can coexist simultaneously
- C) Larger cache capacity due to reduced overhead of way selection logic
- D) Simpler replacement policy since there is only one line per set

**Correct answer: B**

**Explanation:**

In a direct-mapped cache, each address maps to exactly one cache line. If the program accesses two addresses that map to the same line (a conflict), each access evicts the other — thrashing. A 4-way set-associative cache holds 4 lines per set, so 4 conflicting addresses can all reside in the same set simultaneously. This dramatically reduces conflict misses without changing the total capacity.

The miss classification framework (3Cs: Compulsory, Capacity, Conflict) identifies conflict misses as the target of associativity increases.

- **A** is wrong: 4-way set associativity requires four parallel tag comparisons (one per way), adding latency compared to the single comparison in a direct-mapped cache. Higher associativity generally increases hit latency.
- **C** is wrong: total cache capacity is fixed. Associativity redistributes the same capacity differently among sets — it does not increase total capacity.
- **D** is wrong: a direct-mapped cache (1 way) has exactly one line per set and no replacement decision to make. Higher associativity requires more complex replacement policies (LRU, pseudo-LRU, random) precisely because multiple lines must be managed per set.

---

### Question 8

**SRAM and DRAM differ in their storage mechanism. Which statement correctly captures the essential difference?**

- A) SRAM uses capacitors that must be periodically refreshed; DRAM uses cross-coupled inverters
- B) SRAM uses cross-coupled inverters (bistable cell, 6 transistors typically); DRAM uses a single capacitor and access transistor (1T1C cell) that requires periodic refresh
- C) DRAM is faster than SRAM in all access scenarios
- D) SRAM can store multiple bits per cell; DRAM stores only one bit per cell

**Correct answer: B**

**Explanation:**

- **SRAM (Static RAM):** The bit cell is a cross-coupled inverter pair (flip-flop structure) that maintains state as long as power is applied. No refresh required. Typical cell: 6 transistors (6T). Fast access, low latency, but large area per bit and high standby power.
- **DRAM (Dynamic RAM):** The bit cell is a capacitor and single access transistor (1T1C). The capacitor leaks charge over time (typically 10–100 ms), requiring periodic refresh to prevent data loss. Very small area per bit (high density), but slower access and refresh cycles consume bandwidth.

- **A** reverses the descriptions of SRAM and DRAM.
- **C** is wrong: SRAM is faster than DRAM for random access. DRAM achieves high bandwidth through burst mode but has higher latency (CAS latency, RAS latency).
- **D** is wrong: both standard SRAM and DRAM store one bit per cell. Multi-level cell (MLC) technology stores multiple bits per NAND Flash cell, but this is not standard SRAM or DRAM.

---

## Section 3 — Clock Domain Crossing

---

### Question 9

**What is the minimum recommended synchroniser circuit for passing a single-bit control signal from a slow clock domain to a fast clock domain?**

- A) A single D flip-flop clocked by the destination domain clock
- B) Two D flip-flops in series, both clocked by the destination domain clock, with the output taken from the second flip-flop
- C) A FIFO with a full/empty flags using Gray-code pointers
- D) A handshake protocol with a request/acknowledge pair crossing both clock domains

**Correct answer: B**

**Explanation:**

A two-flip-flop synchroniser is the industry-standard minimum for single-bit CDC. The first flip-flop captures the asynchronous input and may go metastable. The second flip-flop allows the metastable output of the first to resolve before it is used. The probability of the second flip-flop still seeing a metastable input is exponentially lower (governed by the MTBF equation: `MTBF = exp(t_resolve / τ) / (f_dest × f_src × Δt)`).

Using only one flip-flop (option A) does not give the metastable state sufficient time to resolve before the signal is used downstream. The downstream logic could then sample a metastable voltage level and itself enter metastability — cascading failures.

- **A** is insufficient: one flip-flop may sample a metastable state and propagate it directly to combinational logic.
- **C** (FIFO with Gray pointers) is the correct approach for multi-bit data crossing, where the pointer (an address) must cross clock domains reliably. It is over-engineered for a single-bit signal.
- **D** (handshake) is correct for wide data words where the sender must hold data stable until acknowledged. It is valid for single bits but adds latency and complexity beyond what is needed when the signal simply needs reliable sampling.

---

### Question 10

**Why is passing a multi-bit binary counter value directly through a two-flip-flop synchroniser dangerous?**

- A) Binary counters change too slowly for the fast clock domain to detect transitions
- B) Multiple bits may transition simultaneously during a count increment; the synchroniser can sample some bits in the old state and others in the new state, producing an invalid intermediate value
- C) The synchroniser adds too much latency, making the counter value arrive too late
- D) Two-flip-flop synchronisers only work for clock signals, not data signals

**Correct answer: B**

**Explanation:**

A two-flip-flop synchroniser is designed for single-bit signals. When applied to a multi-bit bus, each bit is independently synchronised — but the bits of a binary counter can change together (e.g., 0111 → 1000 flips all four bits). If the synchroniser samples this transition, it may latch some bits in the pre-transition state and others in the post-transition state, yielding a garbage value such as 1111 or 0001.

The solution is Gray code encoding: adjacent Gray code values differ in exactly one bit, so even a mis-timed sample yields either the old or new (both valid) value, never an invalid intermediate.

- **A** is wrong: the speed of the counter is irrelevant — the problem is simultaneous multi-bit transitions, which occur even in slow counters.
- **C** is wrong: synchroniser latency is a known, bounded cost (2 destination clock cycles). It does not cause data corruption — incorrect simultaneous sampling does.
- **D** is wrong: two-flip-flop synchronisers are designed for data signals crossing clock domains. They are fundamentally data-path elements.

---

### Question 11

**An interrupt controller receives interrupt requests from multiple peripheral sources. Which priority resolution scheme services the highest-priority pending interrupt first?**

- A) Round-robin: rotate the highest-priority assignment each time an interrupt is serviced
- B) Fixed priority: assign a permanent priority level to each interrupt source; always service the highest-priority asserted source first
- C) FIFO: service interrupts strictly in the order they arrive, regardless of source
- D) Random: select a pending interrupt at random to prevent starvation

**Correct answer: B**

**Explanation:**

Fixed priority (also called static priority) assigns a permanent hierarchy. When multiple interrupts are pending, the controller always selects the highest-priority source. This guarantees critical sources (e.g., a real-time safety signal) are never delayed by lower-priority activity.

The trade-off: low-priority interrupts may experience starvation if high-priority sources are continuously active. In practice, interrupt controllers combine fixed priority with masking and nesting to manage this.

- **A** (round-robin) is a fairness scheme — it prevents starvation by rotating priority but sacrifices guaranteed response time for critical sources.
- **C** (FIFO) ignores urgency entirely — a critical interrupt arriving one cycle late behind a low-priority interrupt would be delayed. Not suitable for real-time systems.
- **D** (random) provides no priority guarantee and may delay critical interrupts indefinitely — never used in practice.

---

### Question 12

**What is the purpose of the PREADY signal in the APB protocol?**

- A) To indicate that the master has valid data on PWDATA
- B) To allow the slave to insert wait states, extending the ACCESS phase until it is ready to complete the transfer
- C) To signal a burst transfer request from the master
- D) To reset the bus when asserted LOW

**Correct answer: B**

**Explanation:**

PREADY is driven by the slave (APB target). During the ACCESS phase (when PENABLE is HIGH), the slave monitors its internal state. If the slave needs additional cycles (e.g., to complete a slow register access or internal state machine transition), it holds PREADY LOW. The master and interconnect hold PENABLE HIGH and wait. When the slave is ready, it asserts PREADY HIGH, signalling that the transfer can complete at this clock edge.

Without PREADY, APB would be a fixed 2-cycle protocol unable to accommodate slaves with variable-latency responses.

- **A** is wrong: PWDATA is driven by the master (initiator), not the slave. PREADY is a slave-side signal.
- **C** is wrong: APB does not support burst transfers. It is a simple, non-pipelined, single-transfer protocol. Burst capability is an AHB and AXI4 feature.
- **D** is wrong: reset in APB is handled by the dedicated PRESETn signal (active-low), not by PREADY.

---

## Section 4 — Clock Gating and Power Management

---

### Question 13

**What is the difference between coarse-grained and fine-grained clock gating?**

- A) Coarse-grained gating switches the clock off for entire functional blocks; fine-grained gating enables clock control at the individual register level
- B) Coarse-grained gating uses software control; fine-grained gating uses hardware control
- C) Fine-grained gating consumes more power than coarse-grained gating because it requires more gating cells
- D) Coarse-grained gating is only applicable to FPGA designs; fine-grained gating is for ASIC designs

**Correct answer: A**

**Explanation:**

- **Coarse-grained clock gating:** Disables the clock for an entire functional block (e.g., a GPU shader core, a USB interface) when the block is idle. One gating cell per block — high power saving when a large portion of the chip is inactive. Less granular: the entire block must be idle to gate.
- **Fine-grained clock gating:** Controls the clock at individual register or small register group level. Implemented automatically by synthesis tools using integrated clock gating (ICG) cells. Each register or small cluster has its own gate — maximum power reduction opportunity, but more area for the gating cells.

In practice, both levels are used together: coarse gating shuts down idle IP blocks, fine gating reduces switching within active blocks.

- **B** is wrong: both can use hardware control. Power management units (PMUs) provide software-controlled coarse gating via memory-mapped registers; fine gating is hardware-automatic based on data enable signals.
- **C** is wrong: fine-grained gating adds more gating cells, which has a small area overhead, but the power savings from not switching registers that do not change far outweigh this cost — fine-grained gating typically saves more dynamic power.
- **D** is wrong: both techniques apply to FPGA and ASIC designs. On FPGAs, clock enable (CE) pins on flip-flops implement fine-grained gating without actual clock gating; on ASICs, ICG cells are used.

---

### Question 14

**A clock gating cell in an ASIC design uses which standard logic structure to prevent glitches on the gated clock output?**

- A) A D flip-flop with the enable signal on its data input, registered to align enable transitions with clock edges
- B) A simple AND gate: gated_clk = clk AND enable
- C) An OR gate: gated_clk = clk OR enable
- D) A mux selecting between the free-running clock and ground

**Correct answer: A**

**Explanation:**

A naive AND gate (option B) would gate the clock correctly in function but create glitches whenever the enable signal changes while the clock is HIGH. The glitch propagates as a spurious clock edge to all downstream registers.

The integrated clock gating (ICG) cell solves this by latching the enable signal on the falling edge (or rising edge, depending on convention) of the clock. This ensures the enable transition is captured at a safe point (when the clock is LOW, so no active edge is present), and the gated output only changes while the clock is LOW. The structure:

```
         ___
CLK ----| D |--- Q ----.
         | |           |
EN  ----|>|        AND gate --> gated_CLK
        CLK_inv        |
                  CLK--'
```

The latch (transparent on CLK=0) captures EN when CLK is LOW. On the next rising edge, EN is stable.

- **B** (bare AND gate) causes glitches when EN changes while CLK is HIGH.
- **C** (OR gate) would prevent the clock from going LOW when EN=1 — permanently holding gated_CLK HIGH, which is not clock gating but clock corruption.
- **D** (MUX) would switch the clock abruptly mid-cycle when enable changes, generating a partial-period glitch.

---

### Question 15

**Dynamic voltage and frequency scaling (DVFS) reduces power consumption. Which relationship between power, voltage, and frequency is the basis for DVFS?**

- A) Dynamic power is proportional to V × f (linear in both)
- B) Dynamic power is proportional to C × V^2 × f (quadratic in voltage, linear in frequency)
- C) Dynamic power is proportional to V^3 × f^2 (cubic in voltage)
- D) Dynamic power is proportional to V / f (inversely proportional to frequency)

**Correct answer: B**

**Explanation:**

The dynamic power dissipation formula for CMOS logic is:

```
P_dynamic = alpha × C_L × V_DD^2 × f
```

Where alpha is the switching activity factor (fraction of transitions per cycle), C_L is the load capacitance, V_DD is supply voltage, and f is clock frequency.

The quadratic dependence on V_DD is what makes voltage reduction so powerful: halving the voltage reduces dynamic power by 4×. Combined with frequency scaling (which is often constrained by the voltage — lower V_DD requires lower f to maintain timing margin), DVFS can dramatically reduce power during low-workload periods.

- **A** is wrong: power is quadratic in voltage, not linear. This is one of the most important relationships in digital design.
- **C** is wrong: the cubic dependence would imply an even larger voltage sensitivity, which does not match the physical charging model of a CMOS gate.
- **D** is wrong: higher frequency increases power; frequency and power have a direct, not inverse, relationship.

---

## Section 5 — Clock and Reset Design

---

### Question 16

**A synchronous reset release (deassertion) strategy is used instead of asynchronous release. What problem does this solve?**

- A) It prevents the reset from being asserted inadvertently during normal operation
- B) It prevents metastability that can occur when the reset signal is released asynchronously near a clock edge, which could cause different flip-flops to exit reset on different clock cycles
- C) It reduces the routing delay of the reset signal across the chip
- D) It eliminates the need for power-on reset circuitry

**Correct answer: B**

**Explanation:**

Asserting an asynchronous reset is generally safe — the flip-flop immediately enters a known state regardless of clock phase. The dangerous moment is deassertion: if the reset signal goes HIGH asynchronously near a clock edge, some flip-flops may see it as deasserted during the current clock cycle while others see it as still asserted, causing them to exit reset on different cycles. This produces inconsistent initial state across the design.

Synchronous release circuits (reset synchronisers) pass the reset deassertion through a chain of flip-flops in the destination clock domain. This ensures the deassertion is aligned to a specific clock edge and all flip-flops in the domain see the deasserted reset simultaneously (within one clock cycle of each other, after account for skew).

- **A** is wrong: accidental assertion during operation is prevented by proper filtering (debouncing, glitch filters), not by synchronous deassertion.
- **C** is wrong: reset routing delay is a physical design concern addressed by buffering and the clock distribution network — not by the synchronous vs asynchronous reset strategy.
- **D** is wrong: power-on reset (POR) circuits detect the initial power-up condition. Synchronous release does not eliminate the need for POR; it is used downstream of POR to safely distribute the reset across clock domains.

---

### Question 17

**A design has two asynchronous clock domains, Domain A (100 MHz) and Domain B (150 MHz). A multi-cycle path exists where data is written in Domain A and read in Domain B. Which approach correctly handles this crossing?**

- A) Constrain the multi-cycle path to 2 cycles using a multicycle_path constraint in the synthesis tool
- B) Use a dual-clock FIFO (asynchronous FIFO) with Gray-code pointers to transfer data between the domains
- C) Use a single two-flip-flop synchroniser on each data bit
- D) Run both domains from a common PLL to make them synchronous

**Correct answer: B**

**Explanation:**

Domain A and Domain B are asynchronous (not derived from the same clock source, no fixed phase relationship). Multi-cycle path constraints (option A) are a static timing analysis tool for paths within a single clock domain or between synchronous domains with known frequency relationships — they do not address the fundamental metastability risk of asynchronous crossings.

A dual-clock (asynchronous) FIFO is the correct mechanism for multi-bit data transfer across asynchronous clock domains:
- Data is written using the source clock; data is read using the destination clock.
- FIFO full/empty flags use Gray-code pointers that can be safely passed through two-flip-flop synchronisers.
- The FIFO absorbs the rate difference between domains through its depth.

- **A** is wrong: multicycle_path constraints tell the timing tool to expect N cycles for a path, but they do not add any CDC protection. Using this for an asynchronous boundary would suppress false violations while leaving real metastability risk.
- **C** is wrong: two-flip-flop synchronisers work for single-bit control signals. For wide data words, each bit would be independently synchronised, allowing different bits to settle on different clock cycles — producing invalid data.
- **D** may be a system-level option but is not always possible (external clocks, separate PLLs with different reference frequencies) and changes the fundamental system architecture.

---

### Question 18

**Which clock distribution topology minimises clock skew across a large chip?**

- A) A single long wire running from the PLL output to all flip-flops sequentially
- B) An H-tree (balanced binary tree) where all branches have equal length and capacitance to equalise arrival time at all leaves
- C) A mesh network where every clock sink connects to a shared grid of wires
- D) A star topology where every flip-flop connects directly to the PLL output

**Correct answer: B**

**Explanation:**

An H-tree is a fractal binary tree where each branch is geometrically identical. By construction, every path from the root to a leaf node has the same total wire length and resistance-capacitance product — so the clock signal arrives at all leaf nodes at the same time, minimising skew.

In practice, process variation causes slight delay differences, so H-trees are implemented with careful matching and often include delay-locked loops (DLLs) at key points for fine skew adjustment.

- **A** (long single wire) produces maximum skew: flip-flops near the PLL receive the clock much earlier than those at the far end.
- **C** (mesh) provides good skew performance because the distributed resistance of the grid self-equalises delays, but it consumes significant routing resources and power.
- **D** (true star) would require one wire per flip-flop from the PLL — physically impossible for a chip with millions of flip-flops and would create a massively unequal fan-out.

---

## Section 6 — Interrupt Controllers and System Integration

---

### Question 19

**In a nested interrupt scheme, what determines whether a second interrupt can preempt the current interrupt service routine (ISR)?**

- A) Whether the second interrupt arrives before the first ISR completes
- B) Whether the second interrupt has a higher priority level than the currently executing ISR, and whether the processor has enabled interrupt preemption
- C) Whether the second interrupt is from an internal peripheral rather than an external source
- D) Whether the first ISR has executed a specific instruction to signal completion

**Correct answer: B**

**Explanation:**

Nested interrupts require two conditions to be satisfied simultaneously:

1. **Priority comparison:** The incoming interrupt must have a strictly higher priority than the currently active interrupt. Interrupt controllers (such as ARM's NVIC in Cortex-M processors) maintain a priority threshold; only interrupts above this threshold can preempt.
2. **Preemption enabled:** The processor must have interrupt preemption enabled (in some architectures, the ISR entry disables preemption and the ISR must explicitly re-enable it).

When both conditions hold, the processor saves the current ISR context, begins the higher-priority ISR, and resumes the lower-priority ISR on return.

- **A** is wrong: timing of arrival alone does not determine preemption. A lower-priority interrupt arriving first cannot preempt a higher-priority active ISR, even if it arrives while the ISR is executing.
- **C** is wrong: the source (internal vs external) does not inherently determine priority or preemption capability — that is a firmware configuration choice.
- **D** is wrong: ISR completion is signalled by returning from the ISR (via the interrupt return instruction), not by a specific instruction mid-ISR. Partial completion signalling is not part of standard interrupt nesting mechanisms.

---

### Question 20

**What is the primary purpose of a memory-mapped I/O (MMIO) scheme versus port-mapped I/O (PMIO) in system architecture?**

- A) MMIO is faster than PMIO because it uses dedicated hardware accelerators
- B) MMIO uses the same address space and load/store instructions as memory, simplifying software; PMIO uses separate I/O address space and dedicated IN/OUT instructions
- C) MMIO requires a separate bus; PMIO shares the memory bus
- D) PMIO supports burst transfers; MMIO only allows single-beat accesses

**Correct answer: B**

**Explanation:**

- **Memory-mapped I/O (MMIO):** Peripheral registers are mapped into the processor's regular memory address space. Software accesses them using standard load/store instructions (LDR/STR on ARM, MOV on x86). No special instructions or privilege levels are required for the access mechanism itself. The CPU and memory controller cannot distinguish a peripheral access from a memory access — the bus interconnect and address decoding determine the destination.

- **Port-mapped I/O (PMIO):** Peripheral registers occupy a separate I/O address space (e.g., x86 has a 64 KB I/O port address space distinct from the 4 GB or larger memory address space). Special instructions (IN/OUT on x86) are required, and these are typically privileged — operating systems can prevent user-mode code from directly accessing hardware.

Modern RISC architectures (ARM, RISC-V, MIPS) use only MMIO; x86 supports both for historical reasons.

- **A** is wrong: MMIO does not inherently use hardware accelerators. Performance differences relate to cache policy, outstanding transactions, and bus protocol — not the MMIO vs PMIO distinction.
- **C** is wrong: both MMIO and PMIO typically share the same physical bus. PMIO uses a separate logical address space, not a separate bus.
- **D** is wrong: burst support depends on the bus protocol (AXI, AHB) and peripheral implementation, not on whether the I/O scheme is memory-mapped or port-mapped.

---

*End of Quiz: System Design*

**Score interpretation:**

| Score | Readiness level |
|-------|----------------|
| 18–20 | Strong system-level design understanding — ready for SoC architecture and protocol deep-dives |
| 14–17 | Good foundation — review CDC techniques, cache sizing calculations, and DVFS fundamentals |
| 10–13 | Revisit AMBA protocol details, cache addressing, and clock/reset design methodology |
| Below 10 | Work through the topic files in `03_system_design/` before retaking this quiz |
