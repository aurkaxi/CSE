---
type: question
source:
  - final 2023 Q6
method: expand grad xx (grad Phi) using the curl determinant formula, and apply Clairaut's Theorem
---

# Question
Prove $grad xx (grad Phi) = vec 0$.

# Method
1. Assume $Phi(x, y, z)$ has continuous second-order partial derivatives and write $grad Phi = Phi_x vec i + Phi_y vec j + Phi_z vec k$, where $Phi_x = (del Phi)/(del x)$, $Phi_y = (del Phi)/(del y)$, and $Phi_z = (del Phi)/(del z)$.
2. Compute $curl(grad Phi) = grad xx (grad Phi)$ using the $3 xx 3$ determinant formula for the curl.
3. Apply Clairaut's Theorem ($Phi_(xy) = Phi_(yx)$, $Phi_(xz) = Phi_(zx)$, $Phi_(yz) = Phi_(zy)$) to show that every component vanishes, giving $vec 0$.

# Solution
Let $Phi(x, y, z)$ be a scalar function with continuous second-order partial derivatives. Its gradient vector is:

$$
grad Phi &= Phi_x vec i + Phi_y vec j + Phi_z vec k

&= (del Phi)/(del x) vec i + (del Phi)/(del y) vec j + (del Phi)/(del z) vec k
$$

Taking the curl of $grad Phi$:

$$
grad xx (grad Phi) &= |( vec i, vec j, vec k ), ( del/(del x), del/(del y), del/(del z) ), ( (del Phi)/(del x), (del Phi)/(del y), (del Phi)/(del z) )|

&= (del/(del y)((del Phi)/(del z)) - del/(del z)((del Phi)/(del y))) vec i + (del/(del z)((del Phi)/(del x)) - del/(del x)((del Phi)/(del z))) vec j + (del/(del x)((del Phi)/(del y)) - del/(del y)((del Phi)/(del x))) vec k

&= ((del^2 Phi)/(del y del z) - (del^2 Phi)/(del z del y)) vec i + ((del^2 Phi)/(del z del x) - (del^2 Phi)/(del x del z)) vec j + ((del^2 Phi)/(del x del y) - (del^2 Phi)/(del y del x)) vec k
$$

Since $Phi$ has continuous second-order partial derivatives, Clairaut's Theorem gives:

$$
Phi_(zy) &= (del^2 Phi)/(del y del z) = (del^2 Phi)/(del z del y) = Phi_(yz)

Phi_(xz) &= (del^2 Phi)/(del z del x) = (del^2 Phi)/(del x del z) = Phi_(zx)

Phi_(yx) &= (del^2 Phi)/(del x del y) = (del^2 Phi)/(del y del x) = Phi_(xy)
$$

Substituting these into the curl expression yields:

$$
grad xx (grad Phi) &= 0 vec i + 0 vec j + 0 vec k

&= vec 0
$$

Therefore, $grad xx (grad Phi) = vec 0$ (Proved).

