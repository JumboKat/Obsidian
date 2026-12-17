Some problems only care about the goal state rather than the path to reach it. **Local search** prioritizes the goal over the path. It optimizes memory, keeping only the current candidate without maintaining a frontier.
### Hill Climbing
![[Pasted image 20261212192331.png]]
**Hill climbing** is a local search algorithm that simply moves toward the best neighbour (higher or lower than the current) and returns the current state when nothing is better. It can get stuck at local maxima/minima and plateaus. At a plateau, the algorithm may bounce around equal-value neighbours forever, so we need a limit on the number of sideways moves. Restarting from a new state can also help avoid getting stuck. These improve the model's performance, but are not perfect solutions. To escape local optima, the algorithm needs to sometimes explore worse states to find better ones, which is what [[Local Search#Simulated Annealing||simulated annealing]] does. 
### 8-Queens Problem
![[Pasted image 20261212191853.png]]
The **8-Queens problem** involves placing eight queens on a 8x8 chessboard in a way where no two queens threaten each other (no two queens share the same row, column, or diagonal). There are 92 solutions for an 8x8 board, or 12 excluding rotations and reflections.
### Simulated Annealing
For minimization, **simulated annealing** accepts improvements and sometimes allows uphill moves in order to escape local optima. It is inspired by annealing in metallurgy, with a **temperature** parameter that starts out hot and is cooled overtime in a controlled manner, before settling into lower-energy configurations as temperature falls.
#### Minimization Algorithm
Pick a random neighbour. Take $\Delta E=$ new cost - current cost.
- If ΔE ≤ 0, accept the candidate.
- Otherwise, accept it with probability $e^{\frac{-\Delta E}{T}}$
A high temperature T allows for exploration by accepting many bad moves. **Exploration** means trying alternatives that may lead to different regions of the search space.

A low T is greedy, mostly only accepting better moves (exploitation). **Exploitation** means using the the available objective values to favour improvements (use what we know works). We keep the best solution, since there is a possibility of a higher cost after accepting a move. 

On an infinite search, the probability of finding the global optimum approaches 1. On a finite budget, optimality is never guaranteed.
### Traveling Salesman Problem (TSP)
The **Traveling Salesman Problem (TSP)** is a classic optimization problem that seeks the shortest possible route for a salesman to visit a set of cities, returning to the origin city only after having visited each city exactly once. As the number of cities increases, the number of possible tours (route combinations) explodes, making finding the optimal path a challenge.

![[Pasted image 20261213174908.png|380]]
A tour can be represented by an array of the cities' indices, with the order of the array giving the sequence of city visits; it is implied that we return to the first city at the end. We fix city 0 as the initial to remove rotational duplicates (rotating the tour doesn't change the sequence)
#### Neighbouring Solutions
From a current solution, we can create a **neighbouring solution** by making a single, small change. There are two ways to do this: swapping two cities, and reversing a segment. Both moves preserve feasibility (produce valid tours).
##### Swap
A swap exchanges the positions of two different cities in a tour. This changes at most four tour edges (three if the two swapped cities are adjacent, as they share an edge). 
##### Inversion
Inversion means selecting an inclusive segment of cities between two positions and reversing the order of all cities within the selected range. The internal edges are reversed but the relative order is preserved, so the cost is unchanged. Only the two edges at the edges of the segment change the total cost. 
### Choosing Search Settings
Search settings consist of neighbourhood, temperature rule, and evaluation budget. Compare the settings of multiple seeds on the same budget to find the best one.
#### Initial Temperature
When picking an initial temperature $T_0$, we first must know the size of positive cost changes $\Delta E$, as T only works relative to them.

To find the size of positive cost changes:
1. Start from an initial tour and propose many random moves without taking them.
2. Sample the moves with positive cost changes.
3. calibrate $T_0$ so that their average acceptance probability hits a target, such as 60%.
#### Geometric Cooling 
After each move, we reduce the temperature by multiplying it by a factor $\alpha$. A smaller $\alpha$ means faster cooling, while a larger $\alpha$ means slower cooling. The factor should be chosen in relation to the number of attempted moves.
