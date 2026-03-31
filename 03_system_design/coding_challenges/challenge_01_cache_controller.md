# Challenge 01: Cache Controller

## Problem Statement

Design a direct-mapped cache controller for a 256-byte data cache with 16-byte cache lines,
connected to a 16-bit byte-addressable main memory. Implement write-back with a dirty bit.

Your solution must include:
1. Address decomposition (tag, index, offset) with worked calculation.
2. Cache state machine for read hit, read miss, write hit, and write miss.
3. Write-back vs write-through comparison with worked examples.
4. Verilog FSM implementation of the cache controller.
5. Discussion of coherency implications in a multi-core system.

**Specification:**
- Cache size: 256 bytes total
- Cache line size: 16 bytes (16 words of 1 byte each; or 4 words of 4 bytes)
- Mapping: Direct-mapped (one set per cache line)
- Write policy: Write-back (dirty bit per line)
- Replacement: Not needed for direct-mapped (no choice on eviction)
- Address: 16-bit byte address

---

## Part 1: Address Decomposition

### Calculation

```
Cache size:      256 bytes
Cache line size: 16 bytes
Number of lines: 256 / 16 = 16 lines
Index bits:      log2(16) = 4 bits  [select which cache line]
Offset bits:     log2(16) = 4 bits  [select byte within cache line]
Tag bits:        16 - 4 - 4 = 8 bits

Address format (16-bit):
  [15:8] Tag (8 bits) | [7:4] Index (4 bits) | [3:0] Offset (4 bits)
```

### Worked Example

Memory address 0x1A3C:
```
Binary: 0001 1010 0011 1100
Tag:    0001 1010          = 0x1A = 26
Index:  0011               = 3
Offset: 1100               = 12

This address maps to cache line 3.
If cache line 3 holds a line with tag=0x1A, it is a HIT.
The requested byte is at offset 12 within the cached line.
```

Second address 0x2A3C:
```
Binary: 0010 1010 0011 1100
Tag:    0010 1010          = 0x2A = 42
Index:  0011               = 3
Offset: 1100               = 12

Maps to cache line 3 — SAME INDEX as 0x1A3C.
Tag 0x2A != 0x1A: MISS. Cache line 3 must be replaced.
If the current line 3 is dirty, it must be written back to memory first.
```

This is a **conflict miss** — two addresses that map to the same cache line compete for
the same slot regardless of available space in other lines.

---

## Part 2: Cache State Machine

### States

```
IDLE:      Waiting for CPU memory request.
COMPARE:   Compare incoming address tag with the stored tag for the indexed line.
           Determine: HIT or MISS.
WRITEBACK: Evict the dirty cache line to memory before loading new data.
ALLOCATE:  Fetch the new cache line from memory (line fill).
           On write miss, write data is merged after the fill.
STALL:     Hold the CPU while memory operations complete.
```

### State Transitions

```
IDLE
  |-- CPU request arrives --> COMPARE

COMPARE
  |-- HIT (read):  Supply data to CPU; return to IDLE
  |-- HIT (write): Update cache, set dirty bit; return to IDLE
  |-- MISS + clean: ALLOCATE (no writeback needed)
  |-- MISS + dirty: WRITEBACK (must evict first)

WRITEBACK
  |-- Memory write complete --> ALLOCATE

ALLOCATE
  |-- Memory read complete + write miss: merge write data, set dirty bit
  |-- Memory read complete + read miss: supply data to CPU
  |-- Both: return to IDLE

State diagram:
      +----- CPU request ------+
      |                        v
    IDLE <--- done -------- COMPARE
                               |  Miss + dirty
                               +-----------> WRITEBACK --> ALLOCATE --> IDLE
                               |  Miss + clean                ^
                               +------------------------------>+
```

---

## Part 3: Write-Back vs Write-Through

### Write-Through

Every write to cache also writes to main memory immediately.

**Advantages:**
- No dirty bit needed.
- Cache and memory always consistent — easier coherency.
- On a cache miss (eviction), no writeback needed.

**Disadvantages:**
- Every write generates a memory write, even for frequently updated locations.
- Write buffer required to avoid stalling CPU on every write.
- Memory bandwidth saturated by write traffic.

**Example:** CPU writes to address 0x1A38 four times in a loop.
- Write-through: 4 memory writes.
- Write-back: 4 cache writes (1 dirty bit set); only 1 memory write when line is evicted.

### Write-Back (this design)

Writes update the cache only and set the dirty bit. The dirty line is written to memory
only when it is evicted.

**Dirty bit example:**

| Cache Line | Valid | Dirty | Tag  | Data |
|------------|-------|-------|------|------|
| Line 3     | 1     | 0     | 0x1A | ...  |

CPU writes to 0x1A38 (tag=0x1A, index=3, offset=8):
- HIT (tag matches, valid=1).
- Update data[8] in line 3.
- Set dirty=1.

| Cache Line | Valid | Dirty | Tag  | Data |
|------------|-------|-------|------|------|
| Line 3     | 1     | **1** | 0x1A | ... |

Now CPU accesses 0x2A38 (tag=0x2A, index=3):
- MISS (tag 0x2A ≠ 0x1A). Dirty=1 → must writeback.
- Writeback: write 16 bytes of line 3 to memory address 0x1A30.
- Allocate: read 16 bytes from memory address 0x2A30.
- Set dirty=0, valid=1, tag=0x2A.

---

## Part 4: Verilog Cache Controller

```verilog
// Direct-mapped cache controller
// - 16 lines, 16 bytes per line, 16-bit byte address
// - Write-back policy with dirty bit
// - Separate memory interface (assume single-cycle memory for simplicity;
//   replace mem_ready with a counter for multi-cycle memory)

module cache_controller (
    input  wire        clk,
    input  wire        rst_n,

    // CPU interface
    input  wire        cpu_req,       // CPU requesting a memory access
    input  wire        cpu_we,        // 1=write, 0=read
    input  wire [15:0] cpu_addr,      // byte address
    input  wire [7:0]  cpu_wdata,     // write data (byte)
    output reg  [7:0]  cpu_rdata,     // read data (byte)
    output reg         cpu_ready,     // high when data is available to CPU

    // Memory interface (to/from main memory or next cache level)
    output reg         mem_req,       // memory access request
    output reg         mem_we,        // 1=write to memory, 0=read from memory
    output reg  [15:0] mem_addr,      // memory byte address (always line-aligned)
    output reg  [127:0] mem_wdata,    // cache line to write back (16 bytes)
    input  wire [127:0] mem_rdata,    // cache line read from memory
    input  wire        mem_ready      // memory transaction complete
);
    // -----------------------------------------------------------
    // Cache storage (modelled as registers for simulation clarity)
    // In silicon: implemented as SRAM array
    // -----------------------------------------------------------
    reg        valid [0:15];          // valid bit per line
    reg        dirty [0:15];          // dirty bit per line
    reg [7:0]  tag   [0:15];          // 8-bit tag per line
    reg [127:0] data [0:15];          // 16-byte cache line data

    // -----------------------------------------------------------
    // Address decomposition
    // -----------------------------------------------------------
    wire [7:0] addr_tag    = cpu_addr[15:8];
    wire [3:0] addr_index  = cpu_addr[7:4];
    wire [3:0] addr_offset = cpu_addr[3:0];

    // -----------------------------------------------------------
    // Cache hit/miss detection
    // -----------------------------------------------------------
    wire hit = valid[addr_index] && (tag[addr_index] == addr_tag);

    // -----------------------------------------------------------
    // FSM
    // -----------------------------------------------------------
    typedef enum logic [2:0] {
        IDLE      = 3'd0,
        COMPARE   = 3'd1,
        WRITEBACK = 3'd2,
        ALLOCATE  = 3'd3,
        FINISH    = 3'd4
    } state_t;

    state_t state, next_state;

    // Latch the CPU request for use across multiple states
    reg        req_we;
    reg [15:0] req_addr;
    reg [7:0]  req_wdata;

    // State register
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            state <= IDLE;
            integer i;
            for (i = 0; i < 16; i = i + 1) begin
                valid[i] <= 1'b0;
                dirty[i] <= 1'b0;
            end
        end else begin
            state <= next_state;
        end
    end

    // FSM next-state and output logic
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            cpu_ready <= 1'b0;
            cpu_rdata <= 8'h0;
            mem_req   <= 1'b0;
            mem_we    <= 1'b0;
        end else begin
            // Defaults
            cpu_ready <= 1'b0;
            mem_req   <= 1'b0;

            case (state)
                IDLE: begin
                    if (cpu_req) begin
                        // Latch request
                        req_we    <= cpu_we;
                        req_addr  <= cpu_addr;
                        req_wdata <= cpu_wdata;
                        next_state <= COMPARE;
                    end
                end

                COMPARE: begin
                    if (hit) begin
                        if (req_we) begin
                            // Write hit: update cache, set dirty
                            data[addr_index][addr_offset*8 +: 8] <= req_wdata;
                            dirty[addr_index] <= 1'b1;
                        end else begin
                            // Read hit: return data
                            cpu_rdata <= data[addr_index][addr_offset*8 +: 8];
                        end
                        cpu_ready  <= 1'b1;
                        next_state <= IDLE;
                    end else begin
                        // Miss
                        if (valid[addr_index] && dirty[addr_index]) begin
                            // Dirty eviction required
                            mem_req   <= 1'b1;
                            mem_we    <= 1'b1;
                            // Writeback address: reconstruct from stored tag + index
                            mem_addr  <= {tag[addr_index], addr_index, 4'b0000};
                            mem_wdata <= data[addr_index];
                            next_state <= WRITEBACK;
                        end else begin
                            // Clean eviction: go directly to allocate
                            mem_req    <= 1'b1;
                            mem_we     <= 1'b0;
                            mem_addr   <= {req_addr[15:4], 4'b0000}; // line-aligned
                            next_state <= ALLOCATE;
                        end
                    end
                end

                WRITEBACK: begin
                    mem_req <= 1'b1;
                    mem_we  <= 1'b1;
                    if (mem_ready) begin
                        // Writeback complete; now fetch new line
                        mem_we    <= 1'b0;
                        mem_addr  <= {req_addr[15:4], 4'b0000};
                        next_state <= ALLOCATE;
                    end
                end

                ALLOCATE: begin
                    mem_req <= 1'b1;
                    mem_we  <= 1'b0;
                    if (mem_ready) begin
                        // Line fill complete: install line
                        data[addr_index]  <= mem_rdata;
                        tag[addr_index]   <= req_addr[15:8];
                        valid[addr_index] <= 1'b1;
                        dirty[addr_index] <= req_we;  // dirty if write-miss

                        if (req_we) begin
                            // Merge write data into newly-allocated line
                            data[addr_index][req_addr[3:0]*8 +: 8] <= req_wdata;
                        end else begin
                            cpu_rdata <= mem_rdata[req_addr[3:0]*8 +: 8];
                        end
                        cpu_ready  <= 1'b1;
                        mem_req    <= 1'b0;
                        next_state <= IDLE;
                    end
                end

                default: next_state <= IDLE;
            endcase
        end
    end

    // Combinational next_state needed for FSM — declared above as reg;
    // this simplified version merges seq and comb for clarity.
    // In production: separate combinational next_state always block.

endmodule
```

---

## Part 5: Multi-Core Coherency Discussion

### The Coherency Problem

In a multi-core system, two cores (Core A and Core B) may each have a direct-mapped
cache. If Core A writes to address X (line now dirty in Core A's cache), and Core B
subsequently reads address X, Core B's cache may contain a stale copy — reading incorrect
data.

### MESI Protocol (Modified, Exclusive, Shared, Invalid)

The most common cache coherency protocol for write-back caches:

| State    | Meaning |
|----------|---------|
| Modified | Line is dirty; only this cache has a valid copy. Memory is stale. |
| Exclusive | Line is clean; only this cache has a copy. Memory is up-to-date. |
| Shared   | Line is clean; multiple caches may hold copies. Memory is up-to-date. |
| Invalid  | Cache line does not contain valid data. |

**Transitions triggered by our direct-mapped cache:**

| Event | Initial State | Transition |
|-------|---------------|------------|
| CPU read hit | M/E/S | No change |
| CPU write hit | E/M | -> Modified |
| CPU write hit | S | -> Invalid (others must be invalidated) |
| Another core reads our M line | M | -> Shared (we supply data; memory updated) |
| Another core writes to same line | Any | -> Invalid |

### Snooping vs Directory Protocol

**Snooping (used in our design, typical for 2-8 cores):**
All caches share a common bus. Every cache controller monitors (snoops) all bus transactions.
When a write is broadcast on the bus, all other caches with that line in S state invalidate it.
Simple but does not scale beyond 16-32 cores (bus bandwidth becomes a bottleneck).

**Directory protocol (used in large multicore):**
A directory keeps track of which caches hold each memory line. On a write, the directory
sends targeted invalidation messages only to the caches that hold the line. Scales to
hundreds of cores but requires more complex state machine and memory for the directory.

**Common interview question:** "Why can't you just use write-through to solve coherency?"
Answer: Write-through ensures memory is up-to-date, but another cache may still hold
a stale copy of the line. Write-through reduces the stale window but does not eliminate it.
True coherency requires an invalidation or update protocol.
