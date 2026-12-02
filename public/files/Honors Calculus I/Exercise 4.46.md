# Exercise 4.46
---

First, we prove the Jensen Inequality:

We prove it by mathmetical induction.
First, we prove the base case:
When $n=1$, we have $\lambda_1=1$, $f(x_1) \le f(x_1)$ which is obviously true.
When $n=2%, we have $\lambda_1 + \lambda_2 = 1$, $\lambda_2 = 1 - \lambda_1$, whichi is the same as the definition of convex functions.

Then, we prove the induction.
Assume that when $n=k$, the jensen inequality exists, that is:
For any $x_1,x_2,\cdots,x_k \in I$ and $\sum^{k}_{i=1}\lambda_i=1$, we have:
$$f(\sum_{i=1}^k \lambda_i x_i) \leq \sum_{i=1}^k \lambda_i f(x_i)$$
Then, we prove that when $n=k+1$, the jensen inequality holds.

Let $x_1, \cdots, x_{k+1} \in I$ and $\lambda_1, \cdots, \lambda_{k+1} \in [0, 1]$ with $\sum_{i=1}^{k+1} \lambda_i = 1$. We consider two cases depending on whether $\lambda_{k+1} = 1$ or $\lambda_{k+1} < 1$.
Case 1: $\lambda_{k+1} = 1$
Since $\lambda_i \ge 0$ for all $i$ and $\sum_{i=1}^{k+1} \lambda_i = 1$, we must have $\lambda_1 = \lambda_2 = \dots = \lambda_k = 0$. Therefore:
$$f(\sum_{i=1}^{k+1} \lambda_i x_i) = f(x_{k+1}) = \sum_{i=1}^{k+1} \lambda_i f(x_i)$$
so the inequality holds.

Case 2: $0 \le \lambda_{k+1} < 1$
Then $1 - \lambda_{k+1} > 0$ and $\sum_{i=1}^k \lambda_i = 1 - \lambda_{k+1}$. 
Define the weights:
$$\mu_i = \frac{\lambda_i}{1 - \lambda_{k+1}}, \quad i = 1, 2, \dots, k$$
Clearly $\mu_i \ge 0$ for each $i$, and:
$$\sum_{i=1}^k \mu_i = \frac{\sum_{i=1}^k \lambda_i}{1 - \lambda_{k+1}} = \frac{1 - \lambda_{k+1}}{1 - \lambda_{k+1}} = 1$$
which also ensures $\mu_i \in [0, 1]$. 
Let $y = \sum_{i=1}^k \mu_i x_i$. 
Since $I$ is an interval and $\min_{1 \leq i \leq k} x_i \leq y \leq \max_{1 \le i \le k} x_i$, we have $y \in I$.
We can now rewrite the argument of $f$ as a two-term convex combination:
$$\sum_{i=1}^{k+1} \lambda_i x_i = (1 - \lambda_{k+1})\sum_{i=1}^k \frac{\lambda_i}{1 - \lambda_{k+1}}x_i + \lambda_{k+1} x_{k+1} = (1 - \lambda_{k+1})y + \lambda_{k+1} x_{k+1}$$
Applying the definition of convexity ($n = 2$) with weights $1 - \lambda_{k+1}$ and $\lambda_{k+1}$:
$$f(\sum_{i=1}^{k+1} \lambda_i x_i) = f\big((1 - \lambda_{k+1})y + \lambda_{k+1} x_{k+1}\big) \le (1 - \lambda_{k+1})f(y) + \lambda_{k+1}f(x_{k+1})$$
Next, applying the inductive hypothesis to $f(y) = f\left(\sum_{i=1}^k \mu_i x_i\right)$ and using the fact that $1 - \lambda_{k+1} > 0$:
$$f(\sum_{i=1}^{k+1} \lambda_i x_i) \le (1 - \lambda_{k+1})\sum_{i=1}^k \frac{\lambda_i}{1 - \lambda_{k+1}}f(x_i) + \lambda_{k+1}f(x_{k+1}) = \sum_{i=1}^{k+1} \lambda_i f(x_i)$$
Thus, in both cases, the inequality holds for $n = k + 1$. By the Principle of Mathematical Induction, Jensen's inequality holds for all integers $n \geq 1$.

Then, prove jensen inequality for concave functions.
Simply multiply a $-1$ on both sides, then prove it as the convex functions.
So we can show that the jensen inequality holds for concave functions.

---

## 2.$\frac{x_1 \ln x_1 + \cdots + x_n \ln x_n}{x_1 + \cdots + x_n} \le \ln \frac{x_1^2 + \cdots + x_n^2}{x_1 + \cdots + x_n}$

We can notice that we have $\ln$ on both sides, so we can simply assume that as $f(x)$, and we'll have:
$$f'(x) = \frac{1}{x}, f''(x) = -\frac{1}{x^2} < 0 \quad (\forall\, x > 0)$$
That shows that $f(x)$ is a concave function.
Then, we have to figure out $\lambda$, assume:
$$\lambda_i = \frac{x_i}{x_1 + \cdots + x_n}, i = 1, 2, \dots, n$$
We have  $x_i > 0$, so it's obvious taht $0 < \lambda_i \le 1$ and $\sum_{i=1}^n \lambda_i = 1$
Apply the Jensen Inequality to $f(x)$:
$$\sum_{i=1}^n \lambda_i f(x_i) \le f(\sum_{i=1}^n \lambda_i x_i)$$
Then we'll get:
$$\sum_{i=1}^n \frac{x_i}{x_1 + \cdots + x_n}\ln x_i \le \ln(\sum_{i=1}^n \frac{x_i}{x_1 + \cdots + x_n} \cdot x_i)$$
$$\frac{x_1 \ln x_1 + \cdots + x_n \ln x_n}{x_1 + \cdots + x_n} \le \ln \frac{x_1^2 + \cdots + x_n^2}{x_1 + \cdots + x_n}$$
$Q.E.D.$

---

## 4.$(x_1^p + x_2^p + \cdots + x_n^p)^{\frac{1}{p}} \le (x_1^q + x_2^q + \cdots + x_n^q)^{\frac{1}{q}}$

Let $r = \frac{p}{q}$. Since $p > q > 0$, we have $r > 1$. Consider the function $f(t) = t^r = t^{\frac{p}{q}}$ on $[0, \infty)$.
Clearly, $f$ is continuous on $[0, \infty)$ with $f(0) = 0$. For all $t > 0$, differentiating twice gives:


$$f'(t) = r t^{r-1}, \qquad f''(t) = r(r - 1)t^{r-2}$$


Since $r > 1$, we have $f''(t) > 0$ for all $t > 0$. Together with continuity at $t = 0$, this implies that $f$ is convex on $[0, \infty)$.

Now let $a_i = x_i^q > 0$ for $i = 1, 2, \dots, n$, and let $S = \sum_{i=1}^n a_i > 0$. Define the weights:


$$\lambda_i = \frac{a_i}{S}, \qquad i = 1, 2, \dots, n$$


Then $0 < \lambda_i \le 1$ for all $i$ and $\sum_{i=1}^n \lambda_i = 1$.

For each $i \in \{1, 2, \dots, n\}$, we can express $a_i$ as a convex combination of $S$ and $0$:


$$a_i = \lambda_i S + (1 - \lambda_i) \cdot 0$$


Applying Jensen's inequality (for $n = 2$) to the convex function $f$:


$$f(a_i) = f\big(\lambda_i S + (1 - \lambda_i) \cdot 0\big) \le \lambda_i f(S) + (1 - \lambda_i)f(0) = \lambda_i S^{\frac{p}{q}}$$


Summing this inequality over $i = 1, 2, \dots, n$:


$$\sum_{i=1}^n a_i^{\frac{p}{q}} \le \left(\sum_{i=1}^n \lambda_i\right) S^{\frac{p}{q}} = S^{\frac{p}{q}} = \left(\sum_{i=1}^n a_i\right)^{\frac{p}{q}}$$


Put back $a_i = x_i^q$, we have:


$$x_1^p + x_2^p + \cdots + x_n^p \le (x_1^q + x_2^q + \cdots + x_n^q)^{\frac{p}{q}}$$


Since $\frac{1}{p} > 0$, the function $y=u^{\frac{1}{p}}$ is strictly increasing on $(0, \infty)$. Apply both sides to the power $\frac{1}{p}$ yields:


$$(x_1^p + x_2^p + \cdots + x_n^p)^{\frac{1}{p}} \le (x_1^q + x_2^q + \cdots + x_n^q)^{\frac{1}{q}}$$


$Q.E.D.$