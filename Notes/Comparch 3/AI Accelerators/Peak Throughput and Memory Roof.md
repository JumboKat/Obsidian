Google's **Tensor Processing Unit (TPU)** is an AI accelerator that implements the principles of a [[Systolic Arrays||systolic array]]. It is built for neural networks with a large matrix multiply unit (MXU) with 256 $\times$ 256 = 65536 MAC cells. Each cell does one multiply and one add, which is two operations per cycle. On TPU, a deep neural network's activations stay on chip within a **unified buffer**, while the weights are retrieved from memory. Keeping activations l
### Peak Throughput (TOPS)
Given a clock rate of $700\ MHz=0.7\times 10^9$ cycles per second, this means that the MXU performs $65536\times 2 \times 0.7 \times 10^9=91.75\times 10^{12}$, which is about about 92 TOPS, or terra ($10^{12}$) operations per second.  
### Ridge Point
