Loop unrolling and array partitioning are two optimization strategies that are often used together.
### Unrolling
Unrolling copies the hardware that executes the body of a loop, allowing multiple iterations to run simultaneously on different lanes. The unroll factor U denotes the number of copies of the body. For N iterations, the loop unrolls $\lceil N/U\rceil$ 