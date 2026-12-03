Loop unrolling and array partitioning are two optimization strategies that are often used together.
### Unrolling
Unrolling copies the hardware that executes the body of a loop, allowing multiple iterations to run simultaneously on different lanes. The unroll factor U denotes the number of copies of the body. For N iterations, the loop unrolls $\lceil N/U\rceil$ times. Creating parallel hardware also means more inputs per cycle are necessary; memory ports can become a bottleneck and raise II > 1. This can be solved using array partitioning.
### Array Partitioning
One BRAM only has two ports, so any array in it can only deliver at most two values per cycle. A loop unrolled by a factor of U requires U reads per cycle to achieve II = 1. Partitioning splits one array into several independent memory banks, each with its own two ports. 
![[Pasted image 20261203143343.png|510]]
