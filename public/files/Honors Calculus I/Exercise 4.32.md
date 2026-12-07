# Exercise 4.32

---

## $\lim_{x \to 0} \frac{f(\sin x) - f(x) - (\sin x - x)}{x^6}$

First, assume $g(t) = f(t) - t$. Since $f$ is four times continuously differentiable on an open interval containing $0$ with $f(0) = 0$, $f'(0) = 1$, $f''(0) = f'''(0) = 0$, and $f^{(4)}(0) = 24$, $g$ is also four times continuously differentiable on that interval, and we have:

$$g(0) = 0, \quad g'(0) = 0, \quad g''(0) = g'''(0) = 0, \quad g^{(4)}(0) = 24$$
And we can write the original as:
$$\lim_{x \to 0} \frac{g(\sin x) - g(x)}{x^6}$$
For $x \neq 0$ close to $0$, apply MVT to $g$ on the closed interval between $\sin x$ and $x$. There exists $c_x$ between $\sin x$ and $x$ such that:
$$g(\sin x) - g(x) = g'(c_x)(\sin x - x)$$

We can notice that $c_x \neq 0$, $c_x \to 0$ as $x \to 0$, and dividing through by $x$ gives:
$$\frac{\sin x}{x} < \frac{c_x}{x} < 1$$
Then we can rewrite the expression as:
$$\frac{g(\sin x) - g(x)}{x^6} = \frac{g'(c_x)}{c_x^3} * \left(\frac{c_x}{x}\right)^3 * \frac{\sin x - x}{x^3}$$

For the first item, apply l'Hôpital's Rule:
$$\lim_{t \to 0} \frac{g'(t)}{t^3} = \lim_{t \to 0} \frac{g''(t)}{3t^2} = \lim_{t \to 0} \frac{g'''(t)}{6t} = \lim_{t \to 0} \frac{g^{(4)}(t)}{6} = \frac{g^{(4)}(0)}{6} = \frac{24}{6} = 4$$
Since $c_x \to 0$ and $c_x \neq 0$ as $x \to 0$, we'll have:
$$\lim_{x \to 0} \frac{g'(c_x)}{c_x^3} = 4$$

For the second item, apply l'Hôpital's Rule:
$$\lim_{x \to 0} \frac{\sin x}{x} = \lim_{x \to 0} \frac{\cos x}{1} = 1$$
By the Squeeze Theorem on $\frac{\sin x}{x} < \frac{c_x}{x} < 1$, we'll have:
$$\lim_{x \to 0} \frac{c_x}{x} = 1 \implies \lim_{x \to 0} \left(\frac{c_x}{x}\right)^3 = 1$$

For the third item, apply l'Hôpital's Rule:
$$\lim_{x \to 0} \frac{\sin x - x}{x^3} = \lim_{x \to 0} \frac{\cos x - 1}{3x^2} = \lim_{x \to 0} \frac{-\sin x}{6x} = \lim_{x \to 0} \frac{-\cos x}{6} = -\frac{1}{6}$$

Multiply them together, and we'll have:
$$\lim_{x \to 0} \frac{f(\sin x) - f(x) - (\sin x - x)}{x^6} = 4 \cdot 1 \cdot \left(-\frac{1}{6}\right) = -\frac{2}{3}$$

$Q.E.D.$