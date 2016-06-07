LibOPT implements the following benchmarking functions:
* **Sphere**: minimum at <math>f(0,0) = 0</math>. [1]
* **Rosenbrock's**: minimum at <math>f(1,1) = 0</math>. [2]
* **Dixon's-Price**: minimum at <math>f(x) = 0, at x_i = 2^{-/frac{2^i-2}{2^i}}</math>. [3]
* **Ackley's**: minimum at <math>f(x) = 0 at x_i = 0</math>. [4]
* **Sixth Bukin's Function**: minimum at <math>f(x) = 0 at x = (-10, 1)</math>. [5]
* **Cross-in-Tray Function**: minimum at <math>f(x) = -2.06261 at x = (1.3491, -1.3491), (1.3491, 1.3491), (-1.3491, 1.3491) and (-1.3491, -1.3491)</math>. [6]

Note that we are considering for all functions the domain [-infnty, +infnty]. Also, notice that the functions are implemented in **src/function.c**. Examples can be found in **examples/**.

**References**

[1] M. A. Schumer, K. Steiglitz, “Adaptive Step Size Random Search,” IEEE Transactions on Automatic Control. vol. 13, no.3, pp. 270-276, 1968.
<br>[2] H. H. Rosenbrock, “An Automatic Method for Finding the Greatest or least Value of a Function,” Computer Journal, vol. 3, no. 3, pp. 175-184, 1960.
<br>[3] L. C. W. Dixon, R. C. Price, “The Truncated Newton Method for Sparse Unconstrained Optimisation Using Automatic Differentiation,” Journal of Optimization Theory and Applications, vol. 60, no. 2, pp. 261-275, 1989.
<br>[4] Back, T. (1996). Evolutionary algorithms in theory and practice: evolution strategies, evolutionary programming, genetic algorithms. Oxford University Press on Demand.
<br>[6] S. K. Mishra, “Global Optimization By Differential Evolution and Particle Swarm Methods: Evaluation On Some Benchmark Functions,” Munich Research Papers in Economics.