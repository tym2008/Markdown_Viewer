# Exercise 4.37

---


Suppose $f$ has a local extremum at $x_0 \in \mathbb{R}$. Since $f$ has a continuous second derivative in $\mathbb{R}$, $f$ is differentiable everywhere on $\mathbb{R}$. By Fermat's Theorem, we have:
$$f'(x_0) = 0$$
We consider two cases depending on whether $x_0 \neq 0$ or $x_0 = 0$.


Case 1: $x_0 \neq 0$
Substitute $x = x_0$ into the given equation:
$$x_0 f''(x_0) + 3x_0 f'(x_0) = 1 - e^{-x_0}$$
Since $f'(x_0) = 0$ and $x_0 \neq 0$, we can rewrite this as:
$$f''(x_0) = \frac{1 - e^{-x_0}}{x_0}$$
Now examine the sign of $f''(x_0)$:
If $x_0 > 0$, then $-x_0 < 0 \implies e^{-x_0} < 1 \implies 1 - e^{-x_0} > 0$, so $\frac{1 - e^{-x_0}}{x_0} > 0$.
If $x_0 < 0$, then $-x_0 > 0 \implies e^{-x_0} > 1 \implies 1 - e^{-x_0} < 0$, so $\frac{1 - e^{-x_0}}{x_0} > 0$.
Thus, for any $x_0 \neq 0$, we have:
$$f''(x_0) > 0$$
By the Second Derivative Test, $x_0$ must be a local minimum of $f$.

Case 2: $x_0 = 0$
For all $x \neq 0$, divide both sides of the given equation by $x$:
$$f''(x) + 3f'(x) = \frac{1 - e^{-x}}{x}$$
Since $f$ has a continuous second derivative in $\mathbb{R}$, both $f'$ and $f''$ are continuous at $x = 0$. Taking the limit as $x \to 0$ on both sides:
$$f''(0) + 3f'(0) = \lim_{x \to 0} \left( f''(x) + 3f'(x) \right) = \lim_{x \to 0} \frac{1 - e^{-x}}{x}$$
For the right-hand side, as $x \to 0$, both the numerator and the denominator approach $0$, which is a $\frac{0}{0}$ indeterminate form.
Then, apply l'Hôpital's Rule:
$$\lim_{x \to 0} \frac{1 - e^{-x}}{x} = \lim_{x \to 0} \frac{e^{-x}}{1} = e^0 = 1$$
Since $f'(0) = 0$, we obtain:
$$f''(0) = 1 > 0$$
By the Second Derivative Test, $x_0 = 0$ must also be a local minimum of $f$.

So, in both cases, $f''(x_0) > 0$, meaning any local extremum of $f$ must be a local minimum.
$Q.E.D.$