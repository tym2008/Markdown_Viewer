# Exercise 4.12
---
#### 3.$\frac{b-a}{b} < \ln \frac{b}{a} < \frac{b-a}{a}$ for $0<a<b$

Simply assume $f(x)=\ln x$, and we know that $f(x)$ is continuous at $[a,b]$ and differentiable at $(a,b)$ because $0<a<b$
From the MVT, we know that there exists a $\xi \in (a,b)$:
$$f'(\xi) = \frac{f(b) - f(a)}{b - a}$$
That is:
$$\frac{1}{\xi} = \frac{\ln b - \ln a}{b - a} = \frac{\ln\frac{b}{a}}{b - a}$$
We know that $0 < a < \xi < b$, so it's obvious that (Take reciprocal on them):
$$\frac{1}{b} < \frac{1}{\xi} < \frac{1}{a}$$
Also,  $b - a > 0$, so multiply $b-a$ on them:
$$\frac{b-a}{b} < \ln\frac{b}{a} < \frac{b-a}{a}$$
And we get the original inequality proven.
$Q.E.D.$

---

#### 4.$pa^{p-1}(b-a)< b^p-a^p<pb^{p-1}(b-a)$ for $0<a<b and p>1$

Same as 3, assume $f(x)=x^p$, and we'll have $f'(x)=px^{p-1}$.
And we also know that $f(x)$ is continuous at $[a,b]$ and differentiable at $(a,b)$ because $0<a<b$ and $p>1$
From the MVT, we know that there exists a $\xi \in (a,b)$:
$$f'(\xi) = \frac{f(b) - f(a)}{b - a}$$
That is:
$$p\xi^{p-1}=\frac{b^p-a^p}{b-a}$$
We know that $\xi \in (a,b)$,so we have $a<\xi<b$. We also have $f'(x)>0$ on $(a,b)$, so:
$$pa^{p-1}<p\xi^{p-1}<pb^{p-1}$$
$$pa^{p-1}<\frac{b^p-a^p}{b-a}<pb^{p-1}$$
Multiply $b-a$,and we'll have:
$pa^{p-1}(b-a)< b^p-a^p<pb^{p-1}(b-a)$
So the original inequality is proven.
$Q.E.D.$