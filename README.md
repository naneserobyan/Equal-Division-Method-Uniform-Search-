# Equal Division Method (Uniform Search)

This repository contains a Python implementation of the **Equal Division Method** (Uniform Search) for finding the minimum of a unimodal function.
## What is the Equal Division Method?

The Equal Division Method is a simple numerical technique to find **one of the minimum points** of a unimodal function `f(x)` on a given interval `[a, b]`.  

It works by dividing the interval into `n` equal parts, evaluating `f(x)` at each division point, and selecting the point with the minimum function value.

- Very simple to implement.  
- Does not require derivatives.  
- The main drawback: dividing the interval into many parts increases computation and the potential cumulative error.

## Algorithm Overview

Suppose `f(x)` is unimodal on `[a, b]` and we want to approximate a minimum point `x*` with an absolute tolerance `ε > 0`.

1. Divide `[a, b]` into `n` equal subintervals:
n = (b - a) / ε
x_k = a + k*(b - a)/n , k = 0, 1, ..., n

2. Compute `f(x_k)` for all division points.
3. Find the minimum value:
f_min = min(f(x_0), f(x_1), ..., f(x_n))
x_min = x_k corresponding to f_min

4. Maximum absolute error:
|x* - x_min| ≤ ε
