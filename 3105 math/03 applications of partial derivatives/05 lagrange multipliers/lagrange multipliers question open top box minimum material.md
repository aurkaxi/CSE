---
type: question
source:
  - final 2024 Q14
method: minimize open-top surface area f(x, y, z) = xy + 2xz + 2yz subject to volume constraint g(x, y, z) = xyz = 32 using Lagrange multipliers, multiplying each component equation by x, y, and z respectively
---

# Question
Use Lagrange multipliers to determine the dimensions of a rectangular box, open at the top, having a volume of $32 " ft"^3$, and requiring the least amount of material for its construction.

# Method
1. Let $x$, $y$, and $z$ be the positive length, width, and height of the box. Write the surface area function $f(x, y, z)$ (without a top) to minimize and the volume constraint $g(x, y, z) = 32$.
2. Set up the Lagrange multiplier system $grad f(x, y, z) = lambda grad g(x, y, z)$ along with $g(x, y, z) = 32$.
3. Multiply the $f_x = lambda g_x$, $f_y = lambda g_y$, and $f_z = lambda g_z$ equations by $x$, $y$, and $z$ respectively, equate the right-hand sides, and solve for $x$, $y$, and $z$ using $x, y, z > 0$.
4. Substitute into the volume constraint to find the dimensions.

# Solution

## 1. Objective Function and Constraint

Let $x > 0$, $y > 0$, and $z > 0$ be the length, width, and height of the box (in feet). Since the box is open at the top, the surface area (amount of material) to minimize is:

$$f(x, y, z) = xy + 2xz + 2yz$$

Subject to the volume constraint:

$$g(x, y, z) = xyz = 32$$

## 2. Lagrange Multiplier System

Compute the partial derivatives of $f$ and $g$:

$$
f_x &= (del f)/(del x) = y + 2z

f_y &= (del f)/(del y) = x + 2z

f_z &= (del f)/(del z) = 2x + 2y

g_x &= (del g)/(del x) = yz

g_y &= (del g)/(del y) = xz

g_z &= (del g)/(del z) = xy
$$

Setting $grad f(x, y, z) = lambda grad g(x, y, z)$ and $g(x, y, z) = 32$ gives the system:

$$
y + 2z &= lambda yz "   (1)"

x + 2z &= lambda xz "   (2)"

2x + 2y &= lambda xy "   (3)"

xyz &= 32 "   (4)"
$$

## 3. Solving for $x$, $y$, and $z$

Multiply equation $(1)$ by $x$, equation $(2)$ by $y$, and equation $(3)$ by $z$:

$$
xy + 2xz &= lambda xyz "   (5)"

xy + 2yz &= lambda xyz "   (6)"

2xz + 2yz &= lambda xyz "   (7)"
$$

Equate equations $(5)$ and $(6)$:

$$
xy + 2xz &= xy + 2yz

2xz &= 2yz

2z(x - y) &= 0
$$

Since $z > 0$, we must have $x = y$.

Equate equations $(6)$ and $(7)$:

$$
xy + 2yz &= 2xz + 2yz

xy &= 2xz

x(y - 2z) &= 0
$$

Since $x > 0$, we must have $y = 2z$, or $z = y/2$.

Substitute $x = y$ and $z = y/2$ into equation $(4)$:

$$
y(y)(y/2) &= 32

y^3/2 &= 32

y^3 &= 64

y &= 4
$$

Thus $x = 4$ and $z = 4/2 = 2$. At $(4, 4, 2)$, $grad g(4, 4, 2) = <<8, 8, 16>> != vec 0$.

- **Dimensions of the box:** length $4 " ft"$, width $4 " ft"$, and height $2 " ft"$ (giving minimum surface area $f(4, 4, 2) = 48 " ft"^2$).
