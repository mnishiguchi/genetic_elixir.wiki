## Genetic algorithm

- optimization or the search for the best
- balance between exploration and exploitation (using known info)
- crossover:
  - the process of creating new child solutions from parent solutions
- premature convergence:
  - a common pitfall
  - some solutions appear to be good enough even though better solutions exist

## Genetic algorithm structure

- Each step performs a transformation on the population that brings you closer to finding a solution
- The process is repeated until a solution is found

```
- initialize population
- evaluate population
- select parents
- create children
- mutate children
```

## Chromosomes

- represents solutions to problems

## Hyperparameters

- the parts of the algorithm you set before the algorithm starts training
- population size, mutation rate, etc
- To ensure you can change hyperparameters without too much of a headache, you need to implement a simple configuration mechanism into your framework that separates the hyperparameters from the overall structure of the algorithm.

## Elitism selection

- Because the population is sorted by the fitness, the strongest chromosomes will reproduce with
  other strong chromosomes.

## Crossover

- The goal of crossover is to exploit the strength of current solutions to find new better solutions.

## Optimization problems

- Every problem has an objective. The goal of optimization is to maximize or minimize a value.
- Sometimes, you might not know exactly what your end goal looks like, but you still need a way to know if you’re moving in the right direction.
- Fitness functions and termination criteria are two means of assessing solutions in a genetic algorithm.

## different types of optimization

- constraint satisfaction problems
  - some limitation is placed on your solutions
- Single-purpose optimization
- Multiple-purpose optimization
  - The simplest way to solve a multi-objective optimization problem is to trans- form it into a single objective
  - e.g., ROI and risk
  - weighted sum is useful e.g., `2 * roi - risk`
- Interactive optimization
  - handle and assess perceptual data
  - e.g., web design optimization, eyewitness responses
  - `fit = IO.get("Rate from 1 to 10 ")`
- No-objective optimization (feasability problems)
  - find feasible solutions without worrying about any particular objective
- Convex optimization
  - useful in computational finance
- Shape optimization
  - finding the optimal shape of a cam as an example

## Penalty functions

- A penalty function is a function applied to constraint satisfaction problems for the purpose of reducing the constraint satisfaction problem into an unconstrained problem.
- Oftentimes, it’s useful to make the penalty proportional to how much the constraint was violated.

## Termination criteria

- when to stop the algorithm
- We will almost never have all the info we need
- Three basic techniques:
  - 1. Stopping Evolution at a Fitness Threshold
    - e.g., mix fitness, max fitness, average fitness
  - 2. Stopping Evolution after N generation (generation tracking)
    - e.g., after Epoch 100
    - Sometimes we get luckey and sometime do not
  - 3. Stopping Evolution with No Improvements (temperature tracking)
    - Algorithms that are hot are making significant improvements between epochs
    - A higher cooling rate means your algorithms will terminate faster
    - e.g., `temperature = (1 - cooling_rate) * (temperature + (best_fitness - last_max_fitness))`

## schema theorem or fundamental theorem

- important because it tells you why genetic algorithms work
- Schemas: templates of genes that make up the genes of a chromosome

## Fitness functions

- you can’t generalize one fitness function to all problems
- A fitness function is a heuristic. In other words, it’s an approximation or estimate based on limited information.

## Homework

- moshikashite
  - chromosomes: basic English words
  - fitness: jaro distance
  - terminate: epoch or fitness
- https://github.com/mnishiguchi/solve_numbers_for_a_number
  -
