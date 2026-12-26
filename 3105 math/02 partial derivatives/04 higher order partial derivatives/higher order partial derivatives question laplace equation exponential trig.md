---
type: question
source:
  - final 2022 Q11
method: define Laplace's equation and harmonic functions, then compute u_xx and u_yy and verify u_xx + u_yy = 0
---

# Question
Describe Laplace's equation and harmonic functions. Show that the function $u(x, y) = e^x sin y$ is a solution of Laplace's equation.

# Method
1. State the 2-D (and 3-D) **Laplace's equation** $grad^2 u = 0$ and its physical meaning (steady-state/equilibrium conditions with no sources).
2. Define a **harmonic function** as a twice continuously differentiable function that satisfies Laplace's equation on an open region.
3. Differentiate $u(x, y) = e^x sin y$ twice with respect to $x$ (holding $y$ constant) and twice with respect to $y$ (holding $x$ constant), then verify $u_(x x) + u_(yy) = 0$.

# Solution

## 1. Laplace's Equation
**Laplace's equation** is a second-order, linear, homogeneous partial differential equation that sets the **Laplacian** ($grad^2 u$) of a function equal to zero:

- **In 2-D:**
$$grad^2 u = (del^2 u)/(del x^2) + (del^2 u)/(del y^2) = u_(x x) + u_(yy) = 0$$

- **In 3-D:**
$$grad^2 u = (del^2 u)/(del x^2) + (del^2 u)/(del y^2) + (del^2 u)/(del z^2) = u_(x x) + u_(yy) + u_(zz) = 0$$

Physically, Laplace's equation describes **steady-state (equilibrium)** phenomena—for example, the time-independent temperature distribution across a 2-D plate with no heat sources, or electrostatic and gravitational potentials in charge- or mass-free regions.

## 2. Harmonic Functions
A function $u(x, y)$ (or $u(x, y, z)$) defined on an open region $Omega sube RR^n$ is called a **harmonic function** if it has **continuous second partial derivatives** and satisfies Laplace's equation ($grad^2 u = 0$) on $Omega$.

Key properties of harmonic functions:
- **Linearity:** If $u$ and $v$ are harmonic and $c$ is a constant, then $u + v$ and $c u$ are also harmonic.
- **Vector field connection:** If $vec F = grad f$, then $"div" vec F = grad^2 f = 0$ means $f$ is harmonic (so harmonic functions correspond to divergence-free conservative vector fields).

## 3. Verification for $u(x, y) = e^x sin y$

First, compute the first and second partial derivatives with respect to $x$ (treating $y$ as a constant):
$$u_x = (del)/(del x) (e^x sin y) = e^x sin y$$
$$u_(x x) = (del)/(del x) (e^x sin y) = e^x sin y$$

Next, compute the first and second partial derivatives with respect to $y$ (treating $x$ as a constant):
$$u_y = (del)/(del y) (e^x sin y) = e^x cos y$$
$$u_(yy) = (del)/(del y) (e^x cos y) = -e^x sin y$$

Now add the two unmixed second partial derivatives:
$$u_(x x) + u_(yy) = e^x sin y + (-e^x sin y) = 0$$

Since $u(x, y) = e^x sin y$ has continuous second partial derivatives everywhere and satisfies $u_(x x) + u_(yy) = 0$, it is a solution of Laplace's equation (and is a harmonic function on $RR^2$).
