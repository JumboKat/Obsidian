While [[Local Search||local search]] algorithms like hill climbing an simulated annealing sought to improve a single solution, population-based metaheuristics seeks to evolve a **population** of them. Metaheuristics balance exploitation and exploration to help escape local optima, often through the use of randomness, memory, or adaptive mechanisms.
### Genetic Algorithms (GA)
A **genetic algorithm** uses a population of candidate solutions and evolves them through **selection**, **crossover**, and **mutation** to find the best solution. Inspired by natural selection in biology, a GA uses an explicitly defined fitness function. Some applications of such algorithms include:
- **Optimization**: logistics, scheduling problems.
- **Machine learning**: feature selection, hyperparameter tuning, evolving neural network architectures.
- **Robotics**: path planning, sensor optimization, robot designs.
#### The Loop
A GA follows this basic loop:
1. Initialize the population (collection of candidate solutions or states).
2. Compute each candidates fitness (score).
3. Select the best few candidates (elitism).
4. Combine parents (crossover).
5. Make random changes (mutation).
6. If not done, repeat from step 2.
### 0/1 Knapsack Problem
The **0/1 knapsack problem** requires maximizing total value by picking items with defined weights and values without breaching a fixed weight capacity. Each item must either be fully included (1) or excluded (0).

![[Pasted image 20261213183902.png]]
The simplest representation of a **chromosome** (state) is an array of size n, with each element representing an item with a 1 (included) or 0 (excluded).
#### Population
Population size controls how many candidates are retained simultaneously. A larger population can have more variance but also cost more evaluations per generation. Initializing a a population is also an issue. One that is entirely randomly generated will have many candidates that are infeasible. We can enforce a feasibility check, or guide initialization by only generating feasible initial candidates.
#### Fitness
Fitness is the score that tells GA how good each candidate is. Within capacity, the fitness is simply equal to the total value. What is more difficult is assigning an appropriate fitness penalty to candidates that exceed the weight limit. Generally, we want penalty to scale with the amount of excess weight. In this example, we define the fitness function as:
$$fitness=total\ value-10\times excess\ weight$$
We cannot just give overweight candidates a fitness of 0.