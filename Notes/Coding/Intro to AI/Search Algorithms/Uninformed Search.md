An **uninformed search** (or blind search) is a search algorithm without an additional [[Heuristic Search||heuristic]] estimate of the remaining cost to a goal. It simply uses the information in the [[Search||problem definition]], as well as actions, transition rules, goal tests, and action costs.

A **cycle** is a path that revisits the same states. Allowing cycles could result in an infinite search tree, so we prevent this by monitoring the states that have been already reached, though this incurs a memory cost.
### Breadth-First Search (BFS)
**Breadth-first search** manages the frontier nodes in a queue called the **open list**. The BFS algorithm seeks to find a path with the fewest actions. When all action costs are equal, this is the least-cost solution.

![[Pasted image 20261212173310.png]]
Whenever a state is reached, its children (all states that are immediately reachable by one action) are added to the frontier. BFS selects nodes in nondecreasing depth because the frontier is a FIFO queue; everything at one depth level is explored first before any in the next level. BFS only finds the least-cost solution when action costs are equal, since it focuses on minimizing the number of actions, not their price. The **reached** set contains all states discovered so far. So, any repeats added to the frontier can be ignored if they are seen in the reached set. The returned solution is a sequence of states that includes both endpoints, so its number of moves is `len(solution)-1`.
### Depth-First Search (DFS)
![[Pasted image 20261212173252.png|433]]
**Depth-first search** uses a LIFO stack. The nodes that are discovered most recently are the searched before older ones. DFS follows a branch deeply until either a goal is found or no new successors can be added. It then pops the next most recent frontier node and continues from there.
### BFS vs DFS
In a challenging 8-puzzle problem:
- BFS found the optimal solution (25 moves), expanding 145,605 non-goal nodes in the process.
- DFS found a solution of 1,157 moves and expanded 1,187 non-goal nodes.

BFS guarantees that the optimal solution is found, but expands the frontier in all directions and thus requires much more memory. DFS, while it does not guarantee the optimal solution, maintains a smaller frontier and uses much less memory.

**Completeness** means finding a solution whenever one exists. Both BFS and DFS are complete on a finite reachable state space because each state can only be added once. In an infinite space, BFS finds a finite-depth solution with finite branching, while DFS may follow an infinite branch forever.