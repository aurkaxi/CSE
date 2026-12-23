---
type: question
source:
  - final 2022 Q20
method: apply the limit definition of the derivative to vec r(t), combine components, distribute the limit across each component, and recognize each component limit as f'(t), g'(t), and h'(t).
---
# question
if $vec r(t) = (: f(t), g(t), h(t) :) = f(t) hat i + g(t) hat j + h(t) hat k$ where $f, g, h$ are differentiable functions, then prove that $vec r'(t) = (: f'(t), g'(t), h'(t) :) = f'(t) hat i + g'(t) hat j + h'(t) hat k$.

# method
use the limit definition of the derivative with $Delta t -> 0$ (to avoid confusion with the component function $h(t)$), apply the component-wise limit rule for vector functions, and use the differentiability of $f, g, h$ to obtain the component derivatives.

# solution
**given:**
- $vec r(t) = (: f(t), g(t), h(t) :) = f(t) hat i + g(t) hat j + h(t) hat k$
- $f, g, h$ are differentiable functions of $t$

**to prove:**
$$vec r'(t) = (: f'(t), g'(t), h'(t) :) = f'(t) hat i + g'(t) hat j + h'(t) hat k$$

**proof:**
by the limit definition of the derivative (using $Delta t$ so it does not clash with $h(t)$):
$$vec r'(t) = lim_(Delta t -> 0) (vec r(t + Delta t) - vec r(t))/(Delta t)$$

substitute $vec r(t) = (: f(t), g(t), h(t) :)$:
$$vec r'(t) = lim_(Delta t -> 0) ((: f(t + Delta t), g(t + Delta t), h(t + Delta t) :) - (: f(t), g(t), h(t) :)) / (Delta t)$$

subtract the vectors component-wise and multiply by $1/(Delta t)$:
$$vec r'(t) = lim_(Delta t -> 0) (: (f(t + Delta t) - f(t))/(Delta t), (g(t + Delta t) - g(t))/(Delta t), (h(t + Delta t) - h(t))/(Delta t) :)$$

by the limit rule for vector functions (taking the limit of each component function):
$$vec r'(t) = (: lim_(Delta t -> 0) (f(t + Delta t) - f(t))/(Delta t), lim_(Delta t -> 0) (g(t + Delta t) - g(t))/(Delta t), lim_(Delta t -> 0) (h(t + Delta t) - h(t))/(Delta t) :)$$

since $f, g,$ and $h$ are differentiable functions, each of these limits exists and equals the derivative of the corresponding component function:
$$vec r'(t) = (: f'(t), g'(t), h'(t) :)$$

rewriting in standard basis vector notation:
$$vec r'(t) = (: f'(t), g'(t), h'(t) :) = f'(t) hat i + g'(t) hat j + h'(t) hat k quad "(proved)"$$
