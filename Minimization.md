1. `scipy.optimize.root_scalar` requires both `x0` and `x1`, contrary to what `scipy.optimize.newton` does
2. The convergence of these methods does not match what MATLAB `fzeros` achieves

- "Algorithms for Minimization without Derivatives" https://maths-people.anu.edu.au/~brent/pub/pub011.html