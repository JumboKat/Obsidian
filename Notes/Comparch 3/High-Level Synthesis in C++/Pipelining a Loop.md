Without pipelining, only one iteration runs at a time, from start to finish. With pipelining and II=1, we start a new iteration every cycle. The **iteration latency (IL)** is the duration of one iteration from start to finish in clock cycles.
![[Pasted image 20261203141203.png|500]]

Registers are placed after every step, so that every step can hold the values of a different iteration.
![[Pasted image 20261203141108.png|319]]

If II = 2, a new iteration is started every 2 cycles. 
![[Pasted image 20261203141409.png]]

The maximum number of iterations in flight at any given time is given by $\frac{IL}{II}$. So, if IL = 8 cycles and II is 2 cycles, then the maximum number of iterations in flight at once is 4. Once the pipeline is full, one iteration finishes every 2 cycles. With 8 stages but only four in flight at a time, half the pipeline's capacity is unused since every stage is busy only on every other cycle.