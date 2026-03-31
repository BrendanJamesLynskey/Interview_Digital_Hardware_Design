# Challenge 03: Priority Interrupt Controller

## Problem Statement

Design a vectored priority interrupt controller (PIC) supporting 8 interrupt sources,
fixed priority encoding, masking, pending/in-service tracking, and end-of-interrupt (EOI)
signaling. Extend to support nested interrupts.

Your solution must include:
1. Priority encoding and interrupt vector generation.
2. Interrupt pending register (IPR), interrupt mask register (IMR), in-service register (ISR).
3. Edge-triggered vs level-triggered interrupt handling.
4. Nesting: higher-priority interrupt preempts a lower-priority interrupt.
5. EOI (End-Of-Interrupt) mechanism.
6. Verilog implementation with APB register interface.
7. Software interrupt handling flow.

**Specification:**
- 8 interrupt sources (IRQ[7:0]); IRQ[0] = highest priority
- Fixed priority (IRQ[0] > IRQ[1] > ... > IRQ[7])
- Vectored: controller provides interrupt vector number to CPU
- Level-sensitive and edge-triggered modes selectable per source
- Maskable per source (IMR) and globally (GIE)

---

## Background

### Interrupt Controller Architecture

An interrupt controller sits between peripheral interrupt sources and the CPU interrupt
input. Its jobs are:

1. **Detect** interrupt requests (edge or level).
2. **Prioritise** multiple simultaneous requests.
3. **Mask** sources that software has disabled.
4. **Signal** the CPU (assert INT pin).
5. **Provide vector** so the CPU can jump directly to the correct ISR.
6. **Track in-service** interrupts to support nesting.
7. **Accept EOI** from software ISR when the interrupt is handled.

```
IRQ[7:0] --> [Edge Detector / Level Register] --> IPR (Interrupt Pending Register)
                                                       |
IMR (Mask Register) --> [AND mask] <-------------------+
                                |
                                v
                     [Priority Encoder] --> VECT (interrupt vector)
                                |
                                +----------> INT (to CPU)
ISR (In-Service Register) <--- [Set on INT ack; clear on EOI]
```

---

## Part 1: Priority Encoding

### Fixed Priority Encoder (8-to-3)

Output the index of the highest-priority pending and unmasked interrupt:

```
masked_pending = IPR & ~IMR   // apply mask

Priority: bit 0 > bit 1 > ... > bit 7

If masked_pending = 8'b00001010 (bits 1 and 3 active):
  Highest priority = bit 1
  VECT = 3'd1
  INT = 1
```

**Priority encoder logic:**
```
INT  = |masked_pending                // any unmasked pending interrupt
VECT = (masked_pending[0]) ? 3'd0 :
       (masked_pending[1]) ? 3'd1 :
       (masked_pending[2]) ? 3'd2 :
       (masked_pending[3]) ? 3'd3 :
       (masked_pending[4]) ? 3'd4 :
       (masked_pending[5]) ? 3'd5 :
       (masked_pending[6]) ? 3'd6 :
                             3'd7;

// Implemented as a priority MUX (casez or conditional chain)
```

---

## Part 2: Edge vs Level Detection

### Level-Triggered Interrupt

- IRQ is asserted (e.g., active-high) and remains high as long as the peripheral has data.
- The interrupt controller sees the interrupt as pending as long as IRQ is high.
- If the CPU masks the interrupt before servicing it, the interrupt re-appears when unmasked.
- Must be cleared at the peripheral (read FIFO, acknowledge register) before EOI.

```
IRQ (level):   ______|---|__|------|_____
                     Fires again because the source is still active when mask is removed
```

### Edge-Triggered Interrupt

- Only the rising (or falling) edge of IRQ sets the pending bit.
- IPR bit is set on the edge and remains set even if IRQ goes low.
- Cleared only by EOI (software acknowledgement).
- Risk: if the edge is missed (IRQ glitches, or edge occurs while masked), the interrupt
  is lost permanently.
- Advantage: source need not hold the line; single-pulse signals work correctly.

```
IRQ (edge):   ______|_|________________________
IPR bit:      __________|--------------------    (set on rising edge, cleared by EOI)
```

### Detection Logic (per source)

```verilog
// Configure per source: ETCR[i] = 1 for edge, 0 for level
always @(posedge clk or negedge rst_n) begin
    irq_d <= irq;   // one-cycle delay for edge detection
    for (i = 0; i < 8; i++) begin
        if (ETCR[i]) begin
            // Edge-triggered: set on rising edge
            if (irq[i] && !irq_d[i]) IPR[i] <= 1'b1;
        end else begin
            // Level-triggered: pending = current state of IRQ
            IPR[i] <= irq[i];
        end
        // EOI clears the pending bit (edge mode only; level auto-clears when IRQ drops)
        if (eoi && eoi_id == i) IPR[i] <= 1'b0;
    end
end
```

---

## Part 3: Verilog Implementation

```verilog
// 8-source Priority Interrupt Controller with APB interface
//
// Register Map:
//   0x00: IMR   - Interrupt Mask Register (1=masked, 0=enabled)
//   0x04: IPR   - Interrupt Pending Register (RO; write 1 to clear in edge mode)
//   0x08: ISR   - In-Service Register (RO; set when interrupt acknowledged)
//   0x0C: VECT  - Current interrupt vector (RO; highest-priority pending unmasked)
//   0x10: ETCR  - Edge/Level select (1=edge, 0=level)
//   0x14: GIE   - Global interrupt enable (bit 0)
//   0x18: EOI   - End of Interrupt (write vector number to clear ISR bit)
//   0x1C: SOFT  - Software interrupt (write vector number to set IPR bit)

module pic_8 (
    input  wire        clk,
    input  wire        rst_n,

    // APB slave
    input  wire        PSEL, PENABLE, PWRITE,
    input  wire [7:0]  PADDR,
    input  wire [31:0] PWDATA,
    output reg  [31:0] PRDATA,
    output wire        PREADY, PSLVERR,

    // Interrupt sources
    input  wire [7:0]  irq,      // interrupt request lines

    // CPU interface
    output reg         INT,      // interrupt signal to CPU
    output reg  [2:0]  VECT,     // interrupt vector (3-bit index 0-7)
    input  wire        IACK      // CPU interrupt acknowledge (one-cycle pulse)
);
    assign PREADY  = 1'b1;
    assign PSLVERR = 1'b0;

    // -------------------------------------------------------
    // Registers
    // -------------------------------------------------------
    reg [7:0] IMR;     // interrupt mask (1 = masked)
    reg [7:0] IPR;     // interrupt pending
    reg [7:0] ISR;     // in-service (set when ISR[i]'s interrupt acknowledged)
    reg [7:0] ETCR;    // edge/level control
    reg       GIE;     // global interrupt enable

    // -------------------------------------------------------
    // Edge detection
    // -------------------------------------------------------
    reg [7:0] irq_d;   // previous-cycle IRQ values

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) irq_d <= 8'h0;
        else        irq_d <= irq;
    end

    // -------------------------------------------------------
    // IPR update
    // -------------------------------------------------------
    wire [7:0] irq_rising = irq & ~irq_d;   // rising edge detection

    always @(posedge clk or negedge rst_n) begin
        integer i;
        if (!rst_n) begin
            IPR <= 8'h0;
        end else begin
            for (i = 0; i < 8; i = i + 1) begin
                if (ETCR[i]) begin
                    // Edge-triggered: set on rising edge
                    if (irq_rising[i]) IPR[i] <= 1'b1;
                end else begin
                    // Level-triggered: follows IRQ
                    IPR[i] <= irq[i];
                end
            end
            // APB write to IPR clears bits (write-1-to-clear, edge mode)
            if (PSEL && PENABLE && PWRITE && PADDR == 8'h04)
                IPR <= IPR & ~PWDATA[7:0];
            // Software interrupt: set IPR bit
            if (PSEL && PENABLE && PWRITE && PADDR == 8'h1C)
                IPR[PWDATA[2:0]] <= 1'b1;
        end
    end

    // -------------------------------------------------------
    // ISR update
    // -------------------------------------------------------
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            ISR <= 8'h0;
        end else begin
            // Set ISR bit when CPU acknowledges (one ISR bit per nesting level allowed)
            if (IACK && INT)
                ISR[vect_int] <= 1'b1;
            // Clear ISR bit on EOI
            if (PSEL && PENABLE && PWRITE && PADDR == 8'h18)
                ISR[PWDATA[2:0]] <= 1'b0;
        end
    end

    // -------------------------------------------------------
    // Priority encoder
    // -------------------------------------------------------
    // Pending and unmasked and not in service at this priority or higher
    // For nesting: an interrupt is served only if its priority is higher
    // than the current in-service interrupt (lower index = higher priority)
    wire [7:0] masked_pending = IPR & ~IMR;

    // Determine the highest-priority in-service interrupt
    // (lowest index bit set in ISR)
    wire [2:0] isr_priority;
    assign isr_priority = ISR[0] ? 3'd0 :
                          ISR[1] ? 3'd1 :
                          ISR[2] ? 3'd2 :
                          ISR[3] ? 3'd3 :
                          ISR[4] ? 3'd4 :
                          ISR[5] ? 3'd5 :
                          ISR[6] ? 3'd6 : 3'd7;

    // Only interrupt if pending priority is higher than current in-service
    // (i.e., lower vector number)
    wire [2:0] vect_int;
    assign vect_int = masked_pending[0] ? 3'd0 :
                      masked_pending[1] ? 3'd1 :
                      masked_pending[2] ? 3'd2 :
                      masked_pending[3] ? 3'd3 :
                      masked_pending[4] ? 3'd4 :
                      masked_pending[5] ? 3'd5 :
                      masked_pending[6] ? 3'd6 : 3'd7;

    wire any_pending = |masked_pending;
    // Allow preemption: new interrupt only if vect_int < isr_priority (or ISR is empty)
    wire can_interrupt = any_pending && GIE &&
                         (ISR == 8'h0 || vect_int < isr_priority);

    // -------------------------------------------------------
    // INT and VECT outputs
    // -------------------------------------------------------
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            INT  <= 1'b0;
            VECT <= 3'd0;
        end else begin
            INT  <= can_interrupt;
            VECT <= vect_int;
        end
    end

    // -------------------------------------------------------
    // APB register reads and writes
    // -------------------------------------------------------
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            IMR  <= 8'hFF;   // all masked by default
            ETCR <= 8'h00;   // level-triggered by default
            GIE  <= 1'b0;
        end else begin
            if (PSEL && PENABLE && PWRITE) begin
                case (PADDR)
                    8'h00: IMR  <= PWDATA[7:0];
                    8'h10: ETCR <= PWDATA[7:0];
                    8'h14: GIE  <= PWDATA[0];
                    default: ;
                endcase
            end
            // APB reads
            case (PADDR)
                8'h00: PRDATA <= {24'h0, IMR};
                8'h04: PRDATA <= {24'h0, IPR};
                8'h08: PRDATA <= {24'h0, ISR};
                8'h0C: PRDATA <= {29'h0, vect_int};
                8'h10: PRDATA <= {24'h0, ETCR};
                8'h14: PRDATA <= {31'h0, GIE};
                default: PRDATA <= 32'h0;
            endcase
        end
    end

endmodule
```

---

## Part 4: Nested Interrupt Flow

### Software Handler with Nesting

```c
// Interrupt vector table entry for IRQ 2 (e.g., UART RX)
void irq2_handler(void) {
    // Step 1: Read VECT to confirm which interrupt this is
    uint32_t vec = PIC->VECT;   // should be 2

    // Step 2: Re-enable global interrupts to allow higher-priority nesting
    // (The CPU disables IRQ on entry to the handler via hardware)
    PIC->GIE = 1;               // allow IRQ 0 or 1 to preempt us

    // Step 3: Service the interrupt (read UART FIFO, etc.)
    handle_uart_rx();

    // Step 4: Disable global interrupts before EOI (prevent race)
    PIC->GIE = 0;

    // Step 5: Send EOI — clears ISR[2] so IRQ 2 can fire again
    PIC->EOI = vec;             // write 2 to EOI register

    // Step 6: Re-enable at CPU level (CPU returns from exception)
    // CPU IRET/ERET instruction re-enables interrupts and restores program counter
}
```

### Nested Interrupt Timeline

```
Time -->
CPU:      [Task] -------[IRQ2 ISR]-----------------[IRQ2 resumed]-- [Task]
                 ^                ^
                 | IRQ2 fires     | IRQ0 fires (higher priority)
                 |                |
                 |           [IRQ0 ISR] ---[EOI 0]---+
                 |                                    |
                 +------------------------------------+ IRQ2 ISR resumes

ISR reg:  0x00  0x04         0x05       0x04        0x00
                (IRQ2)  (IRQ2+IRQ0)  (IRQ2)
```

---

## Part 5: Edge vs Level — Interview Comparison

| Property | Level-Triggered | Edge-Triggered |
|----------|----------------|----------------|
| Persistent signal required | Yes | No (single pulse OK) |
| Interrupt can be lost | No (re-fires while asserted) | Yes (if edge missed) |
| Must clear source before EOI | Yes | No |
| Multiple events before service | Single interrupt (merged) | Must pulse multiple times |
| Glitch sensitivity | Low (filters out short pulses) | High (every rising edge fires) |
| Suitable for shared interrupt lines | Yes | No |
| Used for | GPIO, UART status, slower peripherals | DMA done, timer, fast peripherals |

**Shared interrupt lines (PCI INTx):** Multiple devices share one IRQ line (wire-OR).
The interrupt controller must be level-triggered. The CPU reads each device's status
register to determine which device raised the interrupt, services it, and if the line
remains asserted, services the next device. This continues until the line de-asserts.
Edge-triggered sharing would lose events from devices whose edge occurred while the line
was already high.

**Common interview mistake:** Claiming edge-triggered interrupts are always better
(faster response). Level-triggered interrupts are mandatory for shared lines and for
peripherals where the CPU may not service the interrupt immediately — the peripheral
holds the request until acknowledged, preventing missed events.
