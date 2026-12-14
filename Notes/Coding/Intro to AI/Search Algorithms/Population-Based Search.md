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
3. Select a few high-scoring candidates.
4. Combine parents (crossover).
5. Make random changes (mutation).
6. If not done, repeat from step 2.
#### 0/1 Knapsack Problem
The **0/1 knapsack problem** requires maximizing total value by picking items with defined weights and values without breaching a fixed weight capacity. Each item must either be fully included (1) or excluded (0).

![[Pasted image 20261213183902.png]]
The simplest representation of a **chromosome** (state) is an array of size n, with each element representing an item with a 1 (included) or 0 (excluded).
### Population
Population size controls how many candidates are retained simultaneously. A larger population can have more variance but also cost more evaluations per generation. On a fixed evaluation budget, this means fewer generations. A bigger population isn't always better.

Initializing a a population is also an issue. One that is entirely randomly generated will have many candidates that are infeasible. We can enforce a feasibility check, or guide initialization by only generating feasible initial candidates.
#### Fitness
Fitness is the score that tells GA how good each candidate is. Within capacity, the fitness is simply equal to the total value. What is more difficult is assigning an appropriate fitness penalty to candidates that exceed the weight limit. Generally, we want penalty to scale with the amount of excess weight. In this example, we define the fitness function as:
$$fitness=total\ value-10\times excess\ weight$$
We cannot just give overweight candidates a fitness of 0. Since many random candidates start out overweight, this could make most or all of the score 0, effectively bottlenecking the population's gene pool. Additionally, a gradual, relative penalty tells GA that being slightly over is still better than being over by a large amount. However, the fitness function alone isn't enough when returning a solution. Take the example below:
![[Pasted image 20261213185330.png]]

B scores higher than A even though it is above capacity. The penalty only guides improvement, but isn't a hard enforcement of the limit. So, in addition to fitness, a feasibility check is required to decide whether a candidate is a valid solution.
### Selection
#### Roulette Wheel Selection
![[Pasted image 20261213185944.png|440]]
**Roulette wheel selection** is stochastic selection method, where the probability of selecting an individual is proportional to its nonnegative selection score (fitness). Since penalties can give some candidates negative fitness, we use **shifted fitness** in this implementation to ensure all scores are nonnegative. 

We do this instead of simply choosing candidates with the highest score because we want to retain variation. High scores are favoured, but they can still be discarded. This selection method is simple to implement, and selection pressure naturally adjusts based on the fitness distribution of the population. This ensures that high-fitness individuals are still selected for, promoting the propagation of beneficial traits.

Disadvantages:
- Cannot use negative fitness values directly. Fitness values need to be normalized to probabilities, which incurs a computation overhead.
- Scaling can alter selection pressure: subtracting the minimum, for instance, changes relative probabilities, while adding a larger positive offset makes the distribution more uniform.
- Selection may be dominated by a few high-fitness candidates, reducing diversity early on and leading to premature convergence on suboptimal solutions.
#### Tournament Selection
An alternative to roulette wheel, **tournament selection** is a selection method that randomly selects k individuals and keeps the best one among them as a parent. Larger tournaments (larger k) exert higher selection pressure that favours high scorers more strongly, at the risk of losing diversity.

Unlike roulette wheel, winners are selected by relative ranking, so negative or zero fitness values pose no issues. We can also repeat tournaments to select an individual more than once. Making the tournament size equal to the population size means only the best fitness wins, which can greatly reduce variation.
![[Pasted image 20261213200943.png]]
### Crossover
After selection comes crossover, which means producing offspring candidates using the attributes of two parents. **Crossover rate** determines how often crossover is applied to candidates. A higher crossover (and mutation) rate can lead to more variation, but may disrupt useful combinations.
#### Single-Point Crossover
![[Pasted image 20261213190901.png|418]]
![[Pasted image 20261213191130.png|420]]
**Single-point crossover** chooses a randomly-selected crossover point. Each parent is cut into two segments along this point. Then, swap the resulting pieces of the two parents to generate two new candidates. This crossover method preserves contiguous segments, which can be useful if neighbouring genes form meaningful components.
#### Uniform Crossover
For the 0/1 knapsack problem, item ordering usually does not matter. **Uniform crossover** independently mixes genes. We apply a random binary mask (assign each element a 1 or 0) that determines which positions to exchange with the opposite parent. If the mask is 1, the genes are swapped. If it is 0, the child keeps its own parent's gene.
#### Order-1 Crossover (OX1)
In the TSP, ordinary crossover does not work, since child candidates can end up with duplicate cities. Instead, use a **circular fill order-1 crossover**. In each child, randomly select a segment from the parent to copy. Then, fill in the rest of the positions in circular order from the other parent starting from the end of the segment and wrapping around to the beginning. Skip the cities that are already in the copy.
#### Mutation
![[Pasted image 20261213191302.png|460]]
**Mutation** randomizes the elements in each candidate based on a defined mutation rate. In the 0/1 knapsack problem, each individual bit has a chance of flipping. 
#### Elitism
**Elitism** is a GA strategy that allows a few of the fittest individuals of the current generation to survive into the next generation. Roulette selection doesn't guarantee that the best candidates are chosen, so elitism helps to preserve high fitness in the population. Feasibility is also not guaranteed, so GA also keeps a separate memory of the best valid solution found so far.
#### One Seeded Run
![[Pasted image 20261213192127.png|461]]
### Representations
A candidate solution's encoding scheme (representation) affects the way the GA can work with it. For example, the knapsack problem is represented by a binary encoding, where 1 means include an item and 0 means exclude. A TSP candidate is represented by a permutation, where each element in the array corresponds to a unique city. The format enforces specific constraints. For instance, mutation in the TSP by changing one city could completely invalidate the candidate, while swapping is safe since it only changes what is already there. Therefore, choose the encoding first, then pick crossover and mutation methods that agree with it. For instance, on the TSP, GA instead uses swap or inversion as its mutation.
### Controlled Comparisons
When comparing configurations:
1. Change one setting relative to a reference configuration
2. Use the same instances, seeds and budget, unless the budget is the factor being studied.
3. Report typical results, variability, and the best result.
4. Interpret improvement *alongside* population diversity.

Diversity is useful when it helps find better solutions; high diversity alone does not mean better performance.

A single run can converge to poor candidates. An independent restart allows us to examine other initial populations, at the cost of a whole run. The **best of r runs** uses r times the budget of one run.