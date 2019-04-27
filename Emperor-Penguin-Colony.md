
## Other Resources

See papers called:

> Emperor Penguin Optimizer: A bio-inspired algorithm for engineering problems.

> The Spiral Optimization Algorithm: Convergence Conditions and Settings.

This algorithm is based on both papers cited above, but differs in several
points. This page serves as our knowledge base about the behaviour of the
algorithm.

## General Behaviour

> Note that when referring to the "fitter" penguin (or the one with the higher
> fitness) on this page, we are not talking about absolute fitness values, but
> rather the penguin which represents the better solution. This actually
> coincides with the penguin with the lower fitness value in minimisation
> problems.

Henceforth, when writing EPC, we are actually referring to our special
implementation of it, not the official implementation of the EPC from the paper
cited above.

The EPC algorithm runs in several stages:

1. Initialisation
2. Iteration
   1. penguin comparison
   2. penguin partial position computation
   3. penguin position update
   4. fitness update
   5. hyperparameter update
3. Teardown

### Initialisation

When launching the algorithm, some variables are passed to the algorihtm such as
the solution bounds, the solution dimension, the size of the population, and the
maximal number of iterations to run.

During initialisation, a population of penguins is scattered across the solution
space based on the size and bound information provided to the algorithm. Once
these random penguins are placed in the solution space, their fitness is
computed.

> Note that due to optimisation steps, there might be slightly more happening in
> the code during initialisation, but conceptually, this is it.

### Iteration

Note that we do not check for a convergence condition, therefore the algorithm
will always run to the maximal iteration provided to the algorithm.

For each iteration, the following occurs:

1. Initialise a temporary position update array.
2. For every pair of penguins in the population:
   1. For the fitter penguin of the pair, compute its attractiveness with
      respect to the less fit one.
   2. For the less fit penguin, use the attractiveness computed above to compute
      its spiral position update.
   3. Store the position update in the temporary update array.
3. For all penguins in the population:
   1. Compute the average position update from all the changes recorded for this
      penguin in the temporary array.
   2. Update the fitness of the penguin based on the new position.
4. Update the hyperparameters.

#### Attractiveness

The attractiveness between penguins is computed based on the distance between
the penguins in the solution space, and the penguin's heat-radiation. The
heat-radiation is computed based on their body sizes and temperature. This is
constant throughout the algorithm and can be precomputed. This is not the case
in the current implementation but is subject to change. Regarding distance, the
further apart the penguins are in the solution space, the less attracted they
are to each other. In this implementation, Euclidean distance is used as the
distance metric.

#### Position Update

> Note that the fittest penguin's position will never be updated since no
> penguin can attract him towards a better solution.

In order to compute the spiral position update, inspiration is taken from the
SPO algorithm described in the paper cited at the top of this page.

The spiral movement is determined by several factors:

- the spiral rotation matrix,
- the step rate.

The spiral rotation matrix is the matrix determining the form of spiral. Its
centre is the fitter penguin and is itself determined by:

- its centre,
- its rotation rate,
- its composition from basic rotations.

The composition from basic rotations determines the shape of the spiral. This
results in a single matrix `R(theta)` that represents the spiral. Please have a
look just below equation 1 in SPO paper to have an idea on how to generate such
a matrix.

The centre is determined by the fitter penguin.

The rotation rate determines how fast the spiral rotates around the centre. This
is an interesting hyperparameter since it determines how fast the spiral
converges to the centre.

Once such a matrix is determined, the spiral movement can be computed. The
problem here is that in EPC, the spiral movement should be done relative to
attractiveness. This can be tuned using the step rate. The step rate determines
how far along the spiral the less fit penguin will move. This should be very low
for low attractiveness, hence generating a small movement, and higher for strong
attractiveness, hence generating a larger movement.

Note that during the exploration phase, having a high rotation rate can be
beneficial, as it does not lead to strong convergence. However, during
exploitation, the rotation rate should definitely not be too large, as it can
lead to too slow convergence.

Finally, note that SPO modifies the values of the step sizes also relative to
the iteration. This might be useful since once the convergence is reached, the
spirals are very condensed around the optimum, and large step rates can lead to
several rotations around the optimum (which is probably not desired).

Once the spiral movement update is fully computed, the EPC also adds a mutation
element to the update to improve exploration of the solution space. This
mutation takes the form a noise in the position update, and its magnitude
decreases with iterations.


#### Hyperparameters

The EPC algorithm has many hyperparameters that can be fine tuned. These
contribute to the convergence speed and distance towards optima, but also
mutation magnitudes and spiralling behaviour. More concretely:

- The general step and rotation rate of the spiral movement can be set. This
  determines the general "shape" of the spiral function used to update the
  positions of the penguins.
- The attractiveness coefficient allows to reduce attractiveness of penguins
  with iterations. This is useful to artificially reduce the step rate of the
  spiral to provide smaller, more precise position updates once clusters of
  penguins will have formed. Conceptually, this is nearly equivalent to
  increasing the distance between all penguins by a linear factor, in order to
  make absolute differences more noticeable. (increases with iterations)
- The heat radiation coefficient is used for the same purpose as the
  attractiveness coefficient. However, it contributes to smaller movement as
  opposed to more precise movements for the attractiveness coefficient. This is
  conceptually done by simply reducing the overall heat radiation of penguins,
  and therefore reducing their pairwise attractiveness. (decreases with
  iterations.)
- The mutation coefficient is used to initially provide exploration capabilities
  to penguins. However, as exploitation should increase with iterations, the
  magnitude of the mutation should decrease. This is the purpose of the mutation
  coefficient (decreases with iterations).


### Teardown

The teardown is mostly important on code level. Conceptually, it can be seen as
simply choosing the penguin with the best fitness as the optimal solution. On
the code level, this also includes freeing all temporary buffers used by the
algorithm to avoid memory leaks and performing other clean up operations.

## Open Questions

- How often should the rotation matrix be randomly generated?
- Does it make sense to adapt the rotation rate based on iteration or does a
  well tuned value work better (just as well)?
- How careful do we have to be with variable step sizes based on iteration,
  since towards the end of the algorithm, attractiveness will be very high (all
  penguins are close to the optimum) and this might lead to very large increases
  in relative step size based on attractiveness. How do those two measures play
  together?