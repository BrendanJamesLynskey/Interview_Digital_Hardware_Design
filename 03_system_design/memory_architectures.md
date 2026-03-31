# Memory Architectures

## Overview

Memory architecture is one of the most heavily tested areas in digital hardware design interviews. Every performance bottleneck in a processor eventually traces back to the memory subsystem. This file covers the full stack from SRAM/DRAM fundamentals through cache hierarchies, coherence protocols, virtual memory, and DDR interface basics.

---

## Fundamentals

### Q1. What are the fundamental differences between SRAM and DRAM? When would you choose each?

**Answer:**

| Property | SRAM | DRAM |
|---|---|---|
| Storage element | 6-transistor cross-coupled inverter latch | 1 transistor + 1 capacitor (1T1C) |
| Refresh required | No | Yes (capacitor leaks -- typically every 64 ms) |
| Access time | 0.5-5 ns | 10-100 ns (including row activation) |
| Density | Low (6T per bit) | High (1T1C per bit) |
| Area per bit | Large | Small |
| Power | Active-only (no quiescent refresh current) | Continuous refresh power overhead |
| Typical use | L1/L2/L3 caches, register files, small on-chip buffers | Main memory (DIMMs), large off-chip storage |

**Why SRAM for caches:** Cache access is on the critical processor timing path. SRAM's sub-nanosecond access time and no-refresh requirement make it ideal. The large area per bit is acceptable because caches are relatively small (kilobytes to megabytes).

**Why DRAM for main memory:** Main memory must be gigabytes in capacity. DRAM's 1T1C structure gives ~40x higher density than SRAM at roughly 1/10 the cost per bit, making it the only feasible technology for large main memory.

**Common mistake:** Saying SRAM is "always faster." DRAM latency is dominated by row activation (tRCD) and CAS latency (CL), not the bit cell itself. With open-page mode and row buffer hits, DRAM can stream data at high bandwidth even though first-access latency remains high.

---

### Q2. Explain direct-mapped, set-associative, and fully-associative cache organizations. What are the trade-offs?

**Answer:**

A cache organizes its entries by index, tag, and offset. Given a physical address:

```
Physical Address: [  TAG  |  INDEX  |  OFFSET  ]
                   upper    middle    lower bits
```

**Direct-mapped (1-way associative):**
- Each memory address maps to exactly one cache line (determined by the INDEX bits).
- Tag check: single comparator, single SRAM read.
- Conflict misses: two addresses with the same INDEX bits evict each other even if the cache is not full.
- Used in: L1 data caches where access latency (1 comparator) matters most.

**N-way set-associative:**
- The cache is divided into sets. Each set holds N lines (N ways).
- An address maps to one set (by INDEX). Within that set, the line can occupy any of the N ways.
- Tag check: N parallel comparators.
- Conflict miss rate decreases with higher N. 2-way associativity eliminates most conflict misses; 8-way is near-optimal for most workloads.
- Used in: L1 (4-8 way), L2 (8-16 way), L3 (16-way or more).

**Fully-associative:**
- Any cache line can be placed anywhere in the cache. No INDEX field -- the entire address (minus offset) is the tag.
- Conflict misses eliminated entirely.
- Tag check: all N entries must be compared simultaneously (content-addressable memory, CAM).
- Cost: N comparators (one per entry), CAM is expensive in area and power.
- Used in: TLBs (typically 64-1024 entries), victim caches, small highly-critical structures.

**Trade-off summary:**

| Metric | Direct-Mapped | N-way Set-Assoc | Fully-Associative |
|---|---|---|---|
| Miss rate | Highest | Medium | Lowest |
| Access time | Fastest (1 comparator) | Medium (N comparators) | Slowest (N CAM comparators) |
| Area | Smallest | Medium | Largest |
| Replacement policy | Fixed (no choice) | LRU/LFU/PLRU/Random | LRU/LFU |

---

### Q3. What is the cache line fill process? Describe a cache miss in a 4-way set-associative write-back cache.

**Answer:**

**Cache line parameters (example):**
- Cache size: 32 KB, 4-way set-associative, 64-byte lines
- Sets = 32 KB / (4 ways x 64 bytes) = 128 sets
- Address bits: 6 offset (log2(64)), 7 index (log2(128)), rest = tag

**Miss sequence:**

1. CPU requests address A. The cache computes index, reads the four tags and valid bits for the set.
2. None of the four tags match (cache miss). The miss is signaled to the memory controller.
3. **Victim selection:** The replacement policy (e.g., LRU) identifies which of the four ways to evict.
4. **Write-back of dirty victim:** If the selected way has its dirty bit set, the cache must write that line back to main memory before it can load new data. This is a "dirty eviction" and adds latency (a write to memory occurs before the read).
5. **Line fill:** The memory controller fetches a full 64-byte cache line from DRAM. In AXI terms, this is a WRAP burst (critical word first is fetched first to unblock the CPU, then the rest of the line).
6. The new line is installed in the selected way with the valid bit set, dirty bit cleared, and tag updated.
7. The requested data byte/word is forwarded from the fill buffer to the CPU (critical word first optimization avoids waiting for the entire line to arrive).

**Dirty eviction bandwidth impact:** If the eviction rate is high and most evicted lines are dirty, write-back generates significant memory traffic. This is called "write pressure." Write-through caches avoid this but require a write on every store hit.

---

### Q4. Explain write-back vs write-through vs write-allocate cache policies.

**Answer:**

**Write policies (what happens on a cache hit during a store):**

**Write-through:**
- On a store hit: write to both the cache line and main memory simultaneously.
- Advantage: main memory is always consistent with the cache. No dirty bits needed.
- Disadvantage: every store generates a write to slow main memory, negating much of the cache's benefit.
- Mitigation: a write buffer (FIFO queue) between the cache and memory absorbs write bursts.
- Use case: L1 caches in some embedded processors, caches without coherence requirements.

**Write-back:**
- On a store hit: write only to the cache line, mark it dirty.
- Write to main memory deferred until the line is evicted.
- Advantage: multiple writes to the same cache line only generate one memory write.
- Disadvantage: main memory may be stale. Requires dirty bits. Coherence is more complex.
- Use case: L1/L2/L3 in virtually all modern out-of-order processors.

**Allocation policies (what happens on a store miss):**

**Write-allocate (fetch-on-write):**
- On a store miss: allocate a cache line (fetch from memory if write-back) then perform the write.
- Used with write-back because it amortizes future reads to the same line.

**No-write-allocate (write-around):**
- On a store miss: write directly to memory, do not bring the line into cache.
- Used with write-through. Avoids polluting the cache with data that is written once and never read.

**Standard combinations:**
- Write-back + Write-allocate: modern L1/L2/L3 caches.
- Write-through + No-write-allocate: simple peripheral caches.

---

### Q5. What is the MESI cache coherence protocol? Walk through a state transition example.

**Answer:**

MESI is a four-state protocol used in multi-core SoCs to ensure all cores see a consistent view of shared memory. Each cache line in each core's private cache is in one of four states:

| State | Meaning |
|---|---|
| Modified (M) | This cache has the only valid copy; it is dirty (differs from memory) |
| Exclusive (E) | This cache has the only valid copy; it is clean (matches memory) |
| Shared (S) | Multiple caches may have valid copies; all are clean |
| Invalid (I) | This line is not present or is invalid in this cache |

**State transition example: Core 0 writes to address X**

Initial state: Core 0 has X in state S (shared with Core 1).

1. Core 0 issues a write to X.
2. Core 0's cache cannot modify a Shared line without first gaining exclusive ownership.
3. Core 0's cache sends an **Invalidate** message on the coherence bus/interconnect.
4. Core 1's cache receives the Invalidate, transitions its copy of X from S to I.
5. Core 1 acknowledges the invalidation.
6. Core 0's cache transitions X from S to M (Modified), writes the new value.

**State: Core 1 later reads X (which is M in Core 0):**

1. Core 1 cache miss on X (state I).
2. Core 1 sends a **Read** request on the coherence interconnect.
3. Core 0's cache detects that it owns X in state M. It must supply the data (cache-to-cache transfer) and write back to memory, or supply directly.
4. Core 0's copy transitions to S. Core 1's copy enters S.
5. Core 1 receives the data.

**MOESI extension:** MOESI adds an Owned (O) state. A line in Owned state is shared but dirty. The owning cache supplies data directly to other cores on a read hit, without writing back to memory first. This reduces memory traffic at the cost of more complex state machine logic.

---

## Intermediate

### Q6. What is a TLB? How does a TLB miss get handled?

**Answer:**

A **Translation Lookaside Buffer (TLB)** is a small, fully-associative cache that stores recent virtual-to-physical address translations. Every memory access involves an address translation (virtual address to physical address) and without the TLB, the CPU would need to walk the page table (4 or 5 levels of DRAM accesses) for every single memory access -- a catastrophic performance penalty.

**TLB operation:**

1. CPU generates a virtual address (VA).
2. The TLB is checked using the virtual page number (VPN) as a lookup key.
3. **TLB Hit:** The physical page number (PPN) is returned, combined with the page offset to form the physical address (PA). The cache can now be accessed. This takes typically 1-2 cycles.
4. **TLB Miss:** The hardware page table walker (PTW) traverses the page table structure in memory (up to 5 memory accesses for a 5-level page table) to find the translation. The translation is loaded into the TLB and the access retried.

**TLB reach:** TLB reach = number_of_entries x page_size. A 64-entry TLB with 4 KB pages covers only 256 KB of virtual address space. This is why huge pages (2 MB, 1 GB) are critical for workloads with large footprints -- a single TLB entry covers 2 MB instead of 4 KB.

**TLB flush on context switch:** When the OS switches between processes, the TLB must be flushed because the virtual-to-physical mappings of one process are invalid for another. Modern architectures use Address Space Identifiers (ASID) tagged in the TLB to allow multiple processes' translations to coexist, avoiding costly full TLB flushes.

---

### Q7. Describe the DDR DRAM interface. What is the role of the memory controller?

**Answer:**

**DDR (Double Data Rate) DRAM** transfers data on both the rising and falling edges of the clock, doubling bandwidth compared to single-data-rate SDRAM.

**Key DDR signals:**

| Signal | Purpose |
|---|---|
| CK / CK# | Differential clock (DDR transfers happen on both edges) |
| CS# | Chip select |
| RAS# / CAS# / WE# | Command encoding (in DDR4/5 these are combined into CA bus) |
| BA[n:0] | Bank address |
| A[n:0] | Row/column address (multiplexed) |
| DQ[63:0] | Bidirectional data bus (64-bit for a standard DIMM) |
| DQS / DQS# | Differential data strobe (source-synchronous clocking for DQ) |
| ODT | On-die termination control |

**DRAM row/column access sequence:**

1. **Activate (ACT):** Open the target row, loading it into the row buffer (sense amplifiers). Latency: tRCD (RAS to CAS Delay, typically 14-17 ns in DDR4).
2. **Read/Write (CAS command):** Access the column. CAS latency (CL) is 14-22 cycles in DDR4.
3. **Precharge (PRE):** Close the row buffer and restore the bitlines. Required before opening a different row in the same bank. Latency: tRP.

**Row buffer management strategies:**
- **Open-page:** Keep the row buffer open. Row buffer hits (subsequent accesses to the same row) have ~CL latency with no tRCD overhead.
- **Closed-page:** Precharge after every access. Eliminates row buffer conflicts but removes the benefit of row buffer hits.
- **Adaptive:** Modern memory controllers dynamically choose based on access pattern prediction.

**Memory controller responsibilities:**
- Scheduling DRAM commands (ACT, CAS, PRE, REF) to maximize throughput.
- Enforcing DRAM timing constraints (tRCD, tCL, tRP, tRAS, tFAW, tRFC).
- Issuing auto-refresh commands (every tREFI = 7.8 us at standard temperature).
- DDR ECC: generating and checking error correcting codes.
- Power management: entering and exiting self-refresh mode.
- Address interleaving: distributing accesses across banks, ranks, and channels to maximize parallelism.

---

### Q8. What is ECC memory? How does SECDED work?

**Answer:**

**ECC (Error Correcting Code) memory** adds extra bits to each memory word to detect and correct bit errors caused by cosmic ray particle strikes (soft errors), voltage transients, or aging.

**SECDED (Single Error Correct, Double Error Detect):**
- The most common ECC scheme for DRAM.
- Adds 8 check bits to 64 data bits (72-bit ECC DIMM).
- Can correct any single-bit error and detect (but not correct) any double-bit error.

**How it works (Hamming code basis):**
- Each check bit C_i is the XOR of a specific subset of the 64 data bits, where the subset is defined by the Hamming code parity matrix.
- On a write: the 8 check bits are computed and stored alongside the 64 data bits.
- On a read: the controller recomputes the 8 check bits from the read data and XORs them with the stored check bits, producing an 8-bit syndrome.
  - Syndrome = 0x00: No error.
  - Syndrome has exactly one bit set or matches a column of the parity matrix: single-bit error detected and corrected.
  - Syndrome indicates multiple errors: double-bit error detected, uncorrectable (system logs the error and may trigger a machine check).

**Error rates and relevance:**

Soft error rates in DRAM are approximately 10^-9 errors per bit-hour for typical DRAM. A server with 256 GB of DRAM (~2 x 10^12 bits) would experience roughly a few thousand errors per hour without ECC. ECC is non-negotiable for server memory.

**Chipkill ECC:** Goes beyond SECDED. A single DRAM chip failure (which corrupts an entire byte or more simultaneously) is correctable. Requires more check bits (e.g., 128 data bits + 16 check bits). Used in high-reliability server designs.

---

### Q9. What is cache thrashing and how do you detect and mitigate it?

**Answer:**

**Cache thrashing** occurs when a workload repeatedly evicts cache lines it will need again in the very near future, resulting in a very high miss rate and poor performance even though the cache is not full in absolute terms.

**Root cause:** Conflict misses in direct-mapped or low-associativity caches. Two data structures that map to the same cache set (or same line in a direct-mapped cache) compete for the same storage location, evicting each other alternately.

**Example: Direct-mapped cache thrashing**
```c
// Cache: 4 KB direct-mapped, 64-byte lines, 64 sets
// Array A: starts at 0x0000  (maps to sets 0-63)
// Array B: starts at 0x1000  (also maps to sets 0-63, same index bits)

for (int i = 0; i < N; i++) {
    result += A[i] * B[i];  // A[i] evicts B[i], B[i] evicts A[i] -> 100% miss rate
}
```

**Detection:**
- Performance counters: LLC miss rate, MPKI (misses per kilo-instruction) > 10 indicates a problem.
- Cache profiling tools (Intel VTune, AMD uProf, ARM Streamline).
- Simulation with cache miss counters.

**Mitigation techniques:**

1. **Increase associativity:** Change the cache from direct-mapped to 4-way or 8-way. The conflict between A and B is resolved by the extra ways.
2. **Array padding:** Insert dummy elements to shift the starting address of one array, changing its cache index mapping.
3. **Cache coloring:** OS-level technique that assigns physically contiguous memory to processes/structures in a way that avoids index conflicts.
4. **Loop restructuring (cache blocking/tiling):** Restructure loops to work on small tiles of data that fit in cache simultaneously.
5. **Prefetching:** Tolerate (not fix) misses by prefetching ahead of time to hide latency.

---

## Advanced

### Q10. Explain cache coherence in a NUMA (Non-Uniform Memory Access) multiprocessor system. What is the role of the home node?

**Answer:**

In a NUMA system, multiple processor sockets are connected by a high-speed fabric (e.g., AMD Infinity Fabric, Intel UPI). Each socket has its own local DRAM ("local node"), and all sockets share a global physical address space. Accessing remote DRAM is 2-5x slower than local DRAM.

**Directory-based coherence** is used instead of snoopy bus protocols because broadcast on a large fabric is prohibitively expensive:

1. **Home node:** Each physical address is statically mapped to a home node. The home node's directory tracks which other nodes have cached copies of that cache line (and in what state).
2. **Local cache miss:** The requesting node sends a read request to the home node for that address.
3. **Directory lookup:** The home node checks whether any other node has the line dirty (Modified state).
   - **Not cached elsewhere:** Home node fetches from local DRAM and returns data. Directory updates to record the requesting node as a Shared sharer.
   - **Cached Shared in other nodes:** Home node returns data (from DRAM or sharer), adds requesting node to sharer list.
   - **Cached Modified in another node:** Home node sends an Intervention request to the owning node. The owning node writes back the data (or forwards directly) and transitions to Invalid or Shared.
4. **Write:** Home node sends invalidations to all sharers, waits for acknowledgments (ACKs), then grants ownership to the writer.

**NUMA-aware software design:**

- First-touch page allocation: Linux allocates a physical page on the NUMA node of the thread that first writes to it.
- Thread pinning: Pin performance-critical threads to the NUMA node where their data resides.
- Memory interleaving: Spread allocations across nodes for uniform access at the cost of average remote latency.

---

### Q11. How does a hardware prefetcher work? Describe stride prefetching and stream prefetching.

**Answer:**

A hardware prefetcher observes access patterns in the load/store unit and speculatively fetches cache lines into the cache before they are demanded, hiding DRAM latency.

**Stride prefetcher:**
- Detects when successive loads access addresses separated by a constant stride S (e.g., every 64 bytes, or every 4 bytes for an int array).
- Implementation: a stride detection table (indexed by PC of the load instruction) records the previous address and computes the delta. When the same stride is seen twice, prefetching begins.
- Works well for: array traversals, matrix row accesses, simple loop patterns.
- Fails on: irregular access patterns (linked lists, hash tables), stride changes.

**Stream (next-line) prefetcher:**
- Simpler: just prefetch the next N cache lines after any demand miss.
- Works for: sequential scans, code execution (instruction prefetch).
- Common implementation: prefetch next 2-8 lines into an L2 prefetch buffer on any L1 miss.

**GHB (Global History Buffer) prefetcher:**
- Maintains a history of miss addresses in a circular buffer, indexed by PC and correlated by address delta.
- Detects irregular but repeating patterns (e.g., access at offsets 0, 16, 256, 512 from a structure base).
- Used in modern server processors (Intel BIP, AMD AG-EIP).

**Prefetch aggressiveness trade-off:**
- Too aggressive: prefetcher pulls in data that is never used (cache pollution), evicting useful lines and increasing memory traffic unnecessarily.
- Too conservative: DRAM latency not hidden effectively.
- Modern prefetchers use confidence counters and throttle during high memory bandwidth utilization.

---

### Q12. Explain virtual memory. How do modern processors handle a 5-level page table walk efficiently?

**Answer:**

Virtual memory creates an abstraction where each process sees a large, private address space (e.g., 2^48 bytes in a 48-bit virtual address architecture) regardless of physical DRAM size. The OS and hardware cooperate to map virtual pages to physical pages on demand.

**5-level page table (x86-64 5-level paging, LA57):**

```
Virtual Address (57 bits):
[L5 index: 9] [L4 index: 9] [L3 index: 9] [L2 index: 9] [L1 index: 9] [Page offset: 12]

Total: 9+9+9+9+9+12 = 57 bits  (128 PB virtual address space)
```

Each level is a 512-entry table (9-bit index) where each entry is an 8-byte pointer to the next level. A full page table walk requires 5 sequential memory reads, potentially 5 cache misses.

**Optimizations to hide page table walk latency:**

1. **TLB hierarchy:** L1 ITLB/DTLB (fully-assoc, ~64 entries), L2 unified TLB (set-assoc, ~1024-1500 entries), L3 shared TLB in some designs.

2. **Hardware page table walker:** A dedicated state machine in the memory management unit (MMU) performs the walk autonomously while the CPU continues executing other instructions (speculative execution, out-of-order execution). On TLB miss, the PTW is dispatched immediately.

3. **Page-walk cache:** Caches intermediate page directory entries (L2, L3, L4, L5 table entries), so a walk for a page in the same 2 MB region only needs to re-fetch the final level (L1 page table entry).

4. **Large pages:** A single 2 MB or 1 GB TLB entry covers a huge number of physical pages, dramatically increasing TLB reach and reducing TLB misses for large contiguous allocations (DPDK, database buffer pools, GPU memory).

5. **VIPT (Virtually Indexed, Physically Tagged) L1 cache:** The L1 cache can be indexed using virtual address bits (which are available immediately, without waiting for the TLB) while the physical tag is being computed in parallel. The physical tag is checked when available to confirm a hit. This hides the TLB latency from L1 cache access entirely, provided the index bits fall within the page offset (bits below the page boundary, which are the same in both VA and PA).

---

### Q13. What is the MOESI protocol and how does it reduce memory traffic compared to MESI?

**Answer:**

MOESI adds the **Owned (O)** state to the MESI protocol. A line in the Owned state is:
- Present in this cache and possibly in other caches (shared).
- Dirty (does not match main memory -- the owning cache is responsible for the eventual writeback).

**Key difference from MESI:**

In MESI, when a Modified (M) line must be shared (because another core requests it):
1. The M-cache writes the dirty line back to memory.
2. The line transitions to Shared (S) in both caches.
3. Memory is updated on every downgrade from M to S.

In MOESI, when a Modified (M) line must be shared:
1. The M-cache sends the data directly to the requesting cache (cache-to-cache transfer).
2. The owning cache transitions to O (Owned: still dirty, still responsible for writeback).
3. The requesting cache transitions to S.
4. Memory is NOT written back until the O-line is finally evicted.

**Benefit:** Avoids a memory write on every M-to-S transition. Cache-to-cache transfers go directly over the coherence interconnect, which is much faster than round-tripping through DRAM. In workloads with frequent producer-consumer sharing (e.g., one core writes a result, another immediately reads it), MOESI provides significant bandwidth savings.

**Used in:** AMD processors (since Opteron), ARM Cortex-A series with ACE (AXI Coherency Extensions), POWER architecture.

---

### Q14. How does a memory controller schedule DRAM requests to maximize bandwidth?

**Answer:**

A DRAM controller maintains a **command queue** of pending requests and uses a scheduling algorithm to issue DRAM commands (ACT, CAS-R, CAS-W, PRE) in an order that maximizes bandwidth while respecting all timing constraints.

**FR-FCFS (First Ready, First Come First Served):**
- Priority order: row-buffer hits > row-buffer conflicts > row-buffer misses.
- Within each category: oldest request first.
- Advantage: maximizes row buffer hits, greatly increasing throughput for streaming workloads.
- Disadvantage: can starve low-priority requests (e.g., read requests can be indefinitely delayed by a stream of write hits to the same row).

**Starvation mitigation:**
- Add a timer: a request that has waited more than T_max cycles is promoted to highest priority regardless of row buffer state.
- Separate read and write queues: writes are drained in bursts (DRAM write efficiency is better in bursts) so they do not interfere with latency-sensitive reads.

**Bank-level parallelism:**
- Modern DRAM has 8-16 banks per rank, each with its own row buffer and set of sense amplifiers.
- The controller can issue ACT to bank 0 while CAS is ongoing in bank 1 and PRE is completing in bank 2.
- Address interleaving across banks (low-order address bits select the bank) maximizes bank-level parallelism for sequential access patterns.

**Refresh scheduling:**
- Auto-refresh (tREFI = 7.8 us) must be issued periodically.
- A naive controller stalls all accesses during refresh. Modern controllers use **deferred refresh** (postpone up to 8 refresh commands) to batch refreshes and minimize access disruption.
- LPDDR and DDR5 support **per-bank refresh (PBR):** refresh one bank at a time, allowing other banks to remain accessible, improving QoS for latency-sensitive workloads.

---

## Summary Reference

**Cache parameter quick-reference (typical x86 laptop, 2024):**

| Level | Size | Associativity | Line Size | Latency |
|---|---|---|---|---|
| L1-I | 32-64 KB | 8-way | 64 B | 4 cycles |
| L1-D | 32-64 KB | 8-12-way | 64 B | 4-5 cycles |
| L2 | 512 KB - 2 MB | 8-16-way | 64 B | 12-16 cycles |
| L3 (LLC) | 8-32 MB | 12-16-way | 64 B | 35-60 cycles |
| DRAM | 16-128 GB | -- | -- | 60-100 ns |

**Memory coherence states quick-reference:**

| Protocol | States |
|---|---|
| MSI | Modified, Shared, Invalid |
| MESI | Modified, Exclusive, Shared, Invalid |
| MOESI | Modified, Owned, Exclusive, Shared, Invalid |
| MESIF (Intel) | Modified, Exclusive, Shared, Invalid, Forward |
