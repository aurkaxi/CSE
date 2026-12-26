---
type: question
source:
  - ct mec Q9
  - final 2022 Q18
method: state Stokes' Theorem with positive orientation, then prove it for a smooth surface z = g(x, y) by projecting onto the xy-plane and applying the Chain Rule, Green's Theorem, and Clairaut's Theorem
---
# Question
- [ct mec Q9] State and prove Stokes' theorem.
- [final 2022 Q18] State and Prove Stoke's theorem.

# Method
1. State Stokes' theorem with the orientation of $S$ and $C$.
2. Take $S$ as $z = g(x, y)$ over a region $D$ in the $xy$-plane.
3. Write the surface integral as a double integral over $D$.
4. Write the line integral as a line integral over $C'$, then apply Green's theorem.
5. Differentiate using the chain and product rules, cancel terms, and show that both sides are equal.

# Solution

## Statement
Let $S$ be an oriented smooth surface bounded by a simple, closed, smooth curve $C$ with positive orientation. Let $vec F = P hat i + Q hat j + R hat k$ have continuous first order partial derivatives on an open region containing $S$. Then

$$
oint_C vec F . d vec r = int int_S ("curl " vec F) . d vec S = int int_S (grad xx vec F) . hat n dS
$$

## Proof
Let $S$ be the graph $z = g(x, y)$ over a simply connected region $D$, oriented upward, where $g$ has continuous second order partial derivatives. Let $C'$ be the positively oriented boundary of $D$.

### Step 1: Surface integral

$$
vec r(x, y) = x hat i + y hat j + g(x, y) hat k

vec r_x = hat i + z_x hat k

vec r_y = hat j + z_y hat k

vec r_x xx vec r_y = -z_x hat i - z_y hat j + hat k
$$

We have

$$
"curl " vec F = (R_y - Q_z) hat i + (P_z - R_x) hat j + (Q_x - P_y) hat k
$$

So

$$
int int_S ("curl " vec F) . d vec S & = int int_D ("curl " vec F) . (vec r_x xx vec r_y) dA

& = int int_D [-(R_y - Q_z) z_x - (P_z - R_x) z_y + (Q_x - P_y)] dA quad ... (1)
$$

### Step 2: Line integral
Let $x = x(t)$, $y = y(t)$, $a <= t <= b$, describe $C'$. Then $C$ is given by $x = x(t)$, $y = y(t)$, $z = g(x(t), y(t))$. By the chain rule,

$$
(dz)/(dt) = z_x (dx)/(dt) + z_y (dy)/(dt)
$$

Hence

$$
oint_C vec F . d vec r & = int_a^b (P (dx)/(dt) + Q (dy)/(dt) + R (dz)/(dt)) dt

& = int_a^b [(P + R z_x) (dx)/(dt) + (Q + R z_y) (dy)/(dt)] dt

& = oint_(C') (P + R z_x) dx + (Q + R z_y) dy
$$

By Green's theorem,

$$
oint_C vec F . d vec r = int int_D [del/(del x) (Q + R z_y) - del/(del y) (P + R z_x)] dA
$$

### Step 3: Differentiate
Here $P$, $Q$, $R$ depend on $x$, $y$ and $z = g(x, y)$. So

$$
del/(del x) (Q + R z_y) = Q_x + Q_z z_x + R_x z_y + R_z z_x z_y + R z_(yx)

del/(del y) (P + R z_x) = P_y + P_z z_y + R_y z_x + R_z z_y z_x + R z_(xy)
$$

On subtracting, the $R_z z_x z_y$ terms cancel. By Clairaut's theorem $z_(xy) = z_(yx)$, so the terms with $R$ also cancel. Therefore

$$
oint_C vec F . d vec r = int int_D [-(R_y - Q_z) z_x - (P_z - R_x) z_y + (Q_x - P_y)] dA quad ... (2)
$$

From (1) and (2),

$$
oint_C vec F . d vec r = int int_S ("curl " vec F) . d vec S

"(Proved)"
$$