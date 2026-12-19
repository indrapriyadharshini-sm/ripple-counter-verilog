# ripple-counter-verilog
4-bit asynchronous ripple counter built from T flip-flops in Verilog, with a self-checking testbench. Simulated in EDA Playground.
# 4-bit Ripple Counter in Verilog

A 4-bit up counter built from four T flip-flops, with an asynchronous reset
and a self-checking testbench.

## What it does
- The counter counts up from 0 to 15 (0000 to 1111), then wraps back to 0.
- The input `t` must be 1 for the counter to count.
- When `reset` is 1, the output goes to 0 immediately, without waiting for a clock edge.

## How it works
- Each T flip-flop flips its output when `t = 1` at its clock edge.
- The first flip-flop gets the main clock.
- Each next flip-flop is clocked by the inverted output of the one before it.
  So when one bit goes from 1 to 0, it makes the next bit flip.
- The change "ripples" from the first bit to the last bit, so it is called a ripple counter.

## Files
| File | Purpose |
|---|---|
| `t_flipflop.v` | T flip-flop with asynchronous reset |
| `ripple_counter.v` | 4-bit counter made from four T flip-flops |
| `ripple_counter_tb.v` | Testbench that checks the counter |

## Ports (ripple_counter)
| Port | Direction | Meaning |
|---|---|---|
| `clk` | input | Clock |
| `t` | input | Toggle enable (1 = count) |
| `reset` | input | Asynchronous reset (active-high) |
| `q[3:0]` | output | 4-bit count |

## What the testbench checks
1. Reset sets `q` to 0000.
2. After reset is released, the counter counts up by 1 on every clock edge.
3. The count wraps around from 1111 to 0000.
4. A reset in the middle of counting brings `q` back to 0000.
5. The counter starts again from 0001 after that reset.
6. It prints "passed" or an error message for each check, and a final result.

## How to run
1. Open [EDA Playground](https://edaplayground.com).
2. Paste the design files in the design window and the testbench in the testbench window.
3. Choose a simulator (for example, Icarus Verilog) and click **Run**.
4. Open the waveform (`ripple_counter.vcd`) to see `clk` and `q[3:0]` counting.

## Author
Indrapriyadharshini S M, B.Tech Electronics and Communication, SRM IST
