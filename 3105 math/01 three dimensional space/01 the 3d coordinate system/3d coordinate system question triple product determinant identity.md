---
type: question
source:
  - final 2022 Q5
method: Expand the cross products and dot products into components to show both LHS and RHS equal (ul a . (ul b ^^ ul c))^2.
---

# Question
Prove that $[ul a ^^ ul b, ul b ^^ ul c, ul c ^^ ul a;] = |ul a . ul a, ul a . ul b, ul a . ul c; ul b . ul a, ul b . ul b, ul b . ul c; ul c . ul a, ul c . ul b, ul c . ul c|$.

# Method
Let $D = ul a . (ul b ^^ ul c)$ in component form, then use Paul's Notes' cross product, dot product, and $3 xx 3$ determinant formulas to show $"LHS" = D^2$ and $"RHS" = D^2$.
# Solution
Let:

* $ul a = (a_1, a_2, a_3;)$, $ul b = (b_1, b_2, b_3;)$, $ul c = (c_1, c_2, c_3;)$ be three 3D vectors
* $D = ul a . (ul b ^^ ul c) = (ul a ^^ ul b) . ul c$ be their scalar triple product, so

$$
D = a_1(b_2 c_3 - b_3 c_2) - a_2(b_1 c_3 - b_3 c_1) + a_3(b_1 c_2 - b_2 c_1)
$$

## 1. Evaluate LHS
Compute the cross products $ul b ^^ ul c$ and $ul c ^^ ul a$:

$$
ul b ^^ ul c &= (b_2 c_3 - b_3 c_2, b_3 c_1 - b_1 c_3, b_1 c_2 - b_2 c_1;)

ul c ^^ ul a &= (c_2 a_3 - c_3 a_2, c_3 a_1 - c_1 a_3, c_1 a_2 - c_2 a_1;)
$$

Now compute the first component of $(ul b ^^ ul c) ^^ (ul c ^^ ul a)$:

$$
[(ul b ^^ ul c) ^^ (ul c ^^ ul a)]_1 & = (b_3 c_1 - b_1 c_3)(c_1 a_2 - c_2 a_1) - (b_1 c_2 - b_2 c_1)(c_3 a_1 - c_1 a_3)

& = b_3 c_1^2 a_2 - b_3 c_1 c_2 a_1 - b_1 c_1 c_3 a_2 + b_1 c_2 c_3 a_1 - b_1 c_2 c_3 a_1 + b_1 c_1 c_2 a_3 + b_2 c_1 c_3 a_1 - b_2 c_1^2 a_3

& = c_1 [a_1(b_2 c_3 - b_3 c_2) - a_2(b_1 c_3 - b_3 c_1) + a_3(b_1 c_2 - b_2 c_1)]

& = c_1 D
$$

By cyclic symmetry of indices $(1, 2, 3)$, the second and third components are $c_2 D$ and $c_3 D$, so:

$$
(ul b ^^ ul c) ^^ (ul c ^^ ul a) & = (c_1 D, c_2 D, c_3 D;)

& = D ul c
$$

The LHS is the scalar triple product of $ul a ^^ ul b$, $ul b ^^ ul c$ and $ul c ^^ ul a$:

$$
"LHS" & = [ul a ^^ ul b, ul b ^^ ul c, ul c ^^ ul a;]

& = (ul a ^^ ul b) . ((ul b ^^ ul c) ^^ (ul c ^^ ul a))

& = (ul a ^^ ul b) . (D ul c)

& = D((ul a ^^ ul b) . ul c)

& = D^2
$$
## 2. Evaluate RHS

Let $M$ be the matrix whose rows are $ul a$, $ul b$, $ul c$:

$$
M = [a_1, a_2, a_3; b_1, b_2, b_3; c_1, c_2, c_3]

M^T = [a_1, b_1, c_1; a_2, b_2, c_2; a_3, b_3, c_3]
$$

Entry $(i, j)$ of $M M^T$ is row $i$ of $M$ dotted with row $j$ of $M$, so:

$$
M M^T = [ul a . ul a, ul a . ul b, ul a . ul c; ul b . ul a, ul b . ul b, ul b . ul c; ul c . ul a, ul c . ul b, ul c . ul c]
$$

Using $det(AB) = det(A) det(B)$ and $det(M^T) = det(M)$:

$$
"RHS" & = det(M M^T)

& = det(M) det(M^T)

& = (det M)^2
$$

Expanding $det M$ along the first row:

$$
det M & = a_1(b_2 c_3 - b_3 c_2) - a_2(b_1 c_3 - b_3 c_1) + a_3(b_1 c_2 - b_2 c_1)

& = D
$$

$$
:. "RHS" = D^2 = "LHS" quad "(Proved)"
$$