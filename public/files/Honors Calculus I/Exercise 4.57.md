# Exercise 4.57
---

We have $\frac{x^2}{a^2}+\frac{y^2}{b^2}=1,0<b<a$, and the chord's length $L(x,y)=\sqrt{x^2+(y+b)^2}$
Express $x$ in:
$$x^2 = a^2\left(1 - \frac{y^2}{b^2}\right)$$
And we'll have:
$$L^2(x,y)= x^2 + (y - b)^2 = a^2\left(1 - \frac{y^2}{b^2}\right) + (y - b)^2 = -\frac{a^2 - b^2}{b^2}y^2 - 2by + (a^2 + b^2)$$
Define $f(y)=L^2(x,y)$.
Differentiate $f(y)$ with respect to $y$:
$$f'(y) = -\frac{2(a^2 - b^2)}{b^2}y - 2b$$
Setting $f'(y) = 0$ gives the unique critical point:
$$y_0 = -\frac{b^3}{a^2 - b^2}$$
Since $0 < b < a$, we have $a^2 - b^2 > 0$ and $y_0 < 0$. To check whether $y_0$ lies in $[-b, b]$, compare $y_0$ with $-b$:
$$y_0 \ge -b \iff -\frac{b^3}{a^2 - b^2} \ge -b \iff \frac{b^2}{a^2 - b^2} \le 1 \iff a^2 \ge 2b^2 \iff a \ge \sqrt{2}b$$
Thus, we split into two cases:
Case 1: $b < a \le \sqrt{2}b$
We have $y_0 \le -b$, so for all $y \in (-b, b]$, we have $y > y_0$ and:
$$f'(y) = -\frac{2(a^2 - b^2)}{b^2}(y - y_0) < 0$$
Hence $f(y)$ is strictly decreasing on $[-b, b]$ and attains its maximum at the endpoint $y = -b$:
$$f(-b) = 0^2 + (-b - b)^2 = 4b^2 \implies L_{\max} = 2b$$
The longest chord is the minor axis connecting $(0, b)$ and $(0, -b)$, with length $2b$.

Case 2: $a > \sqrt{2}b$Here $y_0 \in (-b, 0) \subset (-b, b)$. 
Since $f'(y) > 0$ on $[-b, y_0)$ and $f'(y) < 0$ on $(y_0, b]$, $f(y)$ attains its global maximum at $y = y_0$:
$$f(y_0) = -\frac{a^2 - b^2}{b^2}\left(-\frac{b^3}{a^2 - b^2}\right)^2 - 2b\left(-\frac{b^3}{a^2 - b^2}\right) + (a^2 + b^2) = \frac{b^4}{a^2 - b^2} + a^2 + b^2 = \frac{a^4}{a^2 - b^2}$$
Taking the square root gives:
$$L_{\max} = \frac{a^2}{\sqrt{a^2 - b^2}}$$
The corresponding $x$-coordinates satisfy:
$$x^2 = a^2\left(1 - \frac{b^4}{(a^2 - b^2)^2}\right) = \frac{a^4(a^2 - 2b^2)}{(a^2 - b^2)^2} \implies x = \pm \frac{a^2\sqrt{a^2 - 2b^2}}{a^2 - b^2}$$
There are two symmetric longest chords connecting $(0, b)$ to $\left(\pm \frac{a^2\sqrt{a^2 - 2b^2}}{a^2 - b^2},\, -\frac{b^3}{a^2 - b^2}\right)$, each of length $\frac{a^2}{\sqrt{a^2 - b^2}}$.
Combining both cases, the length of the longest chord passing through $(0, b)$ is:
$$L_{\max} = \begin{cases} 2b, & b < a \le \sqrt{2}b, \\ \dfrac{a^2}{\sqrt{a^2 - b^2}}, & a > \sqrt{2}b. \end{cases}$$
$Q.E.D.$