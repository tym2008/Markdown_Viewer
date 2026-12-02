# Exercise 4.22
---

We know that the original equation is equal to:
$$e^{-x}\left(1 + x + \frac{x^2}{2!} + \cdots + \frac{x^n}{n!}\right) = a$$
Then, assume $f: [0, \infty) \to R$:
$$f(x) = e^{-x}\left(1 + x + \frac{x^2}{2!} + \cdots + \frac{x^n}{n!}\right) - a$$
We have:
$$ f'(x) = -e^{-x}\left(1 + x + \frac{x^2}{2!} + \cdots + \frac{x^n}{n!}\right) + e^{-x}\left(1 + x + \cdots + \frac{x^{n-1}}{(n-1)!}\right) = -e^{-x}\frac{x^n}{n!} $$
For any $x \in (0, \infty)$, we'll have:
$$f'(x) = -e^{-x}\frac{x^n}{n!} < 0$$
So we know that $f(x)$ is strictly monotonic decreasing in $(0, \infty)$, by the IVT, we know there there is at most one solution in  $(0, \infty)$ .
What's more, we have:
$f(0) = e^0 \cdot 1 - a = 1 - a>0$ because $0 < a < 1$
Then, apply L'Hôpital's Rule to find the limit:
$$\lim_{x \to +\infty} f(x) = \lim_{x \to +\infty} \frac{1 + x + \frac{x^2}{2!} + \cdots + \frac{x^n}{n!}}{e^x} - a = 0 - a = -a<0$$
We know there there must exist an $M$ usch that $f(M) < 0$.
By the IVT, we know there must exist an $c\in(0,M)$ such that:
$$f(c) = 0$$

Therefore, we've proven the original equation has only one solution in the interval $(0,\infty)$
$Q.E.D.$
