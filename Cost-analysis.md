# GWO

# Pengu

# Squirrel

# PSO

## Memory Usage

### Initialisation

All in number of floats:

- `min_vel` = 1
- `max_vel` = 1
- `current_positions` = dim * swarm size
- `local_best_position` = dim * swarm size
- `current_fitness` = swarm size
- `local_best_fitness` = swarm size
- `p_velocity` = dim * swarm size
- `global_best_fitness` = 1 (copy)
- `pso_best_fitness()` uses 1 temporary float

### Iteration

For every iteration:

- `pso_best_fitness()` uses 1 temporary float, called once per iteration

### Teardown

Solution memory allocation:

- `best_solution` = dim

### Total Memory Usage

In floats:

    4 + 3(dim * swarm) + (2 * swarm) + iter + dim

In bytes:

    16 + 12(dim * swarm) + (8 * swarm) + [4 * (iter + dim)]
