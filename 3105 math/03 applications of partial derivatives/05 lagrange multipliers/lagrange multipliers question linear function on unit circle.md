---
type: question
source:
  - ct mec Q24
method: apply Lagrange multipliers grad f = lambda grad g with g(x, y) = x^2 + y^2 = 1, express x and y in terms of lambda, substitute into the constraint to find lambda = +- 5/2, and evaluate f at the resulting points
---

# Question
Find the maximum and minimum values of the function $f(x, y) = 3x + 4y$ on the circle $x^2 + y^2 = 1$.

# Method
1. Identify the objective function $f(x, y) = 3x + 4y$ and the constraint $g(x, y) = x^2 + y^2 = 1$ (since the circle is closed and bounded and $f$ is continuous, both a maximum and a minimum exist).
2. Set up the **Lagrange Multipliers** system $grad f(x, y) = lambda grad g(x, y)$ together with $g(x, y) = 1$, i.e., $f_x = lambda g_x$, $f_y = lambda g_y$, and $x^2 + y^2 = 1$.
3. Solve for $x$ and $y$ in terms of $lambda$ (noting $lambda != 0$), substitute into the constraint to find $lambda$, and determine the candidate points (verifying $grad g != vec 0$).
4. Plug the candidate points into $f(x, y)$ to identify the maximum and minimum values.

# Solution

## 1. Set Up the Lagrange Multipliers System

Let $f(x, y) = 3x + 4y$ and $g(x, y) = x^2 + y^2 = 1$. Compute the first-order partial derivatives:

$$
f_x &= (del f)/(del x) = 3

f_y &= (del f)/(del y) = 4

g_x &= (del g)/(del x) = 2x

g_y &= (del g)/(del y) = 2y
$$

From $grad f(x, y) = lambda grad g(x, y)$ and the constraint $g(x, y) = 1$, we have the system:

$$
3 &= 2 lambda x

4 &= 2 lambda y

x^2 + y^2 &= 1
$$

## 2. Solve for $x$, $y$, and $lambda$

From $3 = 2 lambda x$, we see that $lambda != 0$ (otherwise $3 = 0$). Solving the first two equations for $x$ and $y$ gives:

$$
x &= 3/(2 lambda)

y &= 4/(2 lambda) = 2/lambda
$$

Substitute $x$ and $y$ into the constraint $x^2 + y^2 = 1$:

$$
(3/(2 lambda))^2 + (2/lambda)^2 &= 1

9/(4 lambda^2) + 4/(lambda^2) &= 1

9/(4 lambda^2) + 16/(4 lambda^2) &= 1

25/(4 lambda^2) &= 1

lambda^2 &= 25/4

lambda &= +- 5/2
$$

- For $lambda = 5/2$:

$$
x &= 3/(2(5/2)) = 3/5

y &= 2/(5/2) = 4/5
$$

This gives the point $(3/5, 4/5)$, where $grad g(3/5, 4/5) = <<6/5, 8/5>> != vec 0$.

- For $lambda = -5/2$:

$$
x &= 3/(2(-5/2)) = -3/5

y &= 2/(-5/2) = -4/5
$$

This gives the point $(-3/5, -4/5)$, where $grad g(-3/5, -4/5) = <<-6/5, -8/5>> != vec 0$.

## 3. Evaluate $f$ at the Candidate Points

$$
f(3/5, 4/5) &= 3(3/5) + 4(4/5) = 9/5 + 16/5 = 25/5 = 5

f(-3/5, -4/5) &= 3(-3/5) + 4(-4/5) = -9/5 - 16/5 = -25/5 = -5
$$

- **Maximum value:** $5$ at $(3/5, 4/5)$
- **Minimum value:** $-5$ at $(-3/5, -4/5)$
