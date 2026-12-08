Ideated in 1982, a **systolic array** is a grid of identical units. Data 'pulses' from neighbour to neighbour each clock cycle (like the contractions of a heart pumping blood, hence the name 'systolic'). The idea died out around the year 2000 when it did not have a practical use case. It was revived with the rise of [[Neural Network Architectures||neural networks]] and are now the basis of every data centre.

Every unit in the grid is a MAC. Inputs in the form of vectors are passed in from the left, with each input vector's entrance timed one cycle apart, and one element from each vector moved to the right by one position each cycle. Each cycle, every MAC performs the following operation:
$$S_1=S0+wx$$
Or, output sum = input sum + weight times input.

After computation, each MAC unit passes its partial sum downward and the input it received rightward. There are two implementations of the systolic array: **weight-stationary** and **output-stationary**.
### Weight-Stationary
![[Pasted image 20261203152108.png|572]]

In a weight-stationary systolic array, weights are preloaded to each MAC unit in the beginning. The weights, as the name implies, do not move afterward; only inputs and outputs do. Partial sums flow down until they accumulate into the final result, as shown in the diagram below:
![[Pasted image 20261203153131.png|572]]
#### Example
Take a 2 $\times$ 2 weight-stationary systolic array that hold the following weight matrix:
![[Pasted image 20261203153007.png|357]]
With two input vectors $x=(x_0, x_1)=(5,6)$ and $x'=(x'_0,x'_1)=(7,8)$. The array computes:  $$y_n=\sum_{k}x_kw_{kn}=x_0w_{0n}+x_1x_{1n}$$
Each element of each input vector corresponds to a row in the array. They enter the array in the following order:
![[Pasted image 20261203153744.png|505]]
##### Cycle 0
![[Pasted image 20261203153903.png|357]]
In cycle 0, row 0 receives $x_0=5$. PE(0,0) computes $0+w_(00)\times x=0+1\times 5 = 5$. At the end of the cycle, PE(0,0)'s x register holds 5 (for PE(0,1)) and its p register holds 5 (for PE(1,0)). Only one MAC is used this cycle.
##### Cycle 1
![[Pasted image 20261203154457.png]]
- PE(0,0) receives $x'_0$ and computes $0+1\times 7 = 7$
- PE(0,1) receives $x=5$ from its left neighbour and computes the first term of $y_1$: $0+2\times 5=10$
- PE(1,0) receives partial sum $p=5$ from above as well as input $x_1=6$ (now released by the delay register). It computes $5+3\times 6=23$. This is the bottom of the array, so $y_0=23$ leaves the array as an output.
- The value 5 was used twice before leaving at the right edge, while only being read once from the buffer. 3 out of 4 MACs were used this cycle.
##### Cycle 2
![[Pasted image 20261203154952.png]]
- PE(0,1) receives $x'_1=7$ as its input and computes $0+2\times 7=14$.
- PE(1,0) receives partial sum $p=7$ and input $x'_1=8$ to compute $y'_0=7+3\times 8=31$$, which leaves as an output.
- In this cycle the array works on both vectors. This is the pipelining.
##### Cycle 3
![[Pasted image 20261203155935.png]]
In cycle 3, only one MAC unit is in use. 
- PE(1,1) receives the partial sum $p=14$ and input $x'_1=8$ and computes $y'_1=14+4\times 8=46$. With this output leaving the array, the multiply is now complete, with the accumulators holding $y'=(31,46)$.

#### Time and Utilization
**Work**: each vector needs $K\times N$ MACs (one per PE). 
**Time**: In general, B vectors on a K $\times$ N array takes $T=B+K+N-2$ cycles. Each vector is skewed so it reaches the PE at row K, column N at cycle $B+K+N$ (data moves one PE per cycle along the row and partial sums move one PE per cycle down the column).

**Utilization**: The general formula for utilization is $$U=\frac{B}{B+K+N-2}$$
Increasing the amount of vectors increases the array's PE utilization rate.
**Reads**: Only four input values were read. Without the array, 8 MACs would need 16 operand reads.
### Output-Stationary
Where weight-stationary had each PE preloaded with one weight and outputs passed down during computation, output-stationary passes weights down during computation and has each PE keep one output, which is read after computation is complete. 
#### Example
This example uses the same weight matrix and input vectors.
##### Cycle 0
![[Pasted image 20261203162322.png|385]]
- PE(0,0) gets $x_0=5$ from the left and $w_{00}=1$ from above, accumulating $0+1\times 5 = 5$
##### Cycle 1
![[Pasted image 20261203162429.png|393]]
- PE(0,0) receives $x_1=6$ and $w_{10}=3$ and adds the weight $\times$ input to its previous partial sum ($5+3\times 6=23$). With no more inputs and weights coming in, the output $y_0=23$ is complete, but stays in the PE.
- PE(0,1) receives 5 from its neighbour and weight $w_{01}=2$ to accumulate $0+5\times 2=10$.
- PE(1,0) receives the weight 1 and input $x'_0=7$ to accumulate $0+1\times 7=7$.
##### Cycle 2
![[Pasted image 20261203162825.png|409]]
- PE(0,1) receives input 6 and weight $w_{1,1}=4$ to accumulate $10+4\times 6=34$, which is the output value for $y_1$.
- PE(1,0) receives input $x'_1=8$ and weight 3 to accumulate $7+3\times 8 = 31$, which is the output value for $y'_0$.
- PE(1,1) receives input 7 and weight = 2 to accumulate $0+2\times 7=124$.
##### Cycle 3
![[Pasted image 20261204145509.png]]
- PE(1,1) takes input 8 and weight 4 to accumulate $14+4\times 8=46$, the final value for $y'_1$.
- All four accumulators now hold their final results
##### Cycles 4-5
Now the results need to be moved out the bottom. 