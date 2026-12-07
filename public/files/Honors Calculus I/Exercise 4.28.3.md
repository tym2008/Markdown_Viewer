# Exercise 4.28.3
---
## 13.$\lim_{n \to \infty} (\cos \frac{\alpha}{n})^{n^2}$

Apply a natural log to it:
$$\ln (\cos\frac{\alpha}{n})^{n^2} = n^2\ln (\cos\frac{\alpha}{n})$$
Then, assume $t=\frac{1}{n}$, apply it:
$$n^2\ln (\cos\frac{\alpha}{n}) = \frac{\ln(\cos at)}{t^2}$$
Then, apply the l'Hôpital's Rule:
$$ \lim_{t \to 0^+} \frac{\ln(\cos(\alpha t))}{t^2} = \lim_{t \to 0^+} \frac{\frac{-\alpha \sin(\alpha t)}{\cos(\alpha t)}}{2t} = \lim_{t \to 0^+} \frac{-\alpha \tan(\alpha t)}{2t}  = \lim_{t \to 0^+} \frac{-\alpha^2 \sec^2(\alpha t)}{2} = -\frac{\alpha^2}{2}$$
So we have:
$$\lim_{t \to 0^+} (\cos(\alpha t))^{\frac{1}{t^2}} = e^{-\frac{\alpha^2}{2}}$$
By the Heine Theorem, for  $t = \frac{1}{n}$, we'll have:
$$\lim_{n \to \infty} (\cos \frac{\alpha}{n})^{n^2} = e^{-\frac{\alpha^2}{2}}$$
$Q.E.D.$

---

## 18.$\lim_{x \to 0} (x^{-1} \arcsin x)^{\frac{1}{x^2}}$

We know that using the l'Hôpital's Rule:
$$\lim_{x \to 0} \frac{\arcsin x}{x} = \lim_{x \to 0} \frac{1}{\sqrt{1 - x^2}} = 1$$
Same as $13$, we'll have (apply the l'Hôpital's Rule):
$$ \lim_{x \to 0} \frac{\ln(\frac{\arcsin x}{x})}{x^2} = \lim_{x \to 0} \frac{\frac{x}{\arcsin x} \cdot \frac{\frac{x}{\sqrt{1 - x^2}} - \arcsin x}{x^2}}{2x} = \lim_{x \to 0} \frac{x - \sqrt{1 - x^2}\arcsin x}{2x^2 \sqrt{1 - x^2}\arcsin x} = \lim_{x \to 0} ( \frac{1}{2\sqrt{1 - x^2}} \cdot \frac{x}{\arcsin x} \cdot \frac{x - \sqrt{1 - x^2}\arcsin x}{x^3} ) $$
For the first and second item, their limit are $\frac{1}{2}$ and $1$. For the third one(apply the l'Hôpital's Rule):
$$\lim_{x \to 0} \frac{x - \sqrt{1 - x^2}\arcsin x}{x^3} = \lim_{x \to 0} \frac{1 - (\frac{-x}{\sqrt{1 - x^2}}\arcsin x + \sqrt{1 - x^2} \cdot \frac{1}{\sqrt{1 - x^2}})}{3x^2} = \lim_{x \to 0} \frac{\frac{x\arcsin x}{\sqrt{1 - x^2}}}{3x^2} = \lim_{x \to 0} \frac{1}{3\sqrt{1 - x^2}} \cdot \frac{\arcsin x}{x} = \frac{1}{3} $$
So we'll have:
$$\lim_{x \to 0} (x^{-1} \arcsin x)^{\frac{1}{x^2}} = e^{\frac{1}{6}}$$
$Q.E.D.$

---

## 20.$\lim_{x \to 0^+} x^{x^x - 1}$

First, calculate the exponent  $x^x - 1$ by applying the natural log to it:
$$\lim_{x \to 0^+} x\ln x = \lim_{x \to 0^+} \frac{\ln x}{\frac{1}{x}} \overset{\text{L'H}}{=} \lim_{x \to 0^+} \frac{\frac{1}{x}}{-\frac{1}{x^2}} = \lim_{x \to 0^+} (-x) = 0$$
So:
$$\lim_{x \to 0^+} x^x = \lim_{x \to 0^+} e^{x\ln x} = e^0 = 1$$
$$x^x - 1 \to 0$$

And we can write the original one as:
$$\lim_{x \to 0^+} (x^x - 1)\ln x$$
And we'll have:
$$(x^x - 1)\ln x = \frac{e^{x\ln x} - 1}{x\ln x} \cdot x(\ln x)^2$$
Assume $u = x\ln x \to 0^-$, and using the l'Hôpital's Rule:
$$\lim_{u \to 0} \frac{e^u - 1}{u} \overset{\text{L'H}}{=} \lim_{u \to 0} \frac{e^u}{1} = 1 \implies \lim_{x \to 0^+} \frac{e^{x\ln x} - 1}{x\ln x} = 1$$
$$\lim_{x \to 0^+} x(\ln x)^2 = \lim_{x \to 0^+} \frac{(\ln x)^2}{\frac{1}{x}} \overset{\text{L'H}}{=} \lim_{x \to 0^+} \frac{2\ln x \cdot \frac{1}{x}}{-\frac{1}{x^2}} = \lim_{x \to 0^+} (-2x\ln x) = 0$$

Multiply them together, and we'll have:
$$\lim_{x \to 0^+} (x^x - 1)\ln x = 1 \cdot 0 = 0$$
$$\lim_{x \to 0^+} x^{x^x - 1} = e^0 = 1$$

$Q.E.D.$