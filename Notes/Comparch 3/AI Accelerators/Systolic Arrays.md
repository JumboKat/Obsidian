Ideated in 1982, a **systolic array** is a grid of identical units. Data 'pulses' from neighbour to neighbour each clock cycle (like the contractions of a heart pumping blood, hence the name 'systolic'). The idea died out around the year 2000 when it did not have a practical use case. It was revived with the rise of [[Neural Network Architectures||neural networks]] and are now the basis of every data centre.

Every unit in the grid is a MAC. Inputs in the form of vectors are passed in from the left, with each input vector's entrance timed one cycle apart, and one element from each vector moved to the right by one position each cycle. Each cycle, every MAC performs the following operation:
$$S_1=S0+wx$$
Or, output sum = input sum + weight times input.

After computation, each MAC unit passes its partial sum to the next neighbour horizontally and vertically. Those receiving it horizontally take the sum as their input, while those receiving it vertically take the sum as the input sum. There are two implementations of the systolic array: **weight-stationary** and **output-stationary**.
### Weight-Stationary
![[Pasted image 20261203152108.png|572]]

In a weight-stationary systolic array, weights are preloaded to each MAC unit in the beginning. The weights, as the name implies, do not move afterward; only inputs and outputs do. Partial sums flow down until they accumulate into the final result, as shown in the diagram below:
![[Pasted image 20261203153131.png|572]]
#### Example
Take a 2 $\times$ 2 weight-stationary systolic array that hold the following weight matrix:
![[Pasted image 20261203153007.png|357]]
With two input vectors $x=(x_0, x_1)=(5,6)$ and $x'=(x'_0,x'_1)=(7,8)$. The array computes:  $$y_n=\sum_{k}x_kw_{kn}=x_0w_{0n}+x_1x_{1n}$$
![[Pasted image 20261203153744.png|505]]
Each element of each input vector corresponds to a row in the array. 