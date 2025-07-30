# Newton's Method

## Definition
Newton's Method (Newton-Raphson) is an iterative root-finding and optimization method using the first and second derivatives of the function.

## Formula
x_new = x_old - f'(x_old)/f''(x_old)

## Pros
- Very fast (quadratic convergence).
- Works well near the solution.

## Cons
- Requires second derivative.
- Can diverge if starting point is poor.

## MATLAB File
`/GradientBased/newton_method.m`
