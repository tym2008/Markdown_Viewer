# Exercise 4.16
---

We know that $g(x)$ is continuous on $[0,1]$ and differentiable in $(0,1)$, from the IVT, we know that there must exist a $c\in (0,1)$ such that:
$$g(c)=\frac{a}{a+b}$$
because for any positive $a,b$, we know that $\frac{a}{a+b}>0$ and $\frac{a+b}{a+b}>\frac{a}{a+b}$, that is:
$$\frac{a}{a+b}\in(0,1)$$

---

Then, focus on the original equation.
Apply the MVT separately on $(0,c)$ ang $(c,1)$:

$g(x)$ is continuous on $[0,c]$ and differentiable in $(0,c)$, so by the MVT,we know there must exists a $\xi \in (0,c)$:
$$g'(\xi) = \frac{g(c) - g(0)}{c - 0} = \frac{\frac{a}{a+b} - 0}{c} = \frac{a}{c(a+b)}$$
Due to $a > 0$,$c > 0$, $a+b > 0$, we know that  $g'(\xi) > 0$, so:
$$\frac{a}{g'(\xi)} = c(a+b)$$

Do the same thing on $(c,1)$, and we'll get:
$$\eta \in (c, 1)$$
$$g'(\eta) = \frac{g(1) - g(c)}{1 - c} = \frac{1 - \frac{a}{a+b}}{1 - c} = \frac{b}{(1 - c)(a+b)}$$
$$\frac{b}{g'(\eta)} = (1 - c)(a+b)$$

From what's shown above, we know that  $0 < \xi < c < \eta < 1$, what's more, $\xi, \eta \in (0, 1)$ and$\xi \neq \eta$. So we'll have:
$$\frac{a}{g'(\xi)} + \frac{b}{g'(\eta)} = c(a+b) + (1 - c)(a+b) = (c + 1 - c)(a+b) = a + b$$
$Q.E.D.$