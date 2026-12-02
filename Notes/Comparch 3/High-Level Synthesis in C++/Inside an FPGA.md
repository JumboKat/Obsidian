![[Pasted image 20261202113429.png]]
The **Zynq UltraScale+** is one chip with two halves: a **processing system (PS)**, which contains the fixed CPUs, and the **programmable logic (PL)**, which is the FPGA fabric. The two are connected by **AXI ports**.

The PL is a grid of columns of identical tiles, each with its own job:
- CLB: configurable logic blocks, which hold the LUTs and FFs that implement general logic.
- DSP: MAC units.
- BRAM/URAM: on-chip memory.
- I/O: Pins to the outside world.
Each tile can be connected by a programmable network of wires. The dashed line represents regions that share the same clock network. Millions of configurable memory cells control every LUT, multiplexer, and routing switch. These are loaded from a **bitstream**, which is what makes the board programmable.