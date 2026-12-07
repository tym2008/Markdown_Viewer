# Exercise 4.26
---

We can notice that it's symmetry for $a,b$. So without losing generality, we can assume $0<a<b$.
Simply assume $t=\sqrt{\frac{b}{a}}$, and then we'll have the original inequation:
$$at<\frac{at^2-a}{2lnt}<\frac{at^2+a}{2}$$
$$t<\frac{t^2-1}{2lnt}<\frac{t^2+1}{2}$$
$$1<\frac{t-\frac{1}{t}}{2lnt}<\frac{t+\frac{1}{t}}{2}$$
$$2 < \frac{t - \frac{1}{t}}{\ln t} < t + \frac{1}{t}$$
And we'll prove that $2 < \frac{t - \frac{1}{t}}{\ln t} < t + \frac{1}{t}$:

Then we assume:
$$f(x) = x - \frac{1}{x}, g(x) = \ln x$$
And we'll have:
$$0<a<b\implies t>1$$
Because  $[1, t] \subset (0, +\infty)$, we know that $f(x)$ and $g(x)$ are continuous on $[1, t]$ and differentiable on $(1,t)$. So we'll have:
$$f'(x) = 1 + \frac{1}{x^2},g'(x) = \frac{1}{x}$$
For any  $x \in (1, t)$, we'll have $g'(x) = \frac{1}{x} \neq 0$.
From Cauchy's MVT, there exists an  $c \in (1, t)$ such that:
$$\frac{f(t) - f(1)}{g(t) - g(1)} = \frac{f'(c)}{g'(c)}$$
For $f(1) = 1 - 1 = 0$ and  $g(1) = \ln 1 = 0$, we'll have:
$$\frac{t - \frac{1}{t}}{\ln t} = \frac{1 + \frac{1}{c^2}}{\frac{1}{c}} = c + \frac{1}{c}$$
And we know that $1 < c < t$, so:
$$\left(c + \frac{1}{c}\right) - 2 = \frac{c^2 - 2c + 1}{c} = \frac{(c - 1)^2}{c} > 0 \implies 2 < c + \frac{1}{c}$$
$$\left(t + \frac{1}{t}\right) - \left(c + \frac{1}{c}\right) = (t - c) + \left(\frac{1}{t} - \frac{1}{c}\right) = (t - c)\left(1 - \frac{1}{tc}\right)$$
From $t > c > 1$, so $t - c > 0$ and $tc > 1$, so $1 - \frac{1}{tc} > 0$, and that shows that:
$$c + \frac{1}{c} < t + \frac{1}{t}$$
So we get:
$$2 < \frac{t - \frac{1}{t}}{\ln t} < t + \frac{1}{t}$$
That's the inequation we want to prove.
So the original inequaion is proven.
$Q.E.D.$