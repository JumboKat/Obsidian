Some problems only care about the goal state rather than the path to reach it. **Local search** prioritizes the goal over the path. It optimizes memory, keeping only the current candidate.
### Hill Climbing
![[Pasted image 20261212192331.png]]
**Hill climbing** is a local search algorithm that simply moves toward the best neighbour (higher or lower than the current) and returns the current state when nothing is better. It can get stuck at local maxima/minima and plateaus. At a plateau, the algorithm may bounce around equal-value neighbours forever, so we need a limit on the number of sideways moves. Restarting from a new state can also help avoid getting stuck. These improve the model's performance, but are not perfect solutions. To escape local optima, the algorithm needs to sometimes explore worse states to find better ones, which is what [[Local Search#Simulated Annealing||simulated annealing]] does. 
### 8-Queens Problem
![[Pasted image 20261212191853.png]]
The **8-Queens problem** involves placing eight queens on a 8x8 chessboard in a way where no two queens threaten each other (no two queens share the same row, column, or diagonal). There are 92 solutions for an 8x8 board, or 12 excluding rotations and reflections.
### Simulated Annealing
For minimization, **simulated annealing** accepts improvements and sometimes allows uphill moves in order to escape local optima. 