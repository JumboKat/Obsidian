**Adversarial Search** involves an environment where multiple agents with conflicting objectives compete. These notes examine game scenarios, such as tic-tac-toe, that can be solved completely.
### Zero-Sum Games
These games are deterministic, alternating-turn, two player games with perfect information available to both players.

![[Pasted image 20261214162540.png]]
In a zero-sum game, one player's scoring is the other player's loss. In tic-tac-toe, player X receives +1 for a win, -1 for an O win, and 0 for a draw. Player O has the opposite scoring. The game state records the information required to determine legal moves and outcomes. In tic-tac-toe, this consists of the board state and the player to move. A legal action produces a successor state and changes the active player.

The **transition function** describes the rules: $T(s,a)$ is the successor after legal action $a$. A **policy** chooses a legal action. The transition function is part of the problem definition, while a policy is part of its solution.

From an initially-empty board, a draw always happens if both players play optimally. Only a mistake by an opponent makes a win possible. A tic-tac-toe board has 9 squares each with three possible contents (X, O, or empty), which makes $3^9=19,683$ possible raw boards. Legal play reaches 5,4
