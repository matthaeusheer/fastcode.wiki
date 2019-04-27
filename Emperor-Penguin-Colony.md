## Other Resources

See papers called:

> Emperor Penguin Optimizer: A bio-inspired algorithm for engineering problems.

> The Spiral Optimization Algorithm: Convergence Conditions and Settings.

This algorithm is based on both papers cited above, but differs in several
points. This page serves as our knowledge base about the behaviour of the
algorithm.

## General Behaviour

Henceforth, when writing EPC, we are actually referring to our special
implementation of it, not the official implementation of the EPC from the paper
cited above.

The EPC algorithm runs in several stages:

1. Initialisation
2. Iteration
   a. penguin comparison
   b. penguin partial position computation
   c. penguin position update
   d. fitness update
   e. hyperparameter update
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

Initially all penguins are randomly scattered in the solution space. Once this
is done, each penguin determines its heat radiation. This is directly dependent
on the penguins fitness. Then for each penguin pair:

1. Compute their relative attractiveness. This is determined by the fitter
   penguin's heat radiation and the distance between the penguins.
2. Based on the relative attractiveness, the less fit penguin spirals towards
   the fitter one.

> Note: this means that the fittest penguin will not move. This is very nice as
> it makes the EPC behaviour very similar to SPO behaviour, which is better
> understood.

The spiral movement is determined by several factors:

- the spiral rotation matrix,
- the step rate.

The spiral rotation matrix is the matrix determining the form of spiral. Its
centre is the fitter penguin and is itself determined by:

- its centre,
- its rotation rate,
- its composition from basic rotations.

The composition from basic rotations determines the shape of the spiral. This
results in a single matrix R(theta) that represents the spiral. Please have a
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

## Open Questions

- How often should the rotation matrix be randomly generated?
- Does it make sense to adapt the rotation rate based on iteration or does a
  well tuned value work better (just as well)?
- How careful do we have to be with variable step sizes based on iteration,
  since towards the end of the algorithm, attractiveness will be very high (all
  penguins are close to the optimum) and this might lead to very large increases
  in relative step size based on attractiveness. How do those two measures play
  together?
- How the heat radiation be properly clamped to ensure to be raising/falling
  based on fitness for a generic fitness function.