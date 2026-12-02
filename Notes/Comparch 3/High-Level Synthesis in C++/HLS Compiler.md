**High-level synthesis (HLS)** means compiling a C++ function into a hardware block instead of processor instructions. AMD's tool is **Vitis HLS**, which adds `#pragma HLS` lines that recommend the compiler how to build the hardware. Because hardware is fixed at build time, this means no dynamic or runtime elements (malloc/new, no recursion, and array sizes are fixed). 

The HLS compiler does three jobs:
1. **Scheduling**: decide in which clock cycle each operation happens, accounting for dependencies and operator delays. Scheduling is a tradeoff between execution time and cost. A schedule that does more work in parallel takes less cycles but requires more components and area.
![[Pasted image 20261202174305.png|395]]
2. **Binding**: assign each operation to a hardware unit (multiply → DSP, compare → LUTs, array → BRAM ports)
3. **RTL generation**: output a VHDL/Verilog datapath plus FSM controller for Vivado to place and route.
### Parallel Hardware
There are four main ways to get parallel hardware:
1. **Pipelining**: this is parallelism in time. Split one loop iteration into steps and start the next iteration before the previous one ends. Each iteration is on a different step every cycle.
2. **Unrolling**: this is parallelism in space. Make several copies of the loop body to run several iterations at the same time. Less time, but more hardware.
3. **Array partitioning**: ![[Pasted image 20261202180041.png]]A BRAM only allows two reads per cycle. Splitting an array into banks multiplies this, like adding more doors to a warehouse.
4. **Dataflow**: Like pipelining, but works between functions. Each function (e.g. load(), compute(), store()) becomes its own circuit, connected by FIFOs. Each function works individually, operating on the incoming data and feeding its output to the next function in line.