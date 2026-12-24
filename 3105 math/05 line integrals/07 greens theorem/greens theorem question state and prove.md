---
type: question
source:
  - ct mec Q5
  - ct niter Q6
method: state Green's Theorem from Paul's notes, prove int_C P dx = -iint_D (del P)/(del y) dA on a Type I region and int_C Q dy = iint_D (del Q)/(del x) dA on a Type II region via the Fundamental Theorem of Calculus, then sum and extend to general regions by interior-edge cancellation
---

# Question
- [ct mec Q5] State and prove Green's Theorem in the plane.
- [ct niter Q6] State and prove Green's theorem.

# Method
1. State **Green's Theorem** for a positively oriented, piecewise smooth, simple, closed curve $C$ enclosing a region $D$.
2. Split the theorem into two parts:
   - $\int_C P\, dx = -\iint_D (del P)/(del y)\, dA$
   - $\int_C Q\, dy = \iint_D (del Q)/(del x)\, dA$
3. Prove the first identity for a **Type I** region using the Fundamental Theorem of Calculus, and note the symmetric proof for the second identity on a **Type II** region.
4. Add the two identities for regions that are both Type I and Type II, and extend to general regions by subdividing $D$ so that shared interior boundary integrals cancel.

# Solution

## Statement (Green's Theorem)

Let $C$ be a positively oriented (counterclockwise), piecewise smooth, simple, closed curve and let $D$ be the region enclosed by $C$. If $P(x, y)$ and $Q(x, y)$ have continuous first-order partial derivatives on $D$ (and an open region containing $D$), then:

$$
int_C P dx + Q dy &= iint_D ( (del Q)/(del x) - (del P)/(del y) ) dA
$$

## Proof

To prove the theorem, it suffices to show separately that:

$$
int_C P dx &= -iint_D (del P)/(del y) dA

int_C Q dy &= iint_D (del Q)/(del x) dA
$$

### 1. Proof of $\int_C P\, dx = -\iint_D (del P)/(del y)\, dA$ on a Type I Region

Assume $D$ is a Type I region:

$$
D &= { (x, y) | a <= x <= b, g_1(x) <= y <= g_2(x) }
$$

where $g_1$ and $g_2$ are continuous functions on $[a, b]$.

First, evaluate the double integral using the Fundamental Theorem of Calculus:

$$
iint_D (del P)/(del y) dA &= int_a^b int_(g_1(x))^(g_2(x)) (del P)/(del y)(x, y) dy dx

&= int_a^b [ P(x, g_2(x)) - P(x, g_1(x)) ] dx
$$

Next, decompose the positively oriented boundary $C$ into four curves $C = C_1 + C_2 + C_3 + C_4$:

- **$C_1$ (bottom curve):** $y = g_1(x)$ from $x = a$ to $x = b$, so $\int_(C_1) P\, dx = \int_a^b P(x, g_1(x))\, dx$.
- **$C_2$ (right vertical segment):** $x = b$ (constant, possibly of zero length), so $dx = 0$ and $\int_(C_2) P\, dx = 0$.
- **$C_3$ (top curve):** $y = g_2(x)$ traversed right to left from $x = b$ to $x = a$, so $\int_(C_3) P\, dx = \int_b^a P(x, g_2(x))\, dx = -\int_a^b P(x, g_2(x))\, dx$.
- **$C_4$ (left vertical segment):** $x = a$ (constant, possibly of zero length), so $dx = 0$ and $\int_(C_4) P\, dx = 0$.

Summing over all four pieces:

$$
int_C P dx &= int_(C_1) P dx + int_(C_2) P dx + int_(C_3) P dx + int_(C_4) P dx

&= int_a^b P(x, g_1(x)) dx - int_a^b P(x, g_2(x)) dx

&= -int_a^b [ P(x, g_2(x)) - P(x, g_1(x)) ] dx

&= -iint_D (del P)/(del y) dA
$$

### 2. Proof of $\int_C Q\, dy = \iint_D (del Q)/(del x)\, dA$ on a Type II Region

Similarly, assume $D$ is a Type II region:

$$
D &= { (x, y) | c <= y <= d, h_1(y) <= x <= h_2(y) }
$$

Integrating $(del Q)/(del x)$ with respect to $x$ first via the Fundamental Theorem of Calculus, and noting that $dy = 0$ along the horizontal top and bottom segments of the boundary while the left boundary $x = h_1(y)$ is traversed downward and the right boundary $x = h_2(y)$ is traversed upward, gives:

$$
int_C Q dy &= int_c^d [ Q(h_2(y), y) - Q(h_1(y), y) ] dy

&= int_c^d int_(h_1(y))^(h_2(y)) (del Q)/(del x) dx dy

&= iint_D (del Q)/(del x) dA
$$

### 3. Extension to Simple and General Regions

If $D$ is both Type I and Type II, adding the two results yields Green's Theorem:

$$
int_C P dx + Q dy &= iint_D ( (del Q)/(del x) - (del P)/(del y) ) dA
$$

For a general region $D$, subdivide $D$ into finitely many subregions $D_1, D_2, ..., D_k$ that are each both Type I and Type II, with positively oriented boundaries $C_1, C_2, ..., C_k$. Applying Green's Theorem to each $D_i$ and summing:

- The double integrals over $D_i$ add to $\iint_D \left((del Q)/(del x) - (del P)/(del y)\right) dA$.
- Every shared interior boundary segment between adjacent subregions is traversed twice in opposite directions, so their line integrals cancel in pairs, leaving only $\int_C P\, dx + Q\, dy$ around the outer boundary $C$.
