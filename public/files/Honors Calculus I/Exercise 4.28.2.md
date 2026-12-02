# Exercise 4.28 8/9/11
---

## 8.$\lim_{x \to 0} \left[ \frac{1}{\ln(x + \sqrt{1+x^2})} - \frac{1}{\ln(1+x)} \right]$

As $x \to 0$, the expression has the indeterminate form $\infty - \infty$.

So we can rewrite the limit as:
$$\lim_{x \to 0} \left[ \frac{1}{\ln(x + \sqrt{1+x^2})} - \frac{1}{\ln(1+x)} \right] = \lim_{x \to 0} \frac{\ln(1+x) - \ln(x + \sqrt{1+x^2})}{\ln(x + \sqrt{1+x^2})\ln(1+x)}$$

$$= \lim_{x \to 0} \left( \frac{\ln(1+x) - \ln(x + \sqrt{1+x^2})}{x^2} \cdot \frac{x}{\ln(x + \sqrt{1+x^2})} \cdot \frac{x}{\ln(1+x)} \right)$$

For the first factor, as $x \to 0$, both the numerator and the denominator approach $0$, which is a $\frac{0}{0}$ indeterminate form.
Then, apply the l'Hôpital's Rule:


$$\lim_{x \to 0} \frac{\ln(1+x) - \ln(x + \sqrt{1+x^2})}{x^2} = \lim_{x \to 0} \frac{\frac{1}{1+x} - \frac{1}{\sqrt{1+x^2}}}{2x} \quad \left(\text{form } \frac{0}{0}\right)$$

$$= \lim_{x \to 0} \frac{-\frac{1}{(1+x)^2} + \frac{x}{(1+x^2)^{3/2}}}{2} = \frac{-1 + 0}{2} = -\frac{1}{2}$$

For the second and third factor, we know that:
$$\lim_{x \to 0} \frac{\ln(1+x)}{x} = \lim_{x \to 0} \frac{\frac{1}{1+x}}{1} = 1$$
$$\lim_{x \to 0} \frac{\ln(x + \sqrt{1+x^2})}{x} = \lim_{x \to 0} \frac{\frac{1}{\sqrt{1+x^2}}}{1} = 1$$

So:
$$\lim_{x \to 0} \left[ \frac{1}{\ln(x + \sqrt{1+x^2})} - \frac{1}{\ln(1+x)} \right] = \left(-\frac{1}{2}\right) \cdot 1 \cdot 1 = -\frac{1}{2}$$
$Q.E.D.$

---

## 9.$\lim_{x \to \infty} x^{(\ln 2)/(1 + \ln x)}$

As $x \to \infty$, we have $\frac{\ln 2}{1 + \ln x} \to 0$, so the expression has the indeterminate form $\infty^0$.
Rewrite the expression:

$$\lim_{x \to \infty} x^{\frac{\ln 2}{1 + \ln x}} = \lim_{x \to \infty} e^{\frac{\ln 2 \cdot \ln x}{1 + \ln x}} = e^{\lim_{x \to \infty} \frac{\ln 2 \cdot \ln x}{1 + \ln x}}$$


For the exponent, as $x \to \infty$, both the numerator and the denominator approach $\infty$, which is a $\frac{\infty}{\infty}$ indeterminate form.
Then, apply the l'Hôpital's Rule:


$$\lim_{x \to \infty} \frac{\ln 2 \cdot \ln x}{1 + \ln x} = \lim_{x \to \infty} \frac{\ln 2 \cdot \frac{1}{x}}{\frac{1}{x}} = \lim_{x \to \infty} \ln 2 = \ln 2$$


So:


$$\lim_{x \to \infty} x^{(\ln 2)/(1 + \ln x)} = e^{\ln 2} = 2$$


$Q.E.D.$

---
## 11.$\lim_{x \to \infty} \left( \tan \frac{\pi x}{2x+1} \right)^{1/x}$



As $x \to \infty$, $\frac{\pi x}{2x+1} \to \frac{\pi}{2}^-$, so $\tan \frac{\pi x}{2x+1} \to +\infty$ and $\frac{1}{x} \to 0$. Thus, the expression has the indeterminate form $\infty^0$.
Rewrite the expression using the exponential function:


$$\lim_{x \to \infty} \left( \tan \frac{\pi x}{2x+1} \right)^{1/x} = e^{\lim_{x \to \infty} \frac{\ln\left(\tan \frac{\pi x}{2x+1}\right)}{x}}$$


For the exponent, as $x \to \infty$, both the numerator and the denominator approach $\infty$, which is a $\frac{\infty}{\infty}$ indeterminate form.
Since $(\tan u)' = \frac{1}{\cos^2 u}$, apply the l'Hôpital's Rule:


$$\lim_{x \to \infty} \frac{\ln\left(\tan \frac{\pi x}{2x+1}\right)}{x} = \lim_{x \to \infty} \frac{\frac{1}{\tan\left(\frac{\pi x}{2x+1}\right)} \cdot \frac{1}{\cos^2\left(\frac{\pi x}{2x+1}\right)} \cdot \frac{\pi}{(2x+1)^2}}{1}$$


Using $\tan u = \frac{\sin u}{\cos u}$, we have $\frac{1}{\tan u \cos^2 u} = \frac{1}{\sin u \cos u} = \frac{2}{\sin(2u)}$. Then, apply $\sin\left(\frac{2\pi x}{2x+1}\right) = \sin\left(\pi - \frac{\pi}{2x+1}\right) = \sin\left(\frac{\pi}{2x+1}\right)$, we get:


$$\lim_{x \to \infty} \frac{\ln\left(\tan \frac{\pi x}{2x+1}\right)}{x} = \lim_{x \to \infty} \left( \frac{2}{\sin\left(\frac{\pi}{2x+1}\right)} \cdot \frac{\pi}{(2x+1)^2} \right) = \lim_{x \to \infty} \left( \frac{2}{2x+1} \cdot \frac{\frac{\pi}{2x+1}}{\sin\left(\frac{\pi}{2x+1}\right)} \right) = 0 \cdot 1 = 0$$


So:


$$\lim_{x \to \infty} \left( \tan \frac{\pi x}{2x+1} \right)^{1/x} = e^0 = 1$$


$Q.E.D.$