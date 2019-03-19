## Notes

Please ensure that all algorithm implementations allow to pass the objective function when calling them. The base signature of the objective functions is the following:

```
double(*obj)(const double* const, size_t)
```

where the objective function `obj` takes an array of `double` arguments and the length of that array as arguments, and returns a single `double` value as the fitness value of the solution instance.

Such design will ease testing and performance measures on different types (and optimization levels) of objective functions.
