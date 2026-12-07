# Exercise 4.40
---

For $y=a^x$ intersect the line $y=x$, that means the function $x=a^x$ has real solution.
Do some algebra, we'll get:
$$x=a^x\implies \ln x = x\ln a \implies \frac{\ln x}{x} = a$$

Assume $f(x)=\frac{\ln x}{x}$, and we'll have:
$$f'(x)=\frac{\frac{1}{x}*x-\ln x * 1}{x^2}=\frac{1-\ln x}{x^2}$$
We know that for any positive $a$, we'll have $y=a^x>0$, so the x-value of the intersect point must be a value larger than 0.
So we know that $x^2>0$.
So we know that:
On $(0,e)$, we'll have $f'(x)>0$, $f(x)$ monotonic increasing.
On $(e,\infty)$, we'll have $f'(x)<0$, $f(x)$ monotonic decreasing.
So we know that $f(e)$ is the absolute maximum of $f(x)$.
And we know that $f(1)=0$, $f(e)=\frac{1}{e}$.
So we know that whem $a\in (0,\frac{1}{e}]$, $y=a^x$ intersect the line $y=x$.
$Q.E.D.$