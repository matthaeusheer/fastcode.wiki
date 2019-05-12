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

### Example

For dimension size `100`, swarm size `10^6`, iteration count `1000`:

    16 + 12*10^8 + 8*10^6 + 4*1100 = 1,208,004,416 = 2^(30.17)

This is slightly more than 1GB of memory (`2^(30)` bytes). Note that memory
consumption is mostly determined by the `12(dim * swarm)` term.

