# Exercise 4.45
---

First, calculate the derivitives:
$$f'(x) = 5x^4 \sin\left(\frac{1}{x}\right) + x^5 \cos\left(\frac{1}{x}\right)\cdot\left(-\frac{1}{x^2}\right) = 5x^4 \sin\left(\frac{1}{x}\right) - x^3 \cos\left(\frac{1}{x}\right)$$
$$ f''(x) = \left[20x^3 \sin\left(\frac{1}{x}\right) - 5x^2 \cos\left(\frac{1}{x}\right)\right] - \left[3x^2 \cos\left(\frac{1}{x}\right) + x \sin\left(\frac{1}{x}\right)\right] = (20x^3 - x)\sin\left(\frac{1}{x}\right) - 8x^2 \cos\left(\frac{1}{x}\right) = x\left[(20x^2 - 1)\sin\left(\frac{1}{x}\right) - 8x \cos\left(\frac{1}{x}\right)\right] $$

Also, we know that:
$$f'(0) = \lim_{x \to 0} \frac{f(x) - f(0)}{x - 0} = \lim_{x \to 0} x^4 \sin\left(\frac{1}{x}\right) = 0$$
$$f''(0) = \lim_{x \to 0} \frac{f'(x) - f'(0)}{x - 0} = \lim_{x \to 0} \left[5x^3 \sin\left(\frac{1}{x}\right) - x^2 \cos\left(\frac{1}{x}\right)\right] = 0$$

Let $U$ be any neighborhood of $0$. Then there exists $\delta > 0$ such that $(-\delta, \delta) \subseteq U$.Consider the two sequences defined for all positive integers $n \ge 1$:
$$a_n = \frac{1}{2n\pi + \frac{\pi}{2}}, b_n = \frac{1}{2n\pi + \frac{3\pi}{2}}$$
For $x = a_n$, we have $\sin\left(\frac{1}{a_n}\right) = 1$ and $\cos\left(\frac{1}{a_n}\right) = 0$. Put it into $f''(x)$:
$$f''(a_n) = a_n(20a_n^2 - 1)$$
Since $n \ge 1$, we have $0 < a_n \le \frac{2}{5\pi}$, $20a_n^2 \le \frac{16}{5\pi^2} < 1$. Therefore, $20a_n^2 - 1 < 0$, so:
$$f''(a_n) < 0$$
For $x = b_n$, we have $\sin\left(\frac{1}{b_n}\right) = -1$ and $\cos\left(\frac{1}{b_n}\right) = 0$. Put it into $f''(x)$:
$$f''(b_n) = -b_n(20b_n^2 - 1) = b_n(1 - 20b_n^2)$$

Because $\lim_{n \to \infty} a_n = 0$ and $\lim_{n \to \infty} b_n = 0$, there exists an integer $N \ge 1$ such that for all $n \ge N$, both $a_n$ and $b_n$ lie in $(0, \delta) \subset (-\delta, \delta) \subseteq U$.
Thus, $f''$ takes both positive and negative values in every neighborhood of zero.
$Q.E.D$

---

Since $f$ is twice differentiable on $(0, \delta)$, $f$ is convex on $(0, \delta)$ if and only if $f''(x) \ge 0$ for all $x \in (0, \delta)$, and $f$ is concave on $(0, \delta)$ if and only if $f''(x) \le 0$ for all $x \in (0, \delta)$.
From part (a), for any $\delta > 0$, we can choose $n$ sufficiently large so that $a_n, b_n \in (0, \delta)$ with $f''(a_n) < 0$ and $f''(b_n) > 0$.
Since $f''$ takes both positive and negative values on $(0, \delta)$, $f$ is neither convex nor concave on any interval $(0, \delta)$ where $\delta > 0$.

---
By definition, $x = 0$ is an inflection point of $f$ if there exists $\delta > 0$ such that $f$ changes concavity at $x = 0$, meaning $f$ is convex on $(-\delta, 0)$ and concave on $(0, \delta)$, or concave on $(-\delta, 0)$ and convex on $(0, \delta)$.
From part (b), there is no $\delta > 0$ for which $f$ is either convex or concave on $(0, \delta)$.
Therefore, $x = 0$ is not an inflection point of $f$.
$Q.E.D.$