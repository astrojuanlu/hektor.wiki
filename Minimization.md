1. `scipy.optimize.root_scalar` requires both `x0` and `x1`, contrary to what `scipy.optimize.newton` does (we opened https://github.com/scipy/scipy/issues/12620) ✔️
2. Why there are so many functions in `scipy.optimize` that look equivalent? (see discussion in https://github.com/scipy/scipy/issues/5481 and https://github.com/scipy/scipy/issues/8884) ✔️
3. Some SciPy functions have no references in the documentation, like [`scipy.optimize.minimize_scalar`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.minimize_scalar.html) (https://github.com/scipy/scipy/issues/12621) ✔️
4. The convergence of these methods does not match what MATLAB `fzeros` achieves
  - "Algorithms for Minimization without Derivatives" https://maths-people.anu.edu.au/~brent/pub/pub011.html
  - "Computer Methods for Mathematical Computations" http://www.pdas.com/fmm.html