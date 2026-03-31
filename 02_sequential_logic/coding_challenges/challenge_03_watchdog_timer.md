# Challenge 03: Watchdog Timer

## Problem Statement

Design a configurable watchdog timer (WDT) for use in an embedded SoC. The watchdog
must detect software hang conditions and trigger a system reset if the CPU fails to
periodically "kick" (service) the watchdog within a configured timeout interval.

Your solution must cover:
1. Basic watchdog: configurable timeout, kick mechanism, reset output.
2. Interrupt-before-reset: warning interrupt fires at half timeout, reset fires if not serviced.
3. Window watchdog: kick too early OR too late both trigger a reset.
4. Verilog implementation with APB register interface.
5. Software flow and safety considerations.

**Specification:**
- Timeout period: configurable, 1 to 2^N counts of a divided clock
- Kick: a write to a specific register reloads the counter
- Reset output: active-high, synchronous, minimum 16-cycle pulse width
- Interrupt output: warning flag, can be masked
- Window watchdog mode: kick must occur within a configured open window

---

## Background

### Why Watchdogs?

A watchdog timer solves the problem of a software hang. If the CPU enters an infinite loop,
deadlocks on a mutex, or suffers a stack overflow, it stops executing the periodic
"I'm alive" action (the kick). The watchdog then resets the CPU, returning it to a
known safe state and allowing recovery.

**Safety-critical requirement (ISO 26262, IEC 61508):** Watchdogs are mandatory in
ASIL-B and above automotive applications. The window watchdog is required for ASIL-C/D —
it catches not just "too late" kicks (CPU too slow/hung) but also "too early" kicks
(runaway or corrupted software executing the kick instruction from an unexpected context).

---

## Part 1: Basic Watchdog Design

### Block Diagram

```
APB Interface
   |
   v
+--------+    Load value     +-----------+      Count == 0
| Config |---timeout_val---> | Down      |--------------------> WDT_RST (after
| Regs   |                   | Counter   |                       stretch)
|        |<--- kick (write)--| (N-bit)   |
|        |                   |           |---halfway---> WDT_INT (if enabled)
|        |---wdt_en-------->+-----------+
|        |
|        |---window_low ---> Window comparator
+--------+
                             ^
                             |
                      prescaler (clock divide)
```

### Counting Principle

The counter is loaded with a timeout value and counts down. When it reaches zero:
- If the CPU has kicked (reloaded the counter) before reaching zero: safe, reset counter.
- If zero is reached without a kick: trigger the reset (or interrupt sequence).

---

## Part 2: Verilog Implementation

### Watchdog Timer with APB Register Interface

```verilog
// Watchdog Timer with APB interface
//
// Register Map (word-addressed, 32-bit registers):
//   0x00: WDT_CTRL  [0]=EN, [1]=INTEN (interrupt enable), [2]=WIN_EN (window mode)
//   0x04: WDT_LOAD  [N-1:0] = timeout value (loaded on kick or enable)
//   0x08: WDT_WIN   [N-1:0] = window lower bound (kick too early if count > WDT_WIN)
//   0x0C: WDT_KICK  write any value to kick (must write 0xABCD1234 for safety)
//   0x10: WDT_STAT  [0]=WDTF (timeout flag), [1]=WINTF (interrupt flag), [2]=WINF (window violation)
//   0x14: WDT_CLR   write 0xDEAD5AFE to clear WDT_STAT flags
//
// Reset key: WDT_KICK must receive 0xABCD1234 to be a valid kick.
// Any other write to WDT_KICK is ignored. This prevents accidental kicks from
// runaway code that happens to write to the WDT address with a wrong value.

module watchdog_timer #(
    parameter N = 16   // counter width: timeout range 1 to 2^16 - 1 cycles
) (
    // APB interface
    input  wire        PCLK,
    input  wire        PRESETn,
    input  wire        PSEL,
    input  wire        PENABLE,
    input  wire        PWRITE,
    input  wire [7:0]  PADDR,
    input  wire [31:0] PWDATA,
    output reg  [31:0] PRDATA,
    output wire        PREADY,
    output wire        PSLVERR,

    // Watchdog outputs
    output reg  wdt_rst,    // watchdog reset (synchronous, active-high)
    output reg  wdt_int     // watchdog interrupt (warning before reset)
);
    // APB is always ready, no errors
    assign PREADY  = 1'b1;
    assign PSLVERR = 1'b0;

    // -------------------------------------------------------
    // Register fields
    // -------------------------------------------------------
    reg         wdt_en, int_en, win_en;  // CTRL register bits
    reg [N-1:0] load_val;                // WDT_LOAD
    reg [N-1:0] win_val;                 // WDT_WIN (lower window bound)
    reg         wdt_flag, int_flag, win_flag;  // status bits

    // -------------------------------------------------------
    // Counter
    // -------------------------------------------------------
    reg [N-1:0] count;
    reg         rst_pending;   // set when timeout, cleared after reset pulse
    reg [4:0]   rst_stretch;   // counts 16 cycles for reset pulse width

    // APB write decode
    wire apb_write = PSEL & PENABLE & PWRITE;

    always @(posedge PCLK or negedge PRESETn) begin
        if (!PRESETn) begin
            wdt_en    <= 1'b0;
            int_en    <= 1'b0;
            win_en    <= 1'b0;
            load_val  <= {N{1'b1}};        // default to max timeout
            win_val   <= {N{1'b0}};        // default window: any time is OK
            wdt_flag  <= 1'b0;
            int_flag  <= 1'b0;
            win_flag  <= 1'b0;
            count     <= {N{1'b0}};
            rst_pending <= 1'b0;
            rst_stretch <= 5'd0;
            wdt_rst   <= 1'b0;
            wdt_int   <= 1'b0;
        end else begin
            // ---- APB writes ----
            if (apb_write) begin
                case (PADDR[7:0])
                    8'h00: begin   // CTRL
                        wdt_en  <= PWDATA[0];
                        int_en  <= PWDATA[1];
                        win_en  <= PWDATA[2];
                        // Writing WDT_EN=1 also loads the counter
                        if (PWDATA[0] && !wdt_en)
                            count <= load_val;
                    end
                    8'h04: load_val <= PWDATA[N-1:0];
                    8'h08: win_val  <= PWDATA[N-1:0];
                    8'h0C: begin   // KICK — requires magic value
                        if (PWDATA == 32'hABCD1234 && wdt_en) begin
                            // Window mode: kick is only valid if count <= win_val
                            if (win_en && count > win_val) begin
                                // Kick too early: window violation
                                win_flag    <= 1'b1;
                                rst_pending <= 1'b1;
                            end else begin
                                count <= load_val;  // reload counter
                            end
                        end
                    end
                    8'h14: begin   // WDT_CLR
                        if (PWDATA == 32'hDEAD5AFE) begin
                            wdt_flag <= 1'b0;
                            int_flag <= 1'b0;
                            win_flag <= 1'b0;
                        end
                    end
                    default: ;
                endcase
            end

            // ---- APB reads ----
            case (PADDR[7:0])
                8'h00: PRDATA <= {29'b0, win_en, int_en, wdt_en};
                8'h04: PRDATA <= {{32-N{1'b0}}, load_val};
                8'h08: PRDATA <= {{32-N{1'b0}}, win_val};
                8'h0C: PRDATA <= 32'h0;  // KICK is write-only
                8'h10: PRDATA <= {29'b0, win_flag, int_flag, wdt_flag};
                default: PRDATA <= 32'h0;
            endcase

            // ---- Watchdog counter logic ----
            if (wdt_en && !rst_pending) begin
                if (count == {N{1'b0}}) begin
                    // Timeout: set flags and trigger reset/interrupt sequence
                    wdt_flag    <= 1'b1;
                    rst_pending <= 1'b1;
                    if (int_en) begin
                        // Interrupt mode: fire interrupt first; reset fires next timeout
                        // (Simplified: in a real WDT, interrupt fires at half-timeout)
                        int_flag <= 1'b1;
                        wdt_int  <= 1'b1;
                        count    <= load_val;  // reload to give SW a chance to respond
                    end
                end else begin
                    count <= count - 1'b1;
                    // Interrupt-before-reset: fire interrupt at halfway point
                    if (int_en && (count == {1'b0, load_val[N-1:1]})) begin
                        int_flag <= 1'b1;
                        wdt_int  <= 1'b1;
                    end
                end
            end

            // ---- Reset pulse generation ----
            if (rst_pending) begin
                if (rst_stretch < 5'd16) begin
                    wdt_rst     <= 1'b1;
                    rst_stretch <= rst_stretch + 1'b1;
                end else begin
                    wdt_rst     <= 1'b0;
                    rst_pending <= 1'b0;
                    rst_stretch <= 5'd0;
                end
            end

            // Clear wdt_int after one cycle (it is level-flagged via int_flag)
            if (!rst_pending) wdt_int <= int_flag & int_en;
        end
    end

endmodule
```

---

## Part 3: Window Watchdog

A standard watchdog only catches "too late" kicks. A window watchdog additionally
catches "too early" kicks — software that kicks the watchdog more frequently than expected,
indicating runaway or corrupted code.

### Window Definition

```
Timeline of watchdog counter (counting down from LOAD_VAL):

LOAD_VAL ---|
            |  CLOSED WINDOW: kick too early here -> violation
            |
WIN_VAL  ---|
            |  OPEN WINDOW: valid kick zone
            |
0        ---+---> timeout if not kicked -> violation
```

### Timing Diagram

```
Count:   +LOAD_VAL+         +WIN_VAL+         0
         |<--- closed ------>|<-- open window-->|<- reset if not kicked
         |                   |                  |
Kick here (count > WIN_VAL): WINDOW VIOLATION   |
                         Kick here (ok):        |
                                      Kick here: ok but triggers next window
```

### Software Servicing Flow

```c
// Correct software flow for window watchdog (ASIL-C/D)
void task_main_loop(void) {
    WDT_CTRL = 0x07;                   // enable WDT, interrupt, window mode
    WDT_LOAD = 10000;                   // 10000 counts = 10 ms at 1 MHz prescaled
    WDT_WIN  = 5000;                    // open window: counts 5000 down to 0

    while (1) {
        do_critical_work();             // takes 5-8 ms typically

        // This kick must happen when counter is between WIN_VAL and 0
        // (i.e., 5-10 ms after last kick)
        WDT_KICK = 0xABCD1234;         // valid kick

        do_non_critical_work();         // fills remaining window time
    }
}

void wdt_interrupt_handler(void) {
    // Warning: counter at half-timeout. SW has until 0 to kick.
    // Log the event, prepare for potential reset.
    system_log_warning(WDT_WARNING);
    // If this fires, the main loop is too slow — investigate.
}
```

---

## Part 4: Safety Considerations

### Protection Against Runaway Code

1. **Magic kick value (0xABCD1234):** Runaway code writing random values to the WDT
   base address will not accidentally kick the watchdog. Only intentional writes of
   the specific magic value are accepted.

2. **Write-protect registers:** Once the WDT is configured and enabled, lock the CTRL,
   LOAD, and WIN registers using a separate lock bit:
   ```
   WDT_LOCK: write 0x55AA55AA to unlock, write anything else to lock permanently.
   ```
   After the boot sequence sets up the WDT and writes the lock value, software cannot
   change the timeout — even if corrupted.

3. **Independent clock domain:** Implement the WDT counter in a separate always-on
   clock domain (not gated by the CPU clock gate). A CPU clock-gate bug cannot
   accidentally pause the watchdog.

4. **Minimum timeout enforcement:** Prevent software from setting an arbitrarily short
   timeout (< N cycles) by clamping the LOAD value in hardware:
   ```verilog
   effective_load = (load_val < MIN_TIMEOUT) ? MIN_TIMEOUT : load_val;
   ```

5. **Reset output isolation:** The `wdt_rst` signal must be routed to the power-on reset
   controller and to all critical reset trees. If the CPU can mask or override the
   watchdog reset in software, the watchdog provides no safety guarantee.

### Reset Domain Considerations

The WDT reset (`wdt_rst`) should NOT reset the WDT's own configuration registers.
If the configuration is lost on WDT reset, the CPU would boot with a disabled watchdog
after recovery. Instead:

- WDT reset resets only the CPU and peripherals.
- WDT register state is preserved (or restored from flash by the bootloader).
- An explicit power-on reset (POR) resets everything including the WDT.
- The WDT status register (WDT_STAT) is sticky across WDT resets so software can
  detect that the last reset was caused by the watchdog.

---

## Part 5: Testbench

```verilog
module tb_watchdog;
    reg         PCLK, PRESETn;
    reg         PSEL, PENABLE, PWRITE;
    reg  [7:0]  PADDR;
    reg  [31:0] PWDATA;
    wire [31:0] PRDATA;
    wire        PREADY, PSLVERR;
    wire        wdt_rst, wdt_int;

    watchdog_timer #(.N(8)) dut (.*);

    always #5 PCLK = ~PCLK;

    // APB write task
    task apb_write;
        input [7:0]  addr;
        input [31:0] data;
        begin
            @(posedge PCLK);
            PSEL=1; PWRITE=1; PADDR=addr; PWDATA=data; PENABLE=0;
            @(posedge PCLK);
            PENABLE=1;
            @(posedge PCLK);
            PSEL=0; PENABLE=0;
        end
    endtask

    task apb_read;
        input [7:0] addr;
        begin
            @(posedge PCLK);
            PSEL=1; PWRITE=0; PADDR=addr; PENABLE=0;
            @(posedge PCLK);
            PENABLE=1;
            @(posedge PCLK);
            $display("  Read [0x%02h] = 0x%08h", addr, PRDATA);
            PSEL=0; PENABLE=0;
        end
    endtask

    integer i;
    initial begin
        PCLK=0; PRESETn=0; PSEL=0; PENABLE=0; PWRITE=0;
        repeat(4) @(posedge PCLK);
        PRESETn=1;

        // Test 1: Basic timeout (no kick)
        $display("--- Test 1: Timeout with no kick ---");
        apb_write(8'h04, 32'd20);          // LOAD = 20 counts
        apb_write(8'h00, 32'h01);          // EN=1
        // Wait for timeout + reset pulse
        repeat(40) @(posedge PCLK);
        $display("  wdt_rst = %b (expect 1 at some point)", wdt_rst);
        apb_read(8'h10);  // Read status

        // Test 2: Successful kick
        $display("--- Test 2: Successful kick before timeout ---");
        PRESETn=0; repeat(2) @(posedge PCLK); PRESETn=1;
        apb_write(8'h04, 32'd50);          // LOAD = 50
        apb_write(8'h00, 32'h01);          // EN=1
        repeat(30) @(posedge PCLK);
        apb_write(8'h0C, 32'hABCD1234);   // valid kick
        repeat(30) @(posedge PCLK);
        apb_write(8'h0C, 32'hABCD1234);   // kick again
        repeat(60) @(posedge PCLK);
        $display("  wdt_rst = %b (expect 0 throughout)", wdt_rst);

        // Test 3: Window violation (kick too early)
        $display("--- Test 3: Window violation ---");
        PRESETn=0; repeat(2) @(posedge PCLK); PRESETn=1;
        apb_write(8'h04, 32'd50);          // LOAD = 50
        apb_write(8'h08, 32'd20);          // WIN = 20 (open window: count 20->0)
        apb_write(8'h00, 32'h05);          // EN=1, WIN_EN=1
        repeat(10) @(posedge PCLK);        // kick when count ≈ 40 (still closed)
        apb_write(8'h0C, 32'hABCD1234);
        repeat(20) @(posedge PCLK);
        apb_read(8'h10);   // should show win_flag set

        $finish;
    end
endmodule
```

---

## Summary

| Feature | Basic WDT | Interrupt-Before-Reset WDT | Window WDT |
|---------|-----------|---------------------------|------------|
| Detects hang | Yes | Yes | Yes |
| Detects runaway (too fast) | No | No | Yes |
| SW warning before reset | No | Yes | Optional |
| Safety level (ISO 26262) | ASIL-A/B | ASIL-B/C | ASIL-C/D |
| Kick requirement | Any time before timeout | After interrupt | Within open window only |

**Common interview follow-ups:**
1. "How do you prevent the watchdog from resetting during a legitimate long computation?"
   Answer: Temporarily increase the timeout before the long task, then restore it after.
   Better: Break the long task into smaller chunks with kicks between each. Never disable
   the watchdog — that defeats the purpose.
2. "What if the interrupt service routine also hangs?" Answer: The WDT reset is a hard
   reset that fires regardless of interrupt state. The interrupt is only a warning.
3. "How is the WDT different from a software timer?" Answer: A software timer runs in
   the same execution context as the code it monitors. A hardware WDT is independent —
   a software hang cannot prevent the hardware counter from decrementing.
