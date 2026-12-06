Sparsity is the measure of the proportion of weights in a neural network that are zero. Sparsity can be taken advantage of to minimize memory traffic. There are different kinds of sparsity:
 ![[Pasted image 20261205184948.png|217]]
 - **Unstructured**: any random weight can be pruned (zeroed). It is possible for 50-90% of weights to be zero. However, the unpredictable nature of the placement of zeroes means we cannot actually exploit them, which simply results in SIMD lanes going idle.
 - **Structured**: zeroes in a fixed pattern (N zeroes for every M values). For example 2 zeroes in every group of 4 values. 
 - **Activation**: 