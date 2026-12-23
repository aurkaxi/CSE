---
type: question
source:
  - final 2022 Q5
method: Expand the cross products and dot products into components to show both LHS and RHS equal (ul a . (ul b ^^ ul c))^2.
---

# Question
Prove that $[\underline{a} \wedge \underline{b} \;\; \underline{b} \wedge \underline{c} \;\; \underline{c} \wedge \underline{a}] = \begin{vmatrix} \underline{a}.\underline{a} & \underline{a}.\underline{b} & \underline{a}.\underline{c} \\ \underline{b}.\underline{a} & \underline{b}.\underline{b} & \underline{b}.\underline{c} \\ \underline{c}.\underline{a} & \underline{c}.\underline{b} & \underline{c}.\underline{c} \end{vmatrix}$.

# Method
Let $D = ul a . (ul b ^^ ul c)$ in component form, then use Paul's Notes' cross product, dot product, and $3 xx 3$ determinant formulas to show $"LHS" = D^2$ and $"RHS" = D^2$.
# Solution
**Let:**
- $ul a = (: a_1, a_2, a_3 :)$, $ul b = (: b_1, b_2, b_3 :)$, $ul c = (: c_1, c_2, c_3 :)$ be three 3D vectors
- $D = ul a . (ul b ^^ ul c) = (ul a ^^ ul b) . ul c = a_1(b_2 c_3 - b_3 c_2) - a_2(b_1 c_3 - b_3 c_1) + a_3(b_1 c_2 - b_2 c_1)$ be their scalar triple product

### 1. Evaluate LHS
Compute the cross products $ul b ^^ ul c$ and $ul c ^^ ul a$:
$$ul b ^^ ul c = (: b_2 c_3 - b_3 c_2, b_3 c_1 - b_1 c_3, b_1 c_2 - b_2 c_1 :)$$
$$ul c ^^ ul a = (: c_2 a_3 - c_3 a_2, c_3 a_1 - c_1 a_3, c_1 a_2 - c_2 a_1 :)$$

Now compute the first component of $(ul b ^^ ul c) ^^ (ul c ^^ ul a)$:
$$(b_3 c_1 - b_1 c_3)(c_1 a_2 - c_2 a_1) - (b_1 c_2 - b_2 c_1)(c_3 a_1 - c_1 a_3)$$
$$= b_3 c_1^2 a_2 - b_3 c_1 c_2 a_1 - b_1 c_1 c_3 a_2 + b_1 c_2 c_3 a_1 - b_1 c_2 c_3 a_1 + b_1 c_1 c_2 a_3 + b_2 c_1 c_3 a_1 - b_2 c_1^2 a_3$$
$$= c_1 (a_1(b_2 c_3 - b_3 c_2) - a_2(b_1 c_3 - b_3 c_1) + a_3(b_1 c_2 - b_2 c_1)) = c_1 D$$

By cyclic symmetry of indices $(1, 2, 3)$, the second and third components are $c_2 D$ and $c_3 D$, so:
$$(ul b ^^ ul c) ^^ (ul c ^^ ul a) = (: c_1 D, c_2 D, c_3 D :) = D ul c$$

Taking the dot product with $ul a ^^ ul b$:
$$"LHS" = (ul a ^^ ul b) . ((ul b ^^ ul c) ^^ (ul c ^^ ul a)) = (ul a ^^ ul b) . (D ul c) = D((ul a ^^ ul b) . ul c) = D^2$$

### 2. Evaluate RHS
Using the dot product formula $ul u . ul v = u_1 v_1 + u_2 v_2 + u_3 v_3$:
$$"RHS" = |(a_1^2 + a_2^2 + a_3^2, a_1 b_1 + a_2 b_2 + a_3 b_3, a_1 c_1 + a_2 c_2 + a_3 c_3), (b_1 a_1 + b_2 a_2 + b_3 a_3, b_1^2 + b_2^2 + b_3^2, b_1 c_1 + b_2 c_2 + b_3 c_3), (c_1 a_1 + c_2 a_2 + c_3 a_3, c_1 b_1 + c_2 b_2 + c_3 b_3, c_1^2 + c_2^2 + c_3^2)|$$

Expanding this $3 xx 3$ determinant along the first row:
$$"RHS" = (ul a . ul a)[(ul b . ul b)(ul c . ul c) - (ul b . ul c)^2] - (ul a . ul b)[(ul b . ul a)(ul c . ul c) - (ul b . ul c)(ul c . ul a)] + (ul a . ul c)[(ul b . ul a)(ul c . ul b) - (ul b . ul b)(ul c . ul a)]$$

Substituting the component sums and cancelling opposite terms yields:
$$"RHS" = (a_1(b_2 c_3 - b_3 c_2) - a_2(b_1 c_3 - b_3 c_1) + a_3(b_1 c_2 - b_2 c_1))^2 = D^2$$

Since $"LHS" = D^2 = "RHS"$, the identity is proved. quad "(Proved)"
