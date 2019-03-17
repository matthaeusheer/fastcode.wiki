## Other Resources

See paper called:

> Emperor Penguin Optimizer: A bio-inspired algorithm for engineering problems.

## Confusing Points in Algorithm

- How can the spiral movement be correctly computed for higher dimension objective functions?
- Why is the heat radiation (equ. 6) computed over and over even though it contains no latent variable?
- What is meant with update heat radiation at the end of each iteration? Is the attenuation coefficient meant?
- What should the attenuation coefficient be set to? Is it constant over the entire runtime of the algorithm or does its value get updated?
- What would good step sizes be for the updates of the individual latent variable updates?
- What is the point of the `b * 1/b * ln ...` in the first exponent of equ. 18?

## Potential Optimizations

- [ ] use the same allocated memory each time for the population copy.
- [ ] do not allocate new memory each time for the temporary buffers such as spiral like movement.
- [ ] move computations out of loops such as the radiation computation that is in the innermost loop yet only needs to be computed once in the entire algorithm.
- [ ] optimize the spiral computation. There are a lot of approximations that can be done here. Make use of the testing framework to ensure numerical correctness.
- [ ] refactor some methods into macros to potentially enable the compiler to do more general optimizations.
- [ ] reduce the number of calls to `compute_common_sum`. Currently four such calls are made for each spiral update (for two dimensions). This can be reduced to a single call since the value does not change for a single "dimension pair".
- [ ] using `fmin` and `fmax` will probably be faster than using the current macros.