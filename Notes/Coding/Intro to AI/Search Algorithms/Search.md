A **search** problem has an agent simulate possible sequences of actions to find a path to a goal state. The search selects a solution sequence in the model to be carried out by the agent in the environment.
### Problem Definition
A search problem consists of a collection of **states** called the **state space**. The agent begins in an **initial state** and tries to reach one or more **goal states** that define successful outcomes, recognized by a **goal test**. There is a set of actions available in a given state, with a **transition model** that determines the next state based on the current state and selected action, and an action cost function that shows the cost of performing a certain action a in state s to reach state s'.

A **path** is a sequence of states connected by actions. A **solution** is a path connecting the initial to the goal state. The **optimal solution** is the lowest cost among all solutions.
### 8-Puzzle
![[Pasted image 20261212165821.png]]
The 8-puzzle problem consists of a board of 9 tile spaces, 8 of which are occupied by tiles numbered 0-8, with the last being a free spot. The goal is to organize the tiles into numerical order through a series swaps between the free tile and an adjacent one. The path would be a sequence of actions (e.g. left, left, up). Only certain moves are possible at each state.

There are 9! = 362,880 arrangements possible, but only half of these are reachable from a fixed initial state. An 8-puzzle board is solvable if it has the same **inversion parity** as the goal state. An inversion is a pair of numbered tiles that are in the wrong order relative to each other, when reading the boar as a one-dimensional sequence. Since the goal state has zero inversions, its parity is even. 
### Search Tree
![[Pasted image 20261212170904.png]]
A **search tree** records possible paths from the initial state (the root node). Each node represents a state reached along a path, with edges representing actions. Different nodes can represent the same state on different paths. A node can also retain its parent, the action used to reach it, and its path cost.

![[Pasted image 20261212171029.png]]
Any state represented by a node is one that has been reached. **Expanding** a node means observing all of its successor states. A **frontier** node is one that has been reached but not expanded yet. 