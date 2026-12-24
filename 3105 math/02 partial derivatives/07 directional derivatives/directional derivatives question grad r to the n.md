---
type: question
source:
  - ct niter Q2
  - final 2024 Q4
method: write r = sqrt(x^2 + y^2 + z^2) = ||vec r||, compute partial derivatives of r^n via the chain rule, and factor out n r^(n-2) to recover vec r
---

# Question
Show that $grad r^n = n r^(n-2) vec r$.

# Method
1. Express the position vector $vec r = x vec i + y vec j + z vec k$ and its magnitude $r = ||vec r|| = sqrt(x^2 + y^2 + z^2)$.
2. Compute the first-order partial derivatives $r_x = (del r)/(del x)$, $r_y = (del r)/(del y)$, and $r_z = (del r)/(del z)$ (or differentiate $r^n = (x^2 + y^2 + z^2)^(n/2)$ directly).
3. Apply the chain rule to find $(del (r^n))/(del x)$, $(del (r^n))/(del y)$, and $(del (r^n))/(del z)$, substitute into $grad r^n = (del (r^n))/(del x) vec i + (del (r^n))/(del y) vec j + (del (r^n))/(del z) vec k$, and factor out $n r^(n-2)$.

# Solution
Let the position vector be:
$$vec r = x vec i + y vec j + z vec k$$
with magnitude:
$$r = ||vec r|| = sqrt(x^2 + y^2 + z^2) = (x^2 + y^2 + z^2)^(1/2)$$

First, compute the partial derivatives of $r$ with respect to $x$, $y$, and $z$:
$$r_x = (del r)/(del x) = 1/2 (x^2 + y^2 + z^2)^(-1/2) (2x) = x / sqrt(x^2 + y^2 + z^2) = x / r$$
$$r_y = (del r)/(del y) = 1/2 (x^2 + y^2 + z^2)^(-1/2) (2y) = y / sqrt(x^2 + y^2 + z^2) = y / r$$
$$r_z = (del r)/(del z) = 1/2 (x^2 + y^2 + z^2)^(-1/2) (2z) = z / sqrt(x^2 + y^2 + z^2) = z / r$$

Now compute the partial derivatives of $r^n$ using the chain rule:
$$(r^n)_x = (del (r^n))/(del x) = n r^(n-1) (del r)/(del x) = n r^(n-1) (x / r) = n r^(n-2) x$$
$$(r^n)_y = (del (r^n))/(del y) = n r^(n-1) (del r)/(del y) = n r^(n-1) (y / r) = n r^(n-2) y$$
$$(r^n)_z = (del (r^n))/(del z) = n r^(n-1) (del r)/(del z) = n r^(n-1) (z / r) = n r^(n-2) z$$

Substitute these into the definition of the gradient:
$$grad r^n = (del (r^n))/(del x) vec i + (del (r^n))/(del y) vec j + (del (r^n))/(del z) vec k$$
$$grad r^n = n r^(n-2) x vec i + n r^(n-2) y vec j + n r^(n-2) z vec k$$
$$grad r^n = n r^(n-2) (x vec i + y vec j + z vec k) = n r^(n-2) vec r$$
