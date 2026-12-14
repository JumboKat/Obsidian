When a game tree is too big to search fully, even [[Adversarial Search#Alpha-Beta Pruning||alpha-beta pruning]] needs to limit its work. **Monte Carlo Tree Search (MCTS)** uses estimates based on several sampled continuations to help guide its search.

There are four stages for each completed simulation:
1. **Selection**: follow a path in a stored tree.
2. **Expansion**: add a new child node.
3. **Rollout**: play until the end of the simulated game.
4. **Backpropagation**: update visit counts and totals along the selected path.

MCTS is an **any-time algorithm**; it can be interrupted at any time and return its current recommendation based on the simulations completed so far. More time means more simulations, meaning more evidence for action estimates.
### Algorithm
A **heuristic** supplies an estimate; a **policy** dictates a choice of action. [[Heuristic Search#A* Search||A*]] combines path cost with an estimated remaining cost; MCTS combines estimated returns from simu