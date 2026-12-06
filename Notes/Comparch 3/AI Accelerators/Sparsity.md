Sparsity is the measure of the proportion of weights in a neural network that are zero. Sparsity can be taken advantage of to minimize memory traffic. There are different kinds of sparsity:
 ![[Pasted image 20261205184948.png|217]]
 - **Unstructured**: any random weight can be pruned (zeroed). It is possible for 50-90% of weights to be zero. However, the unpredictable nature of the placement of zeroes means we cannot actually exploit them, which simply results in SIMD lanes going idle.
 - **Structured**: zeroes in a fixed pattern (N zeroes for every M values). For example 2 zeroes in every group of 4 values. 
 - **Activation**: activation outputs that are zeroes.
### Example
2:4 structured sparsity means that in every group of 4 weights, at most two are non-zero. Take a row of eight FP16 weights and prune it to 2:4. Instead of storing all 8 values, we store only the non-zero ones plus a 2-bit index each that states its position in each group. 

Dense values gives $8\times 16=128$ bits. Sparse values gives: 4 values $\times$ 16 bits + 4 indices $\times$ = 64 + 8 = 72 bits. 

$72/128=0.5625=$ 56% storage.




