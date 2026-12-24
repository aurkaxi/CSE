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
1. State **Stokes' Theorem**, including the surface orientation and induced positive orientation of the boundary curve $C$.
2. Assume $S$ is a smooth, upward-oriented surface given by $z = g(x, y)$ over a simply connected region $D$ in the $xy$-plane with boundary $C'$.
3. Parameterize $S$ as $vec r(x, y) = (: x, y, g(x, y) :)$ and express $int int_S curl vec F cdot d vec S$ as a double integral over $D$.
4. Parameterize $C$ from $C'$, apply the **Chain Rule** to rewrite $oint_C vec F cdot d vec r$ as a line integral over $C'$, and apply **Green's Theorem** on $D$.
5. Differentiate using the Chain Rule and Product Rule, cancel mixed partial derivatives via **Clairaut's Theorem** ($z_(xy) = z_(yx)$), and show both integrals are equal.

# Solution

### Statement of Stokes' Theorem

Let $S$ be an oriented smooth surface bounded by a simple, closed, smooth boundary curve $C$ with **positive orientation** (walking along $C$ with your head pointing in the direction of the unit normal $vec n$, the surface $S$ lies on your left). Let $vec F = P hat i + Q hat j + R hat k$ be a vector field whose component functions have continuous first-order partial derivatives on an open region containing $S$. Then:

$$
oint_C vec F cdot d vec r &= int int_S curl vec F cdot d vec S

&= int int_S (grad xx vec F) cdot vec n dS
$$

---

### Proof

Consider the case where $S$ is given as a graph $z = g(x, y)$ over a simply connected region $D$ in the $xy$-plane with upward orientation, and let $C'$ be the positively oriented boundary of $D$ (the projection of $C$ onto the $xy$-plane).

#### Step 1: Express the surface integral over $D$

Take the standard parameterization of $S$:

$vec r(x, y) = (: x, y, g(x, y) :)$ for $(x, y) in D$

Denoting $g_x = z_x = (del z)/(del x)$ and $g_y = z_y = (del z)/(del y)$, the tangent vectors are $vec t_x = (: 1, 0, z_x :)$ and $vec t_y = (: 0, 1, z_y :)$, so the upward-pointing normal vector is:

$vec t_x xx vec t_y = (: -z_x, -z_y, 1 :)$

Since $curl vec F = (R_y - Q_z) hat i + (P_z - R_x) hat j + (Q_x - P_y) hat k$, where $P_y = (del P)/(del y)$, $P_z = (del P)/(del z)$, $Q_x = (del Q)/(del x)$, $Q_z = (del Q)/(del z)$, $R_x = (del R)/(del x)$, and $R_y = (del R)/(del y)$, the surface integral becomes:

$$
int int_S curl vec F cdot d vec S &= int int_D curl vec F cdot (vec t_x xx vec t_y) dA

&= int int_D [ -(R_y - Q_z) z_x - (P_z - R_x) z_y + (Q_x - P_y) ] dA
$$

where all partial derivatives of $P$, $Q$, and $R$ are evaluated at $(x, y, g(x, y))$.

#### Step 2: Express the line integral over $C'$ and apply Green's Theorem

Suppose $(: x(t), y(t) :)$, $a <= t <= b$, is a positive parameterization of $C'$. Then $vec r(t) = (: x(t), y(t), g(x(t), y(t)) :)$ parameterizes $C$. By the **Chain Rule**:

$z'(t) = (del z)/(del x) (dx)/(dt) + (del z)/(del y) (dy)/(dt) = z_x x'(t) + z_y y'(t)$

Substituting into the line integral gives:

$$
oint_C vec F cdot d vec r &= int_a^b (P x'(t) + Q y'(t) + R z'(t)) dt

&= int_a^b [ (P + R (del z)/(del x)) x'(t) + (Q + R (del z)/(del y)) y'(t) ] dt

&= oint_(C') (P + R (del z)/(del x)) dx + (Q + R (del z)/(del y)) dy
$$

Since $P, Q, R$ and $z_x = (del z)/(del x)$, $z_y = (del z)/(del y)$ are functions of $(x, y)$ on $D$, applying **Green's Theorem** yields:

$oint_C vec F cdot d vec r = int int_D [ (del)/(del x)(Q + R (del z)/(del y)) - (del)/(del y)(P + R (del z)/(del x)) ] dA$

#### Step 3: Expand using the Chain Rule and simplify

Remembering that $P, Q, R$ depend on $x, y,$ and $z = g(x, y)$, we differentiate using the Product Rule and Chain Rule:

$$
(del)/(del x)(Q + R (del z)/(del y)) &= (del Q)/(del x) + (del Q)/(del z)(del z)/(del x) + (del R)/(del x)(del z)/(del y) + (del R)/(del z)(del z)/(del x)(del z)/(del y) + R (del^2 z)/(del x del y)

(del)/(del y)(P + R (del z)/(del x)) &= (del P)/(del y) + (del P)/(del z)(del z)/(del y) + (del R)/(del y)(del z)/(del x) + (del R)/(del z)(del z)/(del y)(del z)/(del x) + R (del^2 z)/(del y del x)
$$

Subtracting the second expression from the first:
- The $(del R)/(del z)(del z)/(del x)(del z)/(del y)$ terms cancel.
- By **Clairaut's Theorem**, $z_(yx) = (del^2 z)/(del x del y) = (del^2 z)/(del y del x) = z_(xy)$, so the $R (del^2 z)/(del x del y)$ and $R (del^2 z)/(del y del x)$ terms cancel.

Regrouping the remaining terms with subscript notation ($P_y = (del P)/(del y)$, etc.) gives:

$$
(del)/(del x)(Q + R (del z)/(del y)) - (del)/(del y)(P + R (del z)/(del x)) &= -( (del R)/(del y) - (del Q)/(del z) ) (del z)/(del x) - ( (del P)/(del z) - (del R)/(del x) ) (del z)/(del y) + ( (del Q)/(del x) - (del P)/(del y) )

&= -(R_y - Q_z) z_x - (P_z - R_x) z_y + (Q_x - P_y)
$$

Integrating over $D$:

$$
oint_C vec F cdot d vec r &= int int_D [ -(R_y - Q_z) z_x - (P_z - R_x) z_y + (Q_x - P_y) ] dA

&= int int_S curl vec F cdot d vec S
$$

For a general piecewise-smooth surface $S$, $S$ can be subdivided into smaller graph-like pieces; summing the result over all pieces causes the line integrals along shared interior boundaries to cancel in opposite directions, leaving only the integral around the outer boundary $C$. Hence, Stokes' Theorem holds. $square$
