**Adversarial Search** involves an environment where multiple agents with conflicting objectives compete. These notes examine game scenarios, such as tic-tac-toe, that can be solved completely.
### Zero-Sum Games
These games are deterministic, alternating-turn, two player games with perfect information available to both players.

![[Pasted image 20261214162540.png]]
In a zero-sum game, one player's scoring is the other player's loss. In tic-tac-toe, player X receives +1 for a win, -1 for an O win, and 0 for a draw. Player O has the opposite scoring. The game state records the information required to determine legal moves and outcomes. In tic-tac-toe, this consists of the board state and the player to move. A legal action produces a successor state and changes the active player.

The **transition function** describes the rules: $T(s,a)$ is the successor after legal action $a$. A **policy** chooses a legal action. The transition function is part of the problem definition, while a policy is part of its solution.

From an initially-empty board, a draw always happens if both players play optimally. Only a mistake by an opponent makes a win possible. A tic-tac-toe board has 9 squares each with three possible contents (X, O, or empty), which makes $3^9=19,683$ possible raw boards. Legal play (alternating players that start with X and stops as soon as someone wins or the board is full) reaches 5,478 positions and produces 255,168 complete move sequences. A sequence is different than a position since several paths can reach the same board.
![[Pasted image 20261214170015.png|485]]

### Minimax
![[Pasted image 20261214164927.png|500]]
The example above shows [[Monte Carlo Tree Search]]. Player 1 chooses A or B; Player 2 then chooses C or D. Leaf scores are from Player 1's perspective; Player 1 maximizes, while Player 2 minimizes. Player 1 wants a higher final score, while Player 2 wants a lower score since the game is zero-sum. Player 1 cannot choose the terminal leaf directly.

**Minimax** is an algorithm that assumes the opponent will make the optimal move, and chooses the best worst outcome. In the example above, Player 1 will choose A since it has a best worst-case of 3 (assuming Player 2 picks C). Picking B would mean Player 2 picks D which gives Player 1 a score of 1 rather than 3. A guarantees min(3,5) = 3; B guarantees min(2,1) = 1. It is also possible that Player 2 makes a mistake and picks D after A, allowing Player 1 to receive 5 instead. Minimax does not require the opponent to run the same algorithm. It protects against the strongest reply.
#### Example

![[Pasted image 20261214170626.png]]
To make a decision, apply minimax from the bottom up. When it is our turn, we want to select the max value (gray). When it is the opponent's turn, we need to prepare for the worst value. For instance, node d represents a choice on Player 1's turn, so it gives max(-1,3) = 3. Node b is a choice on Player 2's turn, so it evaluates to min(3,5) = 3. Eventually, a simplifies to max(3,-4) = 3, giving us the optimal path of a→b→d→i. 

Minimax guarantees no losses; it does not give an always-win guarantee. If we set the opponent to a random algorithm, the following is the resulting score:
![[Pasted image 20261214173133.png]]

If we set Player 1 to random and Player 2 as the minimax, this is what results after 1000 games:
![[Pasted image 20261214173156.png]]

Pitting minimax against minimax results in the following:
![[Pasted image 20261214173402.png]]

The guarantee avoids defeat and holds against any legal play by the opponent, but doesn't secure a particular win rate. 
### Alpha-Beta Pruning
Full search can become expensive; a full tree has approximately $O(b^d)$ nodes, with branchin factor b and depth d. **Alpha-Beta pruning** exploits the fact that an unfinished branch can already contain enough information to be ruled out. This algorithm skips work that cannot affect the ancestor's choice using alternatives found elsewhere:
#### Example
![[Pasted image 20261214174040.png|589]]
We start out with an empty tree; none of the node's scores are known. We start discovering the leaf nodes and work our way up.

![[Pasted image 20261214174150.png]]
We discover -1 and 3. Since b is a maximizing node, it computes to max(-1,3) = 3. Then, we discover the next leaf 5. Like b, c is a maximizing node, so it is *at least* 5. The ancestor node, a, is a minimizing node, meaning it will have to choose min(b, c). Since 3 is already smaller than 5, a will choose node b regardless of the value of leaf node d. Thus, we are allowed to skip it because it has no effect on its ancestor a's choice.

![[Pasted image 20261214174558.png|563]]
We move on to the next two leaf nodes and compute max(-6, -4) = -4. Now, we have enough information to determine node a. Since c is a minimizing node, it cannot choose a value greater than -4, while a is a maximizing node, and with b = 3, a chooses b. Thus, we can work out the choice without having to evaluate the right child of c and its descendants.

The root here achieved the same minimax value and optimal move, while traversing fewer nodes by skipping nodes irrelevant to ancestor choices.
#### Algorithm
- **Alpha** $\alpha$ is the best option MAX already has.
- **Beta** $\beta$ is the best option MIN already has.
- Initialize the root with $\alpha=-∞$ and $\beta=∞$ 
We carry these two numbers down the tree. At each node, look at the children one at a time.
1. Pass the current $\alpha$ and $\beta$ down to the child.
2. Get the child's value back.
3. At a MAX node, raise $\alpha$ if the value is higher. At a MIN node, lower $\beta$ if it is lower. 
4. If $\alpha \geq \beta$, skip the remaining children.
##### Walkthrough
Below is an example walkthrough of this algorithm:
![[Pasted image 20261214175737.png|608]]
We start from the root node with $\alpha=-∞$ and $\beta=∞$. We look at each of its children, one at a time, passing these numbers down starting with the left child. We repeat this process until we reach a node with no children (a leaf node). This node scores -1, so we return this score to its parent. The parent is a MAX node, so we update $\alpha = -1$. Then we explore the right child, which returns a score of 3. Since this is greater than the current alpha, we update it so that $\alpha=3$.

![[Pasted image 20261214180129.png]]
With all children evaluated, we return this node's score of 3 to its parent. The parent is a MIN node, so we set $\beta=3$. Then we start exploring the right child, passing down $\alpha=-∞$ and $\beta=3$. Its left child returns a score of 5 and we update alpha accordingly. Now, since $\alpha\geq\beta$, we can skip the remaining child node since the minimizer parent has a better (lower) option ($\beta$) than alpha. 

![[Pasted image 20261214180938.png]]
We evaluate the minimizing parent node to 3. The root node, which is a maximizing node, updates the alpha to 3. Now we traverse the right subtree from the root, passing down $\alpha=3$ and $\beta=∞$. The left child returns -4, which updates the minimizing parent's $\beta=-4$. Since alpha is greater than beta, we can skip the right child (**prune** it), since the maximizing root already has a better choice of 3.
### Minimaxing vs. Pruning
![[Pasted image 20261214181558.png]]
On tic-tac-toe, both minimax and alpha-beta pruning return the same move; the game is always a draw with optimal play by both sides. However, alpha-beta performed substantially less work than minimaxing. Changing move over can change the number of visited nodes (an optimal move can be returned earlier), but does not change the return value itself.
### Larger Games
A game tree grows exponentially with depth ($O(b^d)$), so full search becomes impractical, even with alpha-beta pruning. Instead, we set a depth limit and use it as the basis for an estimate of the whole true.

