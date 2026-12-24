---
type: question
source:
  - ct mec Q2
  - final 2023 Q16
  - final 2024 Q7
method: state the Divergence Theorem, then prove it component-by-component on a simple solid region by reducing both the triple integral and the surface flux integral to the same double integral over the projection
---

# Question
- [ct mec Q2, final 2024 Q7] State and prove the divergence theorem.
- [final 2023 Q16] State and prove Divergence theorem.

# Method
1. State the **Divergence Theorem** for a simple solid region $E$ with positively oriented (outward-pointing) boundary surface $S$ and a continuously differentiable vector field $vec F = P hat i + Q hat j + R hat k$.
2. Express the theorem in component form as the sum of three scalar-component identities along $hat i$, $hat j$, and $hat k$.
3. Prove the $hat k$-component identity on a vertically simple region $E$ bounded below by $z = g(x, y)$ and above by $z = h(x, y)$ over its $xy$-plane projection $D$:
   - Evaluate the triple integral $int int int_E R_z dV$ as an iterated integral over $D$.
   - Evaluate the surface flux integral $int int_S R hat k cdot d vec S$ across the upper surface $S_2$, the lower surface $S_1$, and any vertical sides $S_3$ using $d vec S = +-( -z_x hat i - z_y hat j + hat k ) dx dy$.
4. Apply the same argument in the $hat i$ and $hat j$ directions, sum all three identities, and note the extension to general regions by subdivision.

# Solution

### Statement of the Divergence Theorem

Let $E$ be a simple solid region and let $S$ be the boundary surface of $E$ with positive (outward) orientation. Let $vec F = P hat i + Q hat j + R hat k$ be a vector field whose component functions have continuous first-order partial derivatives on an open region containing $E$. Then:

$int int_S vec F cdot d vec S = int int_S vec F cdot vec n dS = int int int_E div vec F dV$

where $div vec F = grad cdot vec F = P_x + Q_y + R_z = (del P)/(del x) + (del Q)/(del y) + (del R)/(del z)$.

---

### Proof

Using $vec F = P hat i + Q hat j + R hat k$, the Divergence Theorem can be written as:

$int int_S (P hat i + Q hat j + R hat k) cdot vec n dS = int int int_E ((del P)/(del x) + (del Q)/(del y) + (del R)/(del z)) dV$

By linearity, it suffices to prove the three component identities separately:

1. $int int_S P hat i cdot vec n dS = int int int_E (del P)/(del x) dV$
2. $int int_S Q hat j cdot vec n dS = int int int_E (del Q)/(del y) dV$
3. $int int_S R hat k cdot vec n dS = int int int_E (del R)/(del z) dV$

#### Step 1: Prove the $hat k$-component identity

Assume $E$ is a simple solid region projecting onto a region $D$ in the $xy$-plane, bounded below by the surface $S_1: z = g(x, y)$ and above by the surface $S_2: z = h(x, y)$ (with any vertical lateral boundary denoted $S_3$):

$E = { (x, y, z) | (x, y) in D, g(x, y) <= z <= h(x, y) }$

First, evaluate the triple integral on the right-hand side by iteration:

$$
int int int_E (del R)/(del z) dV &= int int_D [ int_(g(x, y))^(h(x, y)) (del R)/(del z) dz ] dx dy

&= int int_D [ R(x, y, h(x, y)) - R(x, y, g(x, y)) ] dx dy
$$

Next, evaluate the surface integral on the left-hand side over $S = S_1 union S_2 union S_3$. For a surface $z = z(x, y)$, the oriented surface element is:

$d vec S = vec n dS = +-( -z_x hat i - z_y hat j + hat k ) dx dy = +-( -(del z)/(del x) hat i - (del z)/(del y) hat j + hat k ) dx dy$

where we take $+$ when the outward normal points upward (positive $hat k$-component) and $-$ when it points downward (negative $hat k$-component).

- **On the upper surface $S_2$ ($z = h(x, y)$):** The outward normal points upward ($+$ sign), so $(R hat k) cdot d vec S = R(x, y, h(x, y)) dx dy$, giving:

  $int int_(S_2) R hat k cdot vec n dS = int int_D R(x, y, h(x, y)) dx dy$

- **On the lower surface $S_1$ ($z = g(x, y)$):** The outward normal points downward ($-$ sign), so $(R hat k) cdot d vec S = -R(x, y, g(x, y)) dx dy$, giving:

  $int int_(S_1) R hat k cdot vec n dS = -int int_D R(x, y, g(x, y)) dx dy$

- **On any vertical side $S_3$:** The outward unit normal $vec n$ is horizontal (perpendicular to $hat k$), so $hat k cdot vec n = 0$ and:

  $int int_(S_3) R hat k cdot vec n dS = 0$

Adding the fluxes over $S_1$, $S_2$, and $S_3$ gives:

$$
int int_S R hat k cdot vec n dS &= int int_(S_2) R hat k cdot vec n dS + int int_(S_1) R hat k cdot vec n dS + int int_(S_3) R hat k cdot vec n dS

&= int int_D [ R(x, y, h(x, y)) - R(x, y, g(x, y)) ] dx dy

&= int int int_E (del R)/(del z) dV
$$

#### Step 2: Combine all three components and extend to general regions

By the same argument in the $x$-direction (for a simple region bounded between $x = g_1(y, z)$ and $x = h_1(y, z)$) and in the $y$-direction (bounded between $y = g_2(x, z)$ and $y = h_2(x, z)$):

$$
int int_S P hat i cdot vec n dS &= int int int_E (del P)/(del x) dV

int int_S Q hat j cdot vec n dS &= int int int_E (del Q)/(del y) dV
$$

Adding the three component identities together yields:

$$
int int_S vec F cdot vec n dS &= int int_S (P hat i + Q hat j + R hat k) cdot vec n dS

&= int int int_E ((del P)/(del x) + (del Q)/(del y) + (del R)/(del z)) dV

&= int int int_E div vec F dV
$$

If a solid $E$ is not simple in all three directions, it can be subdivided into smaller simple subregions $E_i$ with boundaries $S_i$. Summing the theorem over all subregions causes the surface integrals across shared interior faces to cancel in pairs (since their outward normals point in opposite directions), leaving only the flux across the outer boundary $S$. $square$

