# Exercise 4.4
---

## $1 \leq |cosx|+sin^2x\leq 2$
First, prove the right side.
We know that there must have:
$$\cos x \leq 1$$
$$\sin x \leq 1$$
So we have:
$$\sin^2 x \leq 1$$
And we know:
$$|\cos x|+\sin^2 x \leq 1+1 = 2$$

Then, we prove the left side.
We know that $\sin^2 x + \cos^2 x =1$, so:
$$|\cos x|+\sin^2x =|\cos x| + 1 - \cos^2 x $$
And we want to prove:
$$1 \leq |\cos x| + 1 - \cos^2 x$$
$$|\cos x| - \cos^2 x\geq 0$$
That is equalivant to:
$$\cos^2x \leq |\cos x|$$
For this, we can simply assume $t=|\cos x|$, and we have $t^2=|\cos x|^2=\cos^2 x$, and $0 \leq t^2 \leq 1$, and what we want to prove is:
$$t^2 \leq t$$
We know that $t\geq 0$, so:
If $t=0$, it's obvious that the inequality is true.
If $t \neq 0$, from $t \leq 1$, we can ,multiply $t$ on both sides for $0 \leq t \leq 1$, and get the inequality.
So we know that $t^2 \leq t$ is true.
Thus, we can get the original inequation proven.
$Q.E.D.$