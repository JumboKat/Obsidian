An **uninformed search** (or blind search) is a search algorithm without an additional heuristic estimate of the remaining cost to a goal. It simply uses the information in the [[Search||problem definition]], as well as actions, transition rules, goal tests, and action costs.

A **cycle** is a path that revisits the same states. Allowing cycles could result in an infinite search tree, so we prevent this by monitoring the states that have been already reached, though this incurs a memory cost.
### Breadth-First Search (BFS)
**Breadth-first search** manages the frontier nodes in a queue called the **open list**. The BFS algorithm seeks to find a path with the fewest actions. When all action costs are equal, this is the least-cost solution.

Whenever a state is reached, its children (all states that are immediately reachable by one action) are added to the frontier. BFS selects nodes in nondecreasing depth because the frontier is a FIFO queue; everything at one depth level is explored first before any in the next level. BFS only finds the least-cost solution when action costs are equal, since it focuses on minimizing the number of actions, not their price. The **reached** set contains all states discovered so far. So, any repeats added to the frontier can be ignored if they are seen in the reached set. The returned solution is a sequence of states that includes both endpoints, so its number of moves is `len(solution)-1`.

