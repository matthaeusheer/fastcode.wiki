## Potential Optimizations

- [ ] use the same allocated memory each time for the population copy.
- [ ] do not allocate new memory each time for the temporary buffers such as spiral like movement.
- [ ] move computations out of loops such as the radiation computation that is in the innermost loop yet only needs to be computed once in the entire algorithm.
- [ ] optimize the spiral computation. There are a lot of approximations that can be done here. Make use of the testing framework to ensure numerical correctness.
- [ ] refactor some methods into macros to potentially enable the compiler to do more general optimizations.