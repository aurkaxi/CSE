---
type: question
source:
  - final 2023 Q13
method: integrate first with respect to x holding y constant to get (1/y) tan^-1(x/y), evaluate from x = 0 to x = y, then integrate pi/(4y) with respect to y from 1 to e
---

# Question
Find the value of the integral $int_1^e int_0^y (dx dy)/(x^2 + y^2)$.

# Method
1. Treat $y$ as a constant and evaluate the inner integral with respect to $x$ using $int (dx)/(x^2 + y^2) = (1/y) tan^-1(x/y)$.
2. Apply the $x$-limits from $x = 0$ to $x = y$.
3. Evaluate the resulting outer integral with respect to $y$ from $y = 1$ to $y = e$.

# Solution

## 1. Inner Integral (with respect to $x$)

Holding $y$ constant (where $1 <= y <= e$, so $y > 0$):

$$
int_0^y (dx)/(x^2 + y^2) &= [(1/y) tan^-1(x/y)]_0^y

&= (1/y) (tan^-1(y/y) - tan^-1(0/y))

&= (1/y) (tan^-1(1) - tan^-1(0))

&= (1/y) (pi/4 - 0)

&= pi/(4y)
$$

## 2. Outer Integral (with respect to $y$)

Substitute the inner result into the outer integral and integrate with respect to $y$:

$$
int_1^e int_0^y (dx dy)/(x^2 + y^2) &= int_1^e pi/(4y) dy

&= pi/4 [ln|y|]_1^e

&= pi/4 (ln e - ln 1)

&= pi/4 (1 - 0)

&= pi/4
$$
