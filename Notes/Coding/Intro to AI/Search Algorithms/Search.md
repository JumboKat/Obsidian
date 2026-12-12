A **search** problem has an agent simulate possible sequences of actions to find a path to a goal state. The search selects a solution sequence in the model to be carried out by the agent in the environment.
### Problem Definition
A search problem consists of a collection of **states** called the **state space**. The agent begins in an **initial state** and tries to reach one or more **goal states** that define successful outcomes, recognized by a **goal test**. There is a set of actions available in a given state, with a **transition model** that determines the next state based on the current state and selected action, and an action cost function that shows the cost of performing a certain action a in state s to reach state s'.

A **path** is a sequence of states connected by actions. A **solution** is a path connecting the initial to the goal state. The **optimal solution** is the lowest cost among all solutions.
### 8-Puzzle
![[Pasted image 20261212165821.png]]