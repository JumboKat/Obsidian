A **heuristic**, or **informed search**, bases its exploration on an estimate of the remaining cost to a goal. An estimate guides which possibilities to examine, but does not replace the transition model nor confirm that a complete solution exists.

For a search node $n$ representing state $s$:
- $g(n)$ is the known cost of this path, from the initial state to current state $s$.
- $h(s)$ is the estimated least remaining cost from $s$ to a goal.
- $f(n)$ is the priority used to select a frontier entry. A search algorithm selects the node with the smallest corresponding $f$.

**Greedy best-first** search selects the path with the lowest estimated cost to the goal $h$ (f = h). **Uniform-cost** prioritizes the cheapest path so far $g$. **A\*** balances both ($f=g+h$). 
### A* Search
In A* search, the frontier is a **priority queue** `heapq`. States in the queue are evaluated by the function $f$. We pop the smallest entry as the next state. Additionally, we keep a dictionary of the cheapest paths from the initial to each state discovered so far in `best_g[state]`. When a state is expanded, any discovered states that have already been discovered *and* have a worse g than the path in the dictionary are skipped and not placed in the frontier. 

Even when a final state is found ($h=0$), it is not immediately returned; instead it is simply added to the heap. The search continues if there are states with a smaller $f$, as there is a possibility for a shorter path to be found.
### Heuristic Properties
#### Admissibility
A heuristic is **admissible** if $h$ never overestimates the true remaining cost. An overestimate can make a cheap solution look unattractive and be skipped, causing A* to return a more expensive one. Admissibility guarantees that the optimal solution is returned. In other words, the algorithm is **cost optimal**. For A* graph search, this means:
- an admissible heuristic.
- best-cost updates and reopening.
- a goal test on a current minimum-f entry.

At every goal, admissibility gives $h(G)=0$. If no solution exists, then the true remaining cost is infinite. 
#### Consistency

Let $n'$ be a child of $n$, reached by an action of cost $c$. A **consistent** heuristic satisfies the **triangle inequality** for every such step:$$h(n)\leq c+h(n')$$
This also implies admissibility, since $h=0$ at every goal. $f$ never decreases along a path, since every action adds $c$ to $g$ and $h$ can drop by at most $c$. 

Consistency guarantees that the first time A* expands a state, it has already found the cheapest path there.
### 8-Puzzle Heuristic

To construct an 8-Puzzle heuristic, we need information about a board that could estimate the number of moves remaining (every move costs 1). On a 3x3 board, a legal move changes the inversion count by 0 or ±2. 
- **Misplaced tiles** counts the number of tiles that are out of place.
- **Manhattan distance** sums up how far each tile is from its target position.
Both exclude the blank, and both are admissible and consistent. However, for every reachable state, with the blank excluded:
$$h_{misplaced}(s)\leq h_{Manhattan}(s)\leq h^*(s)$$
Misplaced tiles only tells us whether a tile is wrong, while Manhattan also tells us its distance, and is a much more informative heuristic. Thus, it outperforms misplaced tiles by a wide margin.

![[Pasted image 20261212191323.png]]

- A more informed heuristic doesn't guarantee faster runtime, nor fewer expansions, on every board.
- With $h=0$, A* devolves to uniform-cost search (only $g$ plays a factor). With unit costs (=1) it finds the same solution cost as BFS, though expansion order can differ.