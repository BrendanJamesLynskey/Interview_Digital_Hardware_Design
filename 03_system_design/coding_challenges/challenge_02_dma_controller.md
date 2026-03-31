# Challenge 02: DMA Controller

## Problem Statement

Design a single-channel DMA (Direct Memory Access) controller that transfers data
between memory and peripherals without CPU involvement.

Your solution must cover:
1. Register interface (source address, destination address, length, control, status).
2. State machine for single-beat and burst transfers.
3. Bus arbitration (request/grant handshake).
4. Interrupt generation on transfer completion.
5. Scatter-gather extension (descriptor-based transfers).
6. Verilog implementation of the core state machine.

**Specification:**
- 32-bit address and data bus
- Burst transfer size: configurable 1 to 256 beats
- Source/destination: memory or peripheral (4 combinations)
- AHB-Lite master interface for memory
- Interrupt on transfer complete and on error

---

## Background

### Why DMA?

Without DMA, copying 1 MB from a flash chip to SDRAM requires:
1. CPU reads 4 bytes from flash (at least 2 instructions: load address, load data).
2. CPU writes 4 bytes to SDRAM (at least 2 instructions: store data, increment address).
3. CPU checks count and loops (at least 2 more instructions).
Total: ~6 instructions × 250,000 iterations = 1.5 million CPU cycles.

With DMA: CPU programs 3 registers and starts the transfer. DMA engine moves all
1,048,576 bytes autonomously while CPU is free to do other work. DMA completes and
raises an interrupt.

### DMA Transfer Types

| Type | Description |
|------|-------------|
| Memory-to-memory | Copy data between two memory regions |
| Peripheral-to-memory | ADC → SDRAM (audio, sensor data) |
| Memory-to-peripheral | SDRAM → DAC or SPI TX FIFO |
| Peripheral-to-peripheral | ADC → DAC (audio pass-through) |

---

## Part 1: Register Map

```
Offset  Register     Access  Description
0x00    DMA_SRC      R/W     Source start address (32-bit byte address)
0x04    DMA_DST      R/W     Destination start address
0x08    DMA_LEN      R/W     Transfer length in beats (32-bit)
0x0C    DMA_CTRL     R/W     Control register (see below)
0x10    DMA_STAT     R/clear Status register
0x14    DMA_BURST    R/W     Burst size (number of beats per burst, 1-256)
0x18    DMA_DESC     R/W     Scatter-gather descriptor list base address
0x1C    DMA_NEXT     R/W     Next descriptor address (auto-updated by DMA)

DMA_CTRL bit fields:
  [0]   EN       : Enable DMA engine (start transfer when 1)
  [1]   IE       : Interrupt enable (on completion)
  [2]   SRC_INC  : Increment source address after each beat
  [3]   DST_INC  : Increment destination address after each beat
  [4]   SRC_PERI : Source is a peripheral FIFO (address fixed, flow-controlled by DREQ)
  [5]   DST_PERI : Destination is a peripheral FIFO
  [6]   SG_EN    : Scatter-gather mode (use descriptor list)
  [7]   CYCLIC   : Cyclic mode (restart from first descriptor after last)
  [8]   ABORT    : Write 1 to abort ongoing transfer

DMA_STAT bit fields:
  [0]   BUSY     : Transfer in progress
  [1]   DONE     : Transfer complete (write 1 to clear)
  [2]   ERR      : Bus error during transfer (write 1 to clear)
  [3]   ABORT    : Transfer was aborted (write 1 to clear)
```

---

## Part 2: State Machine

### States

```
IDLE       - Waiting for EN=1
WAIT_BUS   - Requesting bus from arbiter (asserting HBUSREQ)
READ       - AHB read cycle (data from source)
WRITE      - AHB write cycle (data to destination)
WAIT_PERI  - Waiting for peripheral DREQ (peripheral ready signal)
SG_FETCH   - Fetching next scatter-gather descriptor from memory
COMPLETE   - Transfer done; assert interrupt
ERROR      - Bus error or abort; assert error interrupt
```

### State Transition Diagram

```
         EN=1
IDLE ---------> WAIT_BUS
  ^                 |
  |          HGRANT received
  |                 v
  |          +------+-------+
  |          | WAIT_PERI    |  (if SRC_PERI and DREQ not yet asserted)
  |          +------+-------+
  |                 |  DREQ asserted (peripheral has data)
  |                 v
  |              READ       <-----+
  |                 |             |  (beat done, more beats in burst)
  |                 v             |
  |             WRITE  ----------+
  |                 |
  |          transfer_done?
  |          +------+-------+
  |          | SG_EN?       |
  |          | -> SG_FETCH  | no -> COMPLETE
  |          +------+-------+
  |                 |
  |          more descriptors? -> IDLE (or back to WAIT_BUS for next descriptor)
  |
  +<------------ COMPLETE (re-arm if CYCLIC)
  +<------------ ERROR (on AHB HRESP=ERROR or ABORT)
```

---

## Part 3: Verilog Implementation

```verilog
// Single-channel DMA controller
// AHB-Lite master interface + APB slave configuration interface

module dma_controller (
    input  wire        clk,
    input  wire        rst_n,

    // APB slave (configuration)
    input  wire        PSEL, PENABLE, PWRITE,
    input  wire [7:0]  PADDR,
    input  wire [31:0] PWDATA,
    output reg  [31:0] PRDATA,
    output wire        PREADY,

    // AHB-Lite master (data transfers)
    output reg         HBUSREQ,       // bus request to arbiter
    input  wire        HGRANT,        // bus grant from arbiter
    output reg  [31:0] HADDR,
    output reg  [2:0]  HBURST,        // 3'b001 = INCR (undefined length burst)
    output reg  [1:0]  HTRANS,        // 2'b00=IDLE, 2'b10=NONSEQ, 2'b11=SEQ
    output reg         HWRITE,
    output reg  [31:0] HWDATA,
    input  wire [31:0] HRDATA,
    input  wire        HREADY,
    input  wire        HRESP,         // 0=OKAY, 1=ERROR

    // Peripheral flow control
    input  wire        dreq,          // peripheral has data ready (src) or space (dst)
    output wire        dack,          // DMA acknowledging the request

    // Interrupt
    output reg         irq            // completion interrupt
);
    assign PREADY = 1'b1;

    // -------------------------------------------------------
    // Configuration registers
    // -------------------------------------------------------
    reg [31:0] dma_src, dma_dst, dma_len, dma_burst_reg;
    reg        en, ie, src_inc, dst_inc, src_peri, dst_peri;
    reg        busy_flag, done_flag, err_flag;

    // -------------------------------------------------------
    // Internal state
    // -------------------------------------------------------
    typedef enum logic [3:0] {
        IDLE      = 4'd0,
        WAIT_BUS  = 4'd1,
        WAIT_PERI = 4'd2,
        READ_ADDR = 4'd3,  // AHB address phase of read
        READ_DATA = 4'd4,  // AHB data phase of read; capture HRDATA
        WRITE_ADDR= 4'd5,  // AHB address phase of write
        WRITE_DATA= 4'd6,  // AHB data phase of write; present HWDATA
        SG_FETCH  = 4'd7,
        COMPLETE  = 4'd8,
        DMA_ERROR = 4'd9
    } state_t;

    state_t state;

    reg [31:0] cur_src, cur_dst, remain;
    reg [31:0] rdata_buf;   // buffer between READ and WRITE phases
    reg [7:0]  burst_count; // beats remaining in current burst

    assign dack = (state == WAIT_PERI) && dreq;

    // -------------------------------------------------------
    // APB register access
    // -------------------------------------------------------
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            dma_src      <= 32'h0;
            dma_dst      <= 32'h0;
            dma_len      <= 32'h0;
            dma_burst_reg<= 32'd4;   // default burst size = 4
            en           <= 1'b0;
            ie           <= 1'b0;
            src_inc      <= 1'b1;
            dst_inc      <= 1'b1;
            src_peri     <= 1'b0;
            dst_peri     <= 1'b0;
            done_flag    <= 1'b0;
            err_flag     <= 1'b0;
        end else begin
            if (PSEL && PENABLE && PWRITE) begin
                case (PADDR)
                    8'h00: dma_src       <= PWDATA;
                    8'h04: dma_dst       <= PWDATA;
                    8'h08: dma_len       <= PWDATA;
                    8'h0C: begin
                        en       <= PWDATA[0];
                        ie       <= PWDATA[1];
                        src_inc  <= PWDATA[2];
                        dst_inc  <= PWDATA[3];
                        src_peri <= PWDATA[4];
                        dst_peri <= PWDATA[5];
                    end
                    8'h10: begin
                        // Status: write 1 to clear
                        if (PWDATA[1]) done_flag <= 1'b0;
                        if (PWDATA[2]) err_flag  <= 1'b0;
                    end
                    8'h14: dma_burst_reg <= PWDATA;
                    default: ;
                endcase
            end

            // Read
            case (PADDR)
                8'h00: PRDATA <= dma_src;
                8'h04: PRDATA <= dma_dst;
                8'h08: PRDATA <= dma_len;
                8'h0C: PRDATA <= {26'h0, dst_peri, src_peri, dst_inc, src_inc, ie, en};
                8'h10: PRDATA <= {28'h0, err_flag, done_flag, busy_flag, 1'b0};
                8'h14: PRDATA <= dma_burst_reg;
                default: PRDATA <= 32'h0;
            endcase
        end
    end

    // -------------------------------------------------------
    // DMA FSM
    // -------------------------------------------------------
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            state       <= IDLE;
            HBUSREQ     <= 1'b0;
            HTRANS      <= 2'b00;
            HWRITE      <= 1'b0;
            HBURST      <= 3'b001;
            irq         <= 1'b0;
            busy_flag   <= 1'b0;
            burst_count <= 8'd0;
        end else begin
            irq <= 1'b0;  // default: no interrupt

            case (state)
                IDLE: begin
                    busy_flag <= 1'b0;
                    if (en && dma_len != 0) begin
                        cur_src     <= dma_src;
                        cur_dst     <= dma_dst;
                        remain      <= dma_len;
                        busy_flag   <= 1'b1;
                        HBUSREQ     <= 1'b1;
                        state       <= WAIT_BUS;
                    end
                end

                WAIT_BUS: begin
                    if (HGRANT) begin
                        // Bus granted
                        if (src_peri && !dreq) begin
                            state <= WAIT_PERI;  // wait for peripheral
                        end else begin
                            // Issue AHB read address
                            HADDR  <= cur_src;
                            HTRANS <= 2'b10;   // NONSEQ
                            HWRITE <= 1'b0;
                            state  <= READ_ADDR;
                        end
                    end
                end

                WAIT_PERI: begin
                    if (dreq) begin
                        HADDR  <= cur_src;
                        HTRANS <= 2'b10;
                        HWRITE <= 1'b0;
                        state  <= READ_ADDR;
                    end
                end

                READ_ADDR: begin
                    // Address phase accepted when HREADY=1
                    if (HREADY) begin
                        state <= READ_DATA;
                    end
                end

                READ_DATA: begin
                    // Data phase: latch incoming read data
                    if (HREADY) begin
                        if (HRESP) begin
                            // AHB error
                            err_flag <= 1'b1;
                            HTRANS   <= 2'b00;  // IDLE
                            HBUSREQ  <= 1'b0;
                            state    <= DMA_ERROR;
                        end else begin
                            rdata_buf <= HRDATA;
                            // Now issue write address phase
                            HADDR  <= cur_dst;
                            HTRANS <= 2'b10;
                            HWRITE <= 1'b1;
                            state  <= WRITE_ADDR;
                        end
                    end
                end

                WRITE_ADDR: begin
                    if (HREADY) begin
                        HWDATA <= rdata_buf;
                        state  <= WRITE_DATA;
                    end
                end

                WRITE_DATA: begin
                    if (HREADY) begin
                        if (HRESP) begin
                            err_flag <= 1'b1;
                            HTRANS   <= 2'b00;
                            HBUSREQ  <= 1'b0;
                            state    <= DMA_ERROR;
                        end else begin
                            // Beat completed: update pointers
                            if (src_inc) cur_src <= cur_src + 4;
                            if (dst_inc) cur_dst <= cur_dst + 4;
                            remain <= remain - 1;

                            if (remain == 1) begin
                                // Last beat
                                HTRANS  <= 2'b00;   // IDLE
                                HBUSREQ <= 1'b0;
                                state   <= COMPLETE;
                            end else begin
                                // More beats: issue next read
                                HADDR  <= src_inc ? cur_src + 4 : cur_src;
                                HTRANS <= 2'b10;
                                HWRITE <= 1'b0;
                                // Could use HTRANS=SEQ for burst — simplified here
                                state  <= READ_ADDR;
                            end
                        end
                    end
                end

                COMPLETE: begin
                    done_flag <= 1'b1;
                    busy_flag <= 1'b0;
                    en        <= 1'b0;
                    if (ie) irq <= 1'b1;
                    state     <= IDLE;
                end

                DMA_ERROR: begin
                    busy_flag <= 1'b0;
                    en        <= 1'b0;
                    if (ie) irq <= 1'b1;
                    state     <= IDLE;
                end

                default: state <= IDLE;
            endcase
        end
    end

endmodule
```

---

## Part 4: Scatter-Gather Extension

### Concept

A single DMA transfer (src, dst, len) can only move a contiguous block. Scatter-gather
(S/G) extends this to a **list of descriptors**, each defining one contiguous transfer.
The DMA engine chains descriptors automatically.

**Use case:** Network packet DMA. An Ethernet packet is assembled from fragments in
non-contiguous memory buffers. S/G DMA collects the fragments and transmits them as
a single packet without CPU involvement.

### Descriptor Structure (16 bytes)

```
Offset  Width  Field
0x00    32     SRC_ADDR     - Source address for this segment
0x04    32     DST_ADDR     - Destination address for this segment
0x08    32     LEN          - Transfer length (bytes)
0x0C    32     NEXT         - Address of next descriptor (0 = end of list)
                             Bit 0: set to 1 for last descriptor in cyclic list
```

### S/G State Machine Addition

After COMPLETE state, if SG_EN=1:
1. Read NEXT field from the current descriptor (SG_FETCH state).
2. If NEXT==0: transfer chain complete, assert interrupt.
3. If NEXT!=0: load new src/dst/len from NEXT descriptor; begin next transfer.

```verilog
// SG_FETCH state: read next descriptor from NEXT_ADDR
SG_FETCH: begin
    HADDR  <= sg_next_addr;
    HTRANS <= 2'b10;
    HWRITE <= 1'b0;
    // After 4 reads (src, dst, len, next), load registers and go to WAIT_BUS
    // (Implementation uses a sub-counter for the 4-field read)
end
```

---

## Part 5: Arbitration and Priority

In a multi-channel DMA system, multiple DMA channels compete for the system bus. An
arbiter selects which channel gets the bus.

### Round-Robin Arbitration

Each channel is given a turn in sequence. After channel 0 completes a burst, channel 1
gets the bus, then channel 2, etc. Fair but may not meet real-time requirements.

### Fixed Priority Arbitration

Channel 0 has highest priority; channel N-1 has lowest. High-priority channels (e.g.,
audio DMA) always preempt lower-priority channels. Risk of starvation for low-priority channels.

### Weighted Round-Robin

Each channel is assigned a weight (number of bursts per arbitration round). Higher
weight channels get proportionally more bandwidth. Used in complex SoC interconnects
to guarantee bandwidth to latency-sensitive peripherals while not starving others.

### Bus Parking

When no DMA channel requests the bus, the arbiter "parks" the bus at the last granted
master (or at the CPU). This prevents an extra arbitration cycle when the master quickly
releases and re-requests the bus for the next burst.

```
HBUSREQ asserted by DMA channel
         |
         v
    [Round-Robin Arbiter]
         |
         +--> HGRANT to selected channel (one cycle later)
         |
         +--> All other channels: HGRANT = 0
```
