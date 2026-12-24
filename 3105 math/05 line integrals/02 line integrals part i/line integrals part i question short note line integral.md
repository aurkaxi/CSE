---
type: question
source:
  - final 2022 Q7
method: define a line integral as integrating a function along a curve C and state its arc-length evaluation formula in parametric and vector forms
---

# Question
Short note: Line integral.

# Method
1. Define a **line integral** as the integral of a function along a curve $C$ rather than over a region.
2. State the **line integral with respect to arc length** $int_C f(x, y) ds$ and its parametric and vector evaluation formulas for a smooth curve $C$.

# Solution

A **line integral** is an integral of a function of two or more variables where the independent variables are defined by a curve $C$ rather than a two- or three-dimensional region.

For a function $f(x, y)$ along a smooth curve $C$ parameterized by $x = h(t)$, $y = g(t)$ (or $vec r(t) = (: h(t), g(t) :)$) on $a <= t <= b$, the **line integral with respect to arc length** is denoted by $int_C f(x, y) ds$ and evaluated by converting everything to the parameter $t$:

$$
int_C f(x, y) ds &= int_a^b f(h(t), g(t)) sqrt(((dx)/(dt))^2 + ((dy)/(dt))^2) dt

&= int_a^b f(h(t), g(t)) ||vec r'(t)|| dt
$$

where $ds = sqrt(((dx)/(dt))^2 + ((dy)/(dt))^2) dt = ||vec r'(t)|| dt$ is the arc length differential, and $C$ is traced out exactly once as $t$ increases from $a$ to $b$.

