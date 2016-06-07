LibOPT implements the following benchmarking functions:
<br>[1] **Sphere**: minimum at <math>f(0,0) = 0</math> with domain within [-infty,+infty].
<br>[2] **Rosenbrock's**: minimum at <math>f(1,1) = 0</math> with domain within [-infty,+infty]. 
<br>[3] **Dixon's-Price**: minimum at <math>f(x) = 0, at x_i = 2^{-/frac{2^i-2}{2^i}}</math> with domain within [-infty,+infty].
<br>[4] **Ackley's**: minimum at <math>f(x) = 0 at x_i = 0</math> with domain within [-infty,+infty].
<br>[5] **Sixth Bukin's Function**: minimum at <math>f(x) = 0 at x = (-10, 1)</math> with domain within [-infty,+infty].
<br>[6] **Cross-in-Tray Function**: minimum at <math>f(x) = -2.06261 at x = (1.3491, -1.3491), (1.3491, 1.3491), (-1.3491, 1.3491) and (-1.3491, -1.3491)</math> with domain within [-infty,+infty].

Notice the functions are implemented in **src/function.c**. Examples can be found in **examples/**.

**References**

<br>[1] Dixon, L. C. W., & Szego, G. P. (1978). The global optimization problem: an introduction. Towards global optimization, 2, 1-15.