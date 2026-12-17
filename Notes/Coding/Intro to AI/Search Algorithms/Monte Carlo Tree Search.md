When a game tree is too big to search fully, even [[Adversarial Search#Alpha-Beta Pruning||alpha-beta pruning]] needs to limit its work. **Monte Carlo Tree Search (MCTS)** uses estimates based on several sampled continuations to help guide its search.
### Algorithm
There are four stages for each completed simulation:
1. **Selection**: follow a path in a stored tree.
2. **Expansion**: add a new child node.
3. **Rollout**: play until the end of the simulated game.
4. **Backpropagation**: update visit counts and totals along the selected path.
We repeat simulations consisting of these four stages many times. Simulations favour paths that scores high on average, so they are simulated more often. Then, we create a tree, with each node storing the number of visits (n) and total score (t). The average, t/n, estimates how good that position is.

MCTS is an **any-time algorithm**; it can be interrupted at any time and return its current recommendation based on the simulations completed so far. More time means more simulations, meaning more evidence for action estimates.
#### Selection
MCTS uses a formula called **Upper Confidence bounds applied to Trees (UCT)** to decided which move to text next during selection:
$$UCT=avg\ score+C\times \sqrt{\frac{lnN}{n}}$$
The average score is how well the move has done so far. It is multiplied by an exploration bonus, which encourages selection of moves that have not been tried as much. n is the number of visits to the move, so the more a move is tried, the smaller its bonus gets.
### Comparisons
A **heuristic** supplies an estimate; a **policy** dictates a choice of action. [[Heuristic Search#A* Search||A*]] combines path cost with an estimated remaining cost; MCTS combines estimated returns from simulations with an exploration bonus. Similar to [[Local Search#Simulated Annealing||Simulated Annealing]] and [[Population-Based Search#Genetic Algorithms (GA)||Genetic Algorithms]], MCTS balances exploration and exploitation. The mean return favours actions that currently look promising, while the exploration bonus promotes less-sampled alternatives.
### Walkthrough
![[Pasted image 20261214185747.png]]
We start out at root node $S_0$. Since this is the beginning and neither child path has been explored yet, a tie breaker is needed to decide. This example goes with $S_1$. The first time we reach a node, we sample it (test it) before expanding (adding children to the tree). A node only earns its children when the search comes back to it, which avoids storing lots of positions below moves you may never look at again.

![[Pasted image 20261214190437.png]]
This is the **rollout** step; we simulate randomly selecting actions from the selected node until a leaf node is reached (or a depth limit is reached). Then, we backpropagate, setting the selected node's score and visit count based on the simulated score (which was 20). This is the end of iteration 1.

![[Pasted image 20261214190603.png]]
Starting again from the root, we are in the selection step. $S_2$ has infinite priority since it is still unvisited. Then we expand, but we sample the leaf before adding its children.

![[Pasted image 20261214190549.png]]
Now we perform rollout, simulating until we reach a leaf node with score of 10. Backpropagation, updating $S_2$ and the root node's score and visit counts.

On iteration 3, $S_1$ has a UCB1 value of 21.67, while $S_2$ a value of 11.67. (Visit counts are equal but, $S_1$ has a higher score.) $S_1$ is selected.

![[Pasted image 20261214191019.png|370]]
We expand on it, now adding its children since it was previously visited. With both children unvisited, selection between them is decided by a tiebreaker.

![[Pasted image 20261214191117.png|397]]
Then we perform rollout and backpropagation. The leaf node score from simulation was 0, so nothing is added to the total scores along the path. Visit counts are increased by 1.

![[Pasted image 20261214191248.png|398]]
On iteration 4, $S_2$ has a higher UCB1 value and is selected. It gets expanded, and with both children of equal value, the left is selected. Rollout reaches a leaf node of value 14. Backpropagation adds this to the totals of all nodes along the path.

We have now explored many possible routes to choose a move now. The final-action rule dictates that we choose the most-visited node. In the even of a tie (such as here), we select based on the greater mean, which means choosing $a_2$.

Choosing a path for the next simulation and choosing an action to play are different decisions. Simulation uses an exploration bonus, while choosing an action uses accumulated search evidence.
### Choosing C
C has meaning relative to the scale of value returns. A larger C gives exploration bonus more influence, while a smaller C shifts the weight toward current mean returns.

Under a fixed budget, a smaller C helps when current estimates are reliable and promising actions are easy to distinguish. A larger C can help if early returns are noisy and/or alternatives need more investigation.
### Tic-Tac-Toe Implementation
The tree levels alternate between player's turns. Nodes store a score relative to the perspective of a player; an X win adds +1 to all X-to-move nodes and -1 to all O-to-move nodes. Updated statistics can change in the next selection. While the total score of a node can go beyond the range of \[-1. +1], the mean W/N remains within it. The mean estimates a signed return, not a probability of winning. 0 reflects a draw or a perfect balance in wins and losses. A drawn rollout adds a visit without contributing score.
#### Selecting C
C = $10^{-9}$
![[Pasted image 20261214203203.png]]
A smaller C makes MCTS focus on moves that already look good; the tree is more compact as individual paths are explored more deeply.

A larger C promotes exploration and spreads visits more evenly, creating a wider, shallower tree. See C = 500:
![[Pasted image 20261214203341.png]]

Neither is automatically better.
#### Simulation Count
MCTS generally performs better the more simulations are performed, achieving a higher proportion of draws (the best outcome against a perfect opponent).

![[Pasted image 20261214203656.png]]These heat maps on a board for the first move by X show how confidence in a decision grows with simulation count. Bright yellow is the most visited, while dark purple means relatively few. Brightness does not reflect probability of winning; merely relative visit rate.

Increasing the simulation count improves reliability of decisions against a random opponent. With X as the random:
![[Pasted image 20261214204839.png|469]]
![[Pasted image 20261214204846.png|469]]

With O as the random:
![[Pasted image 20261214204919.png|437]]
![[Pasted image 20261214204933.png|440]]
MCTS wins almost every game going first with a search budget of 100 simulations.

#### Minimax Values
Every first move has a minimax value of 0 for X under optimal play. This means no opening move can force a win against a perfect opponent, and that X can guarantee a draw on any of the nine openings. 

Against minimax, a higher search budget allows MCTS to achieve a draw more often, though still loses many:
![[Pasted image 20261214205111.png|478]]
![[Pasted image 20261214205124.png|477]]

![[Pasted image 20261214205138.png|473]]
![[Pasted image 20261214205149.png|471]]

A moderate simulation budget produces near-minimax-level outcomes:

![[Pasted image 20261214205314.png|491]]

Increasing simulations to 500 allows MCTS to match minimax.
#### Retaining State
Retaining search statistics lets a player reuse earlier computations instead of starting fresh after every move. An MCTS that retains memory is a **learner**. Reuse compensates for a smaller budget, and MCTS benefits even more from an increased budget:

![[Pasted image 20261214205608.png|486]]
![[Pasted image 20261214205713.png|487]]
#### Policy Network
A policy network gives MCTS a better idea of which moves to explore first. Given a board position, it outputs the selection probability of each legal move.
#### Value Network
A value network avoids long random rollouts by giving an estimate of how good a position is. Given a board position, it outputs a single number estimating X's expected return. The number is close to +1 if X is likely to win, close to -1 if O is likely to win, and close to 0 if a draw is expected.

On a leaf node, instead of a rollout, we simply call the value network on the board and return its output.
