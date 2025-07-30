# Golden Section Search

## Definition
The Golden Section Search is a **one-dimensional search method** for finding the minimum (or maximum) of a unimodal function without requiring derivatives.

## Key Idea
It uses the golden ratio (`φ ≈ 1.618`) to divide the search interval into sections, reducing the range of uncertainty at each step.

## Steps
1. Choose initial interval `[a, b]` and tolerance.
2. Compute two interior points using golden ratio.
3. Evaluate the function at these points.
4. Discard the interval that cannot contain the minimum.
5. Repeat until interval length < tolerance.

## Advantages
- Does not require derivatives.
- Guaranteed convergence for unimodal functions.

## MATLAB Implementation
See: `/OneDimensional/golden_section.m`
