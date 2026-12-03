Loop unrolling and array partitioning are two optimization strategies that are often used together.
### Unrolling
Unrolling copies the hardware that executes the body of a loop, allowing multiple iterations to run simultaneously on different lanes. The unroll factor U denotes the number of copies of the body. For N iterations, the loop unrolls $\lceil N/U\rceil$ times. Creating parallel hardware also means more inputs per cycle are necessary; memory ports can become a bottleneck and raise II > 1. This can be solved using array partitioning.
### Array Partitioning
One BRAM only has two ports, so any array in it can only deliver at most two values per cycle. A loop unrolled by a factor of U requires U reads per cycle to achieve II = 1. Partitioning splits one array into several independent memory banks, each with its own two ports. There are three ways to distribute the array elements among memory banks:
![[Pasted image 20261203143343.png|510]]
- **Block**: elements are stored in consecutive chunks of memory. Best when different regions of the array are accessed and worked on at the same time.
- **Cyclic**: elements are dealt out round-robin. Consecutive indices land in different banks. Best for unrolled loops that reads consecutive elements in the same cycle, as they do not contend for the same ports when you read for them.
- **Complete**: every element gets its own register.

`dim` picks the index to split along. Partitioning provides more ports and reads per cycle, but costs more BRAM blocks and multiplexer LUTs to select the right memory.
### Partitioning and Unrolling Together
![[Pasted image 20261203144331.png]]Partitioning without unrolling means only one operand is used, while the rest of them are unused each cycle. Unrolling without partitioning means multiple lanes wait on only a single operand, and all but one of the lanes go unused each cycle.

Unrolling and partitioning should match. For 16 lanes, there should be a matching number of ports feeding it sufficient operands every cycle.