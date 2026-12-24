---
type: question
source:
  - final 2023 Q15
method: test if lim_((x, y) -> (0, 0)) F(x, y) = F(0, 0) by evaluating the limit along different paths; if two paths yield different values, the limit does not exist and F is discontinuous at (0, 0).
---

# Question
Discuss the continuity of the following function at $(0, 0)$:
$$F(x, y) = { (x^2 y^2)/(x^4 + y^4), "when " (x, y) != (0, 0); 0, "when " (x, y) = (0, 0) :}$$

# Method
By the definition of continuity for a function of two variables, $F(x, y)$ is continuous at $(0, 0)$ if and only if
$$lim_((x, y) -> (0, 0)) F(x, y) = F(0, 0)$$
Since $F(0, 0) = 0$ is defined, we check whether $lim_((x, y) -> (0, 0)) (x^2 y^2)/(x^4 + y^4)$ exists. Because the numerator and denominator cannot be factored to cancel the $0/0$ indeterminacy at $(0, 0)$, we test the limit along different paths approaching $(0, 0)$. If two paths give different limiting values, the limit does not exist, and therefore $F$ is discontinuous at $(0, 0)$.

# Solution
For $F(x, y)$ to be continuous at $(0, 0)$, we require:
1. $F(0, 0)$ is defined — given $F(0, 0) = 0$.
2. $lim_((x, y) -> (0, 0)) F(x, y)$ exists.
3. $lim_((x, y) -> (0, 0)) F(x, y) = F(0, 0)$.

Let us evaluate $lim_((x, y) -> (0, 0)) (x^2 y^2)/(x^4 + y^4)$ along two different paths approaching $(0, 0)$:

**1. along the $x$-axis ($y = 0$, with $x != 0$):**
$$lim_((x, 0) -> (0, 0)) (x^2 (0)^2)/(x^4 + (0)^4) = lim_(x -> 0) 0/(x^4) = lim_(x -> 0) 0 = 0$$

*(Note: approaching along the $y$-axis ($x = 0$, with $y != 0$) also gives $0$.)*

**2. along the line $y = x$ (with $x != 0$):**
$$lim_((x, x) -> (0, 0)) (x^2 x^2)/(x^4 + x^4) = lim_(x -> 0) (x^4)/(2 x^4) = lim_(x -> 0) 1/2 = 1/2$$

### conclusion
Since the function approaches $0$ along $y = 0$ and $1/2$ along $y = x$ ($0 != 1/2$), the limit
$$lim_((x, y) -> (0, 0)) (x^2 y^2)/(x^4 + y^4)$$
does not exist.

Because $lim_((x, y) -> (0, 0)) F(x, y)$ does not exist, the condition $lim_((x, y) -> (0, 0)) F(x, y) = F(0, 0)$ fails. Therefore, **$F(x, y)$ is discontinuous (not continuous) at $(0, 0)$**.
