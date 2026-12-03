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
### MAC Arrays 