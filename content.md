The indefinite integral of a function is its anti-derivative. It represents a family of functions whose derivative is the original function. For example:

$$
\int x^2 \text{d}x = \frac{x^3}{3} + c
$$

In this notation, the symbol $\int$ lacks bounds, indicating it signifies an indefinite integral rather than a definite integral. 

You would say "the indefinite integral of $x^2$ with respect to $x$ is $\frac{x^3}{3} + c$."

The constant term $c$ represents an arbitrary constant, as the derivative of any constant is zero. This is reason why we describe the indefinite integral as a family of functions, rather than a single function, as $c$ can take any value.

# The Link to Definite Integrals

If $F(x)$ is an indefinite integral of $f(x)$, then the definite integral of $f(x)$ from $a$ to $b$ is given by:

$$
\int_a^b f(x) \text{d}x &=\left[F(x)\right]_a^b\\
& =F(b) - F(a)
$$

The square bracket notation $\left[F(x)\right]_a^b$ indicates that we evaluate the indefinite integral at the upper limit $b$ and subtract its value at the lower limit $a$.

Because the indefinite integral represents a family of functions differing by a constant, when we evaluate the definite integral, the constant cancels out. For example, the definite integral of $f(x) = x^2$ from $a$ to $b$ is:

$$
\int_a^b x^2 \text{d}x &=\left[\frac{x^3}{3} + c\right]_a^b\\
& =\frac{b^3}{3} - \frac{a^3}{3}
$$

As a result, it is common to leave out the constant term $c$ when writing indefinite integrals within the square brackets of definite integrals.