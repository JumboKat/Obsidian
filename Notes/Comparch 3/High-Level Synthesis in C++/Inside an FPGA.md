![[Pasted image 20261202113429.png]]
The **Zynq UltraScale+** is one chip with two halves: a **processing system (PS)**, which contains the fixed CPUs, and the **programmable logic (PL)**, which is the FPGA fabric. The two are connected by **AXI ports**.

The PL is a grid of columns of identical tiles, each with its own job:
- CLB: configurable logic blocks, which hold the LUTs and FFs that implement general logic.
- DSP: MAC units.
- BRAM/URAM: on-chip memory.
- I/O: Pins to the outside world.
Each tile can be connected by a programmable network of wires. The dashed line represents regions that share the same clock network. Millions of configurable memory cells control every LUT, multiplexer, and routing switch. These are loaded from a **bitstream**, which is what makes the board programmable.
### Configurable Logic Block (CLB)
![[Pasted image 20261202121223.png]]
The **CLB** is the basic unit of PL and each is comprised of **Lookup Tables (LUTs)**. A LUT doesn't have any gates inside, but is instead a tiny piece of memory. An LUT takes six inputs, which are used to address the 64 possible output bits. The LUT maps inputs to outputs to implement logic functions (e.g. XOR, AND, comparator). So 'programming' a LUT means writing its truth table. It has two outputs, allowing it to act as either one 6-input function or two 5-input functions that share the same inputs. A **flip-flop (FF)** can capture and store the output until the next clock edge.

![[Pasted image 20261202121737.png]]
Each CLB is made up of 8 LUTs, a carry chain **CARRY8**, which links each CLB to the next CLB, as well as 16 FFs (2 per LUT). 

Outside of Boolean logic, LUT hardware can implement different things, including multi-bit arithmetic, distributed RAM, a shift register, and storage.
### DSP Slice
![[Pasted image 20261202122507.png]]
A DSP slice is a hardened MAC unit that performs fast arithmetic that has the infrastructure to perform many different operations. It has four possible inputs: A, D, B, C and contains:
- A pre-adder which can add A + D before multiplying.
- A multiplier (27 $\times$ 18) that multiplies pre-adder output by B to produce M.
- An ALU that adds, subtracts, or performs logic operations on either M + C, or PCIN (input from the previous DSP), to produce P
- The ALU can accumulate the previous output `P ← P + A×B`

The DSP only reaches full clock speed with internal registers enabled. A multiply has a latency of 3-4 cycles, but still delivers one output per cycle (due to pipelining), so the loop still has II = 1. DSPs are the scarcest resource on the board.
### Block RAM (BRAM)
![[Pasted image 20261202173422.png|585]]
BRAM is on-chip memory with two halves each with an independent port. Each has its own address, data in, write enable, clock, and data out. Each half being independent allows for two accesses each cycle.

![[Pasted image 20261202173604.png]]
While the memory amount is fixed, the shape is configurable. Alongside BRAM, there is also **UltraRAM (URAM)**.

