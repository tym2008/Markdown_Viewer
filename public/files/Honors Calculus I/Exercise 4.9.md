# Exercise 4.9
---
First, find the maximum possible value for $f(4)$.
We know that $f$ is differentiable on $R$, with $f(1) = 2$ and $f'(x) \leq 3$ for all $x \in R$.
By MVT on $[1, 4]$, there exists $c \in (1, 4)$:
$$f'(c) = \frac{f(4) - f(1)}{4 - 1} = \frac{f(4) - 2}{3}$$
Since $f'(c) \leq 3$, we have:
$$\frac{f(4) - 2}{3} \leq 3$$
$$f(4) - 2 \leq 9$$
$$f(4) \leq 11$$
If we take $f(x) = 3x - 1$, then $f(1) = 2$, $f'(x) = 3 \leq 3$, and $f(4) = 11$.
So the maximum possible value for $f(4)$ is $11$.

Then, check the minimum possible value for $f(4)$.
For this, we can simply assume $f(x) = k(x - 1) + 2$, when $k \leq 3$.
We know that $f(1) = 2$ and $f'(x) = k \leq 3$, and we have:
$$f(4) = 3k + 2$$
As $k \to -\infty$, we get $f(4) \to -\infty$.
So $f(4)$ can be infinitly small (taking any value in $(-\infty, 11]$), which means there is no minimum possible value for $f(4)$.

Then, consider what occurs when the extreme value is attained
Only the maximum $f(4) = 11$ can be attained.
We can define $g(x) = f(x) - (3x - 1)$.
Since $f'(x) \leq 3$, we have:
$$g'(x) = f'(x) - 3 \leq 0$$
So $g(x)$ is non-increasing on $R$.
We also know that $g(1) = f(1) - 2 = 0$ and $g(4) = f(4) - 11 = 0$.
For any $x \in [1, 4]$, we have:
$$0 = g(4) \leq g(x) \leq g(1) = 0$$
That is equivalent to:
$$g(x) = 0$$
$$f(x) = 3x - 1$$

Thus, when $f(4) = 11$ is attained, $f(x)$ must be linear as $f(x) = 3x - 1$ and $f'(x) = 3$ for all $x \in [1, 4]$.

## What can be said about $f(-4)$?

By MVT on $[-4, 1]$, there exists $\xi \in (-4, 1)$:
$$f'(\xi) = \frac{f(1) - f(-4)}{1 - (-4)} = \frac{2 - f(-4)}{5}$$
Since $f'(\xi) \leq 3$, we have:
$$\frac{2 - f(-4)}{5} \leq 3$$
$$2 - f(-4) \leq 15$$
$$f(-4) \geq -13$$

When $f(x) = 3x - 1$, we get $f(-4) = -13$.
So the minimum possible value for $f(-4)$ is $-13$.

Using $f(x) = k(x - 1) + 2$ with $k \leq 3$, we have:
$$f(-4) = 2 - 5k$$
As $k \to -\infty$, we get $f(-4) \to +\infty$.
So $f(-4)$ has no maximum possible value and can take any value in $[-13, +\infty)$.
Similarly, when the minimum $f(-4) = -13$ is attained, $f(x) = 3x - 1$ and $f'(x) = 3$ must hold for all $x \in [-4, 1]$.
$Q.E.D.$