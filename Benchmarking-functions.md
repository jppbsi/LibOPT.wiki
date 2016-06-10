LibOPT implements the following benchmarking functions:
* **Sphere**: minimum at <math>f(0,0) = 0</math>.
* **Rosenbrock's**: minimum at <math>f(1,1) = 0</math>.
* **Dixon's-Price**: minimum at <math>f(x) = 0, at x_i = 2^{-/frac{2^i-2}{2^i}}</math>.
* **Ackley's**: minimum at <math>f(x) = 0 at x_i = 0</math>.
* **Sixth Bukin's Function**: minimum at <math>f(x) = 0 at x = (-10, 1)</math>.
* **Cross-in-Tray Function**: minimum at <math>f(x) = -2.06261 at x = (1.3491, -1.3491), (1.3491, 1.3491), (-1.3491, 1.3491) and (-1.3491, -1.3491)</math>.

Notice that the functions are implemented in **src/function.c** and examples can be found in **examples/**.

Also, note that we have used the following paper as reference for implementing our functions. Be aware that we have fixed all the little mistakes that could been found:

[1] Momin Jamil and Xin-She Yang, A literature survey of benchmark functions for global optimization problems, _Int.  Journal of Mathematical Modelling and Numerical Optimisation_, Vol. 4, No. 2, pp. 150–194 (2013).