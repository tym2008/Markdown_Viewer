# Exercise 4.28
---

## 2.$\lim_{x\to 0^+} \frac{x\ln x}{x^{sinx}-1}$
We know that:
$$\lim_{x \to 0^+} (x \ln x) = \lim_{x \to 0^+} \frac{\ln x}{1/x} = \lim_{x \to 0^+} \frac{1/x}{-1/x^2} = \lim_{x \to 0^+} (-x) = 0$$
$$\lim_{x \to 0^+} (\sin x \ln x) = \lim_{x \to 0^+} \left(\frac{\sin x}{x} \cdot x \ln x\right) = 1 \cdot 0 = 0$$
Thus, the limit is an indeterminate form of type $\frac{0}{0}$.
Then, apply the l'Hôpital's Rule:
$$\lim_{x \to 0^+} \frac{x \ln x}{x^{\sin x} - 1} = \lim_{x \to 0^+} \frac{\ln x + 1}{x^{\sin x} \left(\cos x \ln x + \frac{\sin x}{x}\right)}$$
Since $\lim_{x \to 0^+} x^{\sin x} = 1$, factor it out and divide both the numerator and denominator of the remaining fraction by $\ln x$:
$$\lim_{x \to 0^+} \frac{x \ln x}{x^{\sin x} - 1} = \left(\lim_{x \to 0^+} \frac{1}{x^{\sin x}}\right) * \lim_{x \to 0^+} \frac{1 + \frac{1}{\ln x}}{\cos x + \frac{\sin x}{x} * \frac{1}{\ln x}}  = 1 * \frac{1 + 0}{1 + 1 * 0} = 1 $$
$Q.E.D$

---
## 3.$\lim_{x \to 1} \left( \frac{1}{\ln x} - \frac{1}{x - 1} \right)$
As $x \to 1$, the expression has the indeterminate form $\infty - \infty$. 
So we can have:
$$\lim_{x \to 1} \left( \frac{1}{\ln x} - \frac{1}{x - 1} \right) = \lim_{x \to 1} \frac{x - 1 - \ln x}{(x - 1)\ln x}$$
As $x \to 1$, both the numerator $x - 1 - \ln x \to 0$ and the denominator $(x - 1)\ln x \to 0$, which is a $\frac{0}{0}$ indeterminate form.
Then, apply the l'Hôpital's Rule:
$$\lim_{x \to 1} \frac{x - 1 - \ln x}{(x - 1)\ln x} = \lim_{x \to 1} \frac{1 - \frac{1}{x}}{\ln x + \frac{x - 1}{x}} = \lim_{x \to 1} \frac{x - 1}{x \ln x + x - 1}$$
$$\lim_{x \to 1} \frac{x - 1}{x \ln x + x - 1} = \lim_{x \to 1} \frac{1}{\ln x + x \cdot \frac{1}{x} + 1} = \lim_{x \to 1} \frac{1}{\ln x + 2} = \frac{1}{0 + 2} = \frac{1}{2}$$
$Q.E.D$

---
## 4.$\lim_{x \to 0} \left( \frac{1}{x^2} - \frac{1}{x \sin x} \right)$
$$\lim_{x \to 0} \left( \frac{1}{x^2} - \frac{1}{x \sin x} \right) = \lim_{x \to 0} \frac{\sin x - x}{x^2 \sin x}$$
As $x \to 0$, both the numerator $\sin x - x \to 0$ and the denominator $x^2 \sin x \to 0$, which is a $\frac{0}{0}$ indeterminate form.
Then, apply the l'Hôpital's Rule:
$$\lim_{x \to 0} \frac{\sin x - x}{x^2 \sin x} = \lim_{x \to 0} \left( \frac{\sin x - x}{x^3} \cdot \frac{x}{\sin x} \right)$$
$$\lim_{x \to 0} \frac{\sin x - x}{x^3} = \lim_{x \to 0} \frac{\cos x - 1}{3x^2} \quad \left(\text{form } \frac{0}{0}\right) = \lim_{x \to 0} \frac{-\sin x}{6x} \quad \left(\text{form } \frac{0}{0}\right) = \lim_{x \to 0} \frac{-\cos x}{6} = -\frac{1}{6} $$
So:
$$\lim_{x \to 0} \left( \frac{1}{x^2} - \frac{1}{x \sin x} \right) = \left(-\frac{1}{6}\right) \cdot 1 = -\frac{1}{6}$$
$Q.E.D.$