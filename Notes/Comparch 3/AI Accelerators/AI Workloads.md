There are four main operations of AI workloads to be accelerated:
1. **GEMV**: general matrix $\times$ vector.
2. **GEMM**: general matrix $\times$ matrix. This is really just a batch of GEMVs sharing one matrix.
3. **Convolution**: sliding a small filter over an image.
4. **Feed-forward network (FNN) in a transformer**: one token is two GEMVs. An operation on a batch of tokens is two GEMMs.

Almost everything AI computation boils down to a matrix multiply. 

![[Pasted image 20261203145709.png]]