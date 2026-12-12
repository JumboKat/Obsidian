A **heuristic**, or **informed search**, bases its exploration on an estimate of the remaining cost to a goal. An estimate guides which possibilities to examine, but does not replace the transition model nor confirm that a complete solution exists.

For a search node $n$ representing state $s$:
- $g(n)$ is the known cost of this path, from the initial state to current state $s$.
- $h(s)$ is the estimated least remaining cost from $s$ to a goal.
- $f(n)$ is the priority used to select a frontier entry. A search algorithm selects the node with the smallest corresponding $f$.

**Greedy best-first** search selects the path with the lowest estimated cost to the goal $h$ (f = h). **Uniform-cost** prioritizes the cheapest path so far $g$. **A\*** balances both ($f=g+h$). 
### A* Search
In A* search, the frontier is a priority queue `heapq`. 