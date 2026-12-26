---
type: question
source:
  - ct mec Q5
  - ct niter Q6
method: state Green's Theorem from Paul's notes, prove int_C P dx = -iint_D (del P)/(del y) dA on a Type I region and int_C Q dy = iint_D (del Q)/(del x) dA on a Type II region via the Fundamental Theorem of Calculus, then sum and extend to general regions by interior-edge cancellation
---
# Question
* [ct mec Q5] State and prove Green's Theorem in the plane.
* [ct niter Q6] State and prove Green's theorem.

# Method
1. State Green's theorem for a positively oriented curve $C$ enclosing a region $D$.
2. Split it into two identities:

$$
oint_C P dx = -int int_D (del P)/(del y) dA

oint_C Q dy = int int_D (del Q)/(del x) dA
$$

3. Prove the first on a type I region and the second on a type II region.
4. Add them, then extend to general regions by subdividing $D$.

# Solution

## Statement
Let $C$ be a positively oriented, piecewise smooth, simple, closed curve and let $D$ be the region enclosed by $C$. If $P(x, y)$ and $Q(x, y)$ have continuous first order partial derivatives on an open region containing $D$, then

$$
oint_C P dx + Q dy = int int_D ((del Q)/(del x) - (del P)/(del y)) dA
$$

## Proof

### 1. Type I region
Let $D$ be given by $a <= x <= b$ and $g_1(x) <= y <= g_2(x)$, where $g_1$ and $g_2$ are continuous. Then

$$
int int_D (del P)/(del y) dA & = int_a^b int_(g_1(x))^(g_2(x)) (del P)/(del y) dy dx

& = int_a^b [P(x, g_2(x)) - P(x, g_1(x))] dx quad ... (1)
$$

Break $C$ into four parts, $C = C_1 + C_2 + C_3 + C_4$:

* $C_1$ (bottom): $y = g_1(x)$, from $x = a$ to $x = b$.
* $C_2$ (right side): $x = b$, so $dx = 0$.
* $C_3$ (top): $y = g_2(x)$, from $x = b$ to $x = a$.
* $C_4$ (left side): $x = a$, so $dx = 0$.

Therefore

$$
oint_C P dx & = int_(C_1) P dx + int_(C_2) P dx + int_(C_3) P dx + int_(C_4) P dx

& = int_a^b P(x, g_1(x)) dx + 0 + int_b^a P(x, g_2(x)) dx + 0

& = -int_a^b [P(x, g_2(x)) - P(x, g_1(x))] dx

& = -int int_D (del P)/(del y) dA quad ... (2)
$$

### 2. Type II region
Let $D$ be given by $c <= y <= d$ and $h_1(y) <= x <= h_2(y)$. Here $dy = 0$ on the horizontal parts, the right boundary is traced upward and the left boundary downward. So

$$
oint_C Q dy & = int_c^d Q(h_2(y), y) dy + int_d^c Q(h_1(y), y) dy

& = int_c^d [Q(h_2(y), y) - Q(h_1(y), y)] dy

& = int_c^d int_(h_1(y))^(h_2(y)) (del Q)/(del x) dx dy

& = int int_D (del Q)/(del x) dA quad ... (3)
$$

### 3. Conclusion
If $D$ is both type I and type II, adding (2) and (3) gives

$$
oint_C P dx + Q dy = int int_D ((del Q)/(del x) - (del P)/(del y)) dA
$$

For a general region $D$, divide it into finitely many regions $D_1, D_2, ..., D_k$, each of both types, and apply the result to each. On adding, every shared interior boundary is traced twice in opposite directions, so those line integrals cancel. Only the integral along $C$ remains.

**(Proved)**