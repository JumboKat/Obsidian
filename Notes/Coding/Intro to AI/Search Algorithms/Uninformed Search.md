An **uninformed search** (or blind search) is a search algorithm without an additional heuristic estimate of the remaining cost to a goal. It simply uses the information in the [[Search||problem definition]], as well as actions, transition rules, goal tests, and action costs.

A **cycle** is a path that revisits the same states. Allowing cycles could result in an infinite search tree, so we prevent this by monitoring the states that have been already reached, though this incurs a memory cost.
### Breadth-First Search (BFS)
**Breadth-first search** manages the frontier nodes in a queue called the **open list**. The BFS algorithm seeks to find a path with the fewest actions. 