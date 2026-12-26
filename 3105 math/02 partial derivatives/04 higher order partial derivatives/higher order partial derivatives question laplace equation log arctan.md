---
type: question
source:
  - final 2023 Q11
method: compute u_xx and u_yy using the chain rule and quotient rule, then verify u_xx + u_yy = 0
---

# Question
Show that $u(x, y) = a ln(x^2 + y^2) + b tan^-1(y/x)$ is a solution of Laplace's equation.

# Method
1. Recall **Laplace's equation** in 2-D: $u_(x x) + u_(yy) = 0$.
2. Compute $u_x$ and $u_y$ using the chain rule (treating the other variable as constant).
3. Differentiate again with the quotient rule to find $u_(x x)$ and $u_(yy)$.
4. Add $u_(x x) + u_(yy)$ and show the sum simplifies to $0$.

# Solution

To show that $u(x, y) = a ln(x^2 + y^2) + b tan^-1(y/x)$ is a solution of Laplace's equation (for $x != 0$), we verify that
$$u_(x x) + u_(yy) = 0$$

## 1. Partial derivatives with respect to $x$

Differentiating with respect to $x$ while treating $y$ as a constant:
$$u_x = a (del)/(del x) [ln(x^2 + y^2)] + b (del)/(del x) [tan^-1(y/x)]$$
$$= a * (2x)/(x^2 + y^2) + b * 1/(1 + (y/x)^2) * (-y/x^2)$$
$$= (2ax)/(x^2 + y^2) + b * (x^2)/(x^2 + y^2) * (-y/x^2)$$
$$= (2ax - by)/(x^2 + y^2)$$

Now differentiate $u_x$ with respect to $x$ using the quotient rule:
$$u_(x x) = ((x^2 + y^2)(2a) - (2ax - by)(2x))/((x^2 + y^2)^2)$$
$$= (2ax^2 + 2ay^2 - 4ax^2 + 2bxy)/((x^2 + y^2)^2)$$
$$= (2a(y^2 - x^2) + 2bxy)/((x^2 + y^2)^2)$$

## 2. Partial derivatives with respect to $y$

Differentiating with respect to $y$ while treating $x$ as a constant:
$$u_y = a (del)/(del y) [ln(x^2 + y^2)] + b (del)/(del y) [tan^-1(y/x)]$$
$$= a * (2y)/(x^2 + y^2) + b * 1/(1 + (y/x)^2) * (1/x)$$
$$= (2ay)/(x^2 + y^2) + b * (x^2)/(x^2 + y^2) * (1/x)$$
$$= (2ay + bx)/(x^2 + y^2)$$

Now differentiate $u_y$ with respect to $y$ using the quotient rule:
$$u_(yy) = ((x^2 + y^2)(2a) - (2ay + bx)(2y))/((x^2 + y^2)^2)$$
$$= (2ax^2 + 2ay^2 - 4ay^2 - 2bxy)/((x^2 + y^2)^2)$$
$$= (2a(x^2 - y^2) - 2bxy)/((x^2 + y^2)^2)$$
$$= (-2a(y^2 - x^2) - 2bxy)/((x^2 + y^2)^2)$$

## 3. Verify Laplace's equation

Adding $u_(x x)$ and $u_(yy)$:
$$u_(x x) + u_(yy) = (2a(y^2 - x^2) + 2bxy)/((x^2 + y^2)^2) + (-2a(y^2 - x^2) - 2bxy)/((x^2 + y^2)^2)$$
$$= (2a(y^2 - x^2) + 2bxy - 2a(y^2 - x^2) - 2bxy)/((x^2 + y^2)^2)$$
$$= 0/((x^2 + y^2)^2) = 0$$

Since $u_(x x) + u_(yy) = 0$ (wherever $x != 0$), $u(x, y)$ is a solution of Laplace's equation.
