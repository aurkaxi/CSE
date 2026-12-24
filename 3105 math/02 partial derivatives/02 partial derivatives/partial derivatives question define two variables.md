---
type: question
source:
  - final 2022 Q10
method: state the limit definitions of the first-order partial derivatives of $z = f(x, y)$ with respect to $x$ and $y$, treating the other variable as a constant, along with standard notations.
---

# Question
define partial derivatives for two variables.

# Method
for a function of two variables $z = f(x, y)$, define each first-order partial derivative as the single-variable limit of the difference quotient obtained by varying one variable while holding the other fixed, then list the equivalent notations and computation rule.

# Solution
### 1. formal limit definitions
let $z = f(x, y)$ be a function of two variables. the **first-order partial derivatives** of $f$ with respect to $x$ and $y$ are defined by:

$$f_x(x, y) = lim_(h -> 0) (f(x + h, y) - f(x, y))/h$$

$$f_y(x, y) = lim_(h -> 0) (f(x, y + h) - f(x, y))/h$$

provided these limits exist.

### 2. interpretation and computation
- **$f_x(x, y)$** is the rate of change of $f(x, y)$ as $x$ varies while $y$ is held fixed. in practice, compute $f_x(x, y)$ by treating $y$ as a constant and differentiating with respect to $x$ as a single-variable function.
- **$f_y(x, y)$** is the rate of change of $f(x, y)$ as $y$ varies while $x$ is held fixed. in practice, compute $f_y(x, y)$ by treating $x$ as a constant and differentiating with respect to $y$ as a single-variable function.

### 3. standard notations
given $z = f(x, y)$, the following notations are equivalent:

$$f_x(x, y) = f_x = (del f)/(del x) = del/(del x)(f(x, y)) = z_x = (del z)/(del x) = D_x f$$

$$f_y(x, y) = f_y = (del f)/(del y) = del/(del y)(f(x, y)) = z_y = (del z)/(del y) = D_y f$$
