There are four main operations of AI workloads to be accelerated:
1. **GEMV**: general matrix $\times$ vector.
2. **GEMM**: general matrix $\times$ matrix. This is really just a batch of GEMVs sharing one matrix.
3. **Convolution**: sliding a small filter over an image.
4. **Feed-forward network (FNN) in a transformer**: one token is two GEMVs. An operation on a batch of tokens is two GEMMs.
Almost every AI computation boils down to a matrix multiply. So an AI accelerator is, first, a machine for MAC operations and second, a machine for feeding the MACs.

The biggest cost comes from moving the data rather than the computations themselves. Shrinking operand sizes also significantly reduces power.
![[Pasted image 20261203145709.png|519]]\

Thus, AI accelerators follow two main design rules:
1. Reuse every operand fetched from far away as much as possible.
2. Shrink operands.

From these rules, we get four main optimization techniques behind every AI accelerator:
1. MAC arrays with data reuse: MACs are side-to-side, each value read from memory is used many times, passed along to each MAC. The classic example of this is the [[Systolic Arrays||systolic array]]. This focuses on making the arithmetic cheap and dense.
2. [[Peak Throughput and Memory Roof||Bandwidth]]: MACs are only useful if memory can deliver data fast enough.
3. Fewer bits: smaller operands means fewer bytes to move. This can be achieved with [[Quantization||quantization]].
4. [[Sparsity]]: skip work for values that are zero or not needed.
The last three ideas try to minimize bytes moved per useful operation.