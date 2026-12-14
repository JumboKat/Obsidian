When a game tree is too big to search fully, even [[Adversarial Search#Alpha-Beta Pruning||alpha-beta pruning]] needs to limit its work. **Monte Carlo Tree Search (MCTS)** uses estimates based on several sampled continuations to help guide its search.

There are four stages for each completed simulation:
1. **Selection**: follow a path in a stored tree.
2. **Expansion**: add a new child node.
3. **Rollout**: play until the end of the simulated game.
4. **Backpropagation**: update visit counts and totals along the selected path.
We repeat simulations consisting of these four stages many times. Simulations favour paths that scores high on average, so they are simulated more often. Then, we create a tree, with each node storing the number of visits (n) and total score (t). The average, t/n, estimates how good that position is.

MCTS is an **any-time algorithm**; it can be interrupted at any time and return its current recommendation based on the simulations completed so far. More time means more simulations, meaning more evidence for action estimates.
### Comparisons
A **heuristic** supplies an estimate; a **policy** dictates a choice of action. [[Heuristic Search#A* Search||A*]] combines path cost with an estimated remaining cost; MCTS combines estimated returns from simulations with an exploration bonus. Similar to [[Local Search#Simulated Annealing||Simulated Annealing]] and [[Population-Based Search#Genetic Algorithms (GA)||Genetic Algorithms]], MCTS balances exploration and exploitation. The mean return favours actions that currently look promising, while the exploration bonus promotes less-sampled alternatives.
### Walkthrough
