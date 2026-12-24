---
type: question
source:
  - ct mec Q21
method: replace single-variable open intervals with open delta-disks in RR^2 (or delta-balls in RR^3) using Euclidean distance, then state the epsilon-delta conditions for lim_((x,y)->(a,b)) f(x,y) = L and continuity at (a,b).
---

# Question
Define limit and continuity ($epsilon - delta$) for multivariable functions.

# Method
Generalize the single-variable $epsilon - delta$ framework by replacing $|x - a|$ with the Euclidean distance in $RR^2$ (open $delta$-disk) or $RR^3$ (open $delta$-ball), and state continuity at $(a, b)$ both via $lim_((x, y) -> (a, b)) f(x, y) = f(a, b)$ and its equivalent $epsilon - delta$ condition.

# Solution
### 1. $epsilon - delta$ Definition of a Multivariable Limit
In single-variable calculus, closeness to $a$ is measured by the open interval $0 < |x - a| < delta$. For a function of several variables, this is replaced by an open **$delta$-disk** in $RR^2$ (or an open **$delta$-ball** in $RR^3$) using Euclidean distance:

- **In $RR^2$:** Let $f(x, y)$ be a function of two variables. We write
$$lim_((x, y) -> (a, b)) f(x, y) = L$$
if for every $epsilon > 0$, there exists $delta > 0$ such that
$$|f(x, y) - L| < epsilon$$
whenever $(x, y)$ is in the domain of $f$ and
$$0 < sqrt((x - a)^2 + (y - b)^2) < delta$$
Here, $epsilon$ controls the output tolerance around $L$, $delta$ controls the radius of the open disk centered at $(a, b)$, and $0 < sqrt((x - a)^2 + (y - b)^2)$ ensures the point $(a, b)$ itself is excluded. Because the condition must hold for every point in the punctured $delta$-disk, $f(x, y)$ must approach the same value $L$ along every possible path toward $(a, b)$.

- **In $RR^3$:** Analogously, $lim_((x, y, z) -> (x_0, y_0, z_0)) f(x, y, z) = L$ means that for every $epsilon > 0$, there exists $delta > 0$ such that $|f(x, y, z) - L| < epsilon$ whenever $(x, y, z)$ is in the domain of $f$ and
$$0 < sqrt((x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2) < delta$$

### 2. $epsilon - delta$ Definition of Continuity
A function $f(x, y)$ is **continuous** at a point $(a, b)$ in its domain if:
$$lim_((x, y) -> (a, b)) f(x, y) = f(a, b)$$
This requires three conditions:
1. $f(a, b)$ is defined,
2. $lim_((x, y) -> (a, b)) f(x, y)$ exists, and
3. the limit equals $f(a, b)$.

In **$epsilon - delta$ form**, $f$ is continuous at $(a, b)$ in its domain if for every $epsilon > 0$, there exists $delta > 0$ such that for all $(x, y)$ in the domain of $f$:
$$sqrt((x - a)^2 + (y - b)^2) < delta => |f(x, y) - f(a, b)| < epsilon$$
(Notice that $0 <$ is no longer needed because at $(x, y) = (a, b)$, $|f(a, b) - f(a, b)| = 0 < epsilon$ holds automatically.)
