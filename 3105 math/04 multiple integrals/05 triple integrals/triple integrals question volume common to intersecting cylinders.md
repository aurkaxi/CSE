---
type: question
source:
  - final 2024 Q11
method: express y and z bounds in terms of x from x^2 + y^2 <= a^2 and x^2 + z^2 <= a^2, then evaluate V = iiint_E dV as an iterated integral over -a <= x <= a
---

# Question
Calculate the volume of the region common to the intersecting cylinders $x^2 + y^2 = a^2$ and $x^2 + z^2 = a^2$.

# Method
1. Describe the common region $E$ using inequalities for $x$, $y$, and $z$ from $x^2 + y^2 <= a^2$ and $x^2 + z^2 <= a^2$ (with $a > 0$).
2. Set up the volume as the triple integral $V = iiint_E dV$ in the order $dz dy dx$.
3. Evaluate the inner $z$-integral, middle $y$-integral, and outer $x$-integral.

# Solution

## 1. Limits of Integration

A point $(x, y, z)$ lies inside both cylinders if $x^2 + y^2 <= a^2$ and $x^2 + z^2 <= a^2$, so:

$$
-a &<= x <= a

-sqrt(a^2 - x^2) &<= y <= sqrt(a^2 - x^2)

-sqrt(a^2 - x^2) &<= z <= sqrt(a^2 - x^2)
$$

## 2. Triple Integral Setup and Evaluation

Using $V = iiint_E dV$:

$$
V &= int_(-a)^a int_(-sqrt(a^2 - x^2))^(sqrt(a^2 - x^2)) int_(-sqrt(a^2 - x^2))^(sqrt(a^2 - x^2)) dz dy dx

&= int_(-a)^a int_(-sqrt(a^2 - x^2))^(sqrt(a^2 - x^2)) [z]_(-sqrt(a^2 - x^2))^(sqrt(a^2 - x^2)) dy dx

&= int_(-a)^a int_(-sqrt(a^2 - x^2))^(sqrt(a^2 - x^2)) 2 sqrt(a^2 - x^2) dy dx

&= int_(-a)^a [2 sqrt(a^2 - x^2) y]_(-sqrt(a^2 - x^2))^(sqrt(a^2 - x^2)) dx

&= int_(-a)^a 4(a^2 - x^2) dx

&= 4 (a^2 x - x^3/3) |_(-a)^a

&= 4 [(a^3 - a^3/3) - (-a^3 + a^3/3)]

&= 4 ((4a^3)/3)

&= (16a^3)/3
$$

The volume of the region common to the two intersecting cylinders is $(16a^3)/3$.
