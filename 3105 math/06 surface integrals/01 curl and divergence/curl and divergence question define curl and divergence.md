---
type: question
source:
  - ct niter Q2
  - final 2022 Q16
  - final 2024 Q4
  - ct mec Q19
  - final 2022 Q7
method: state the definition, del-operator form, physical interpretation, and key properties of both divergence and curl
---

# Question
- [ct mec Q19] Write short notes and physical properties of (i) Divergence, (ii) Curl.
- [ct niter Q2] Define Divergence and Curl.
- [final 2022 Q16] Define Curl and Divergence of the vector field.
- [final 2024 Q4] Describe Divergence and Curl.
- [final 2022 Q7] Short note: curl of a vector function.

# Method
1. Define the $grad$ operator $grad = (del)/(del x) vec i + (del)/(del y) vec j + (del)/(del z) vec k$ for a vector field $vec F = P vec i + Q vec j + R vec k$ with continuous partial derivatives.
2. For **(i) Divergence**, state its formula, dot-product form $grad cdot vec F$, physical interpretation for fluid flow (including incompressible fields), and key properties.
3. For **(ii) Curl**, state its formula, $3 xx 3$ determinant form $grad xx vec F$, physical interpretation for fluid rotation (including irrotational fields), and key properties.

# Solution

Let $vec F = P vec i + Q vec j + R vec k$ be a vector field whose components have continuous first-order partial derivatives, and let the $grad$ operator be:

$ grad = (del)/(del x) vec i + (del)/(del y) vec j + (del)/(del z) vec k $

---

### (i) Divergence

**Definition:**
The **divergence** of $vec F$ is a scalar function defined by:

$ div vec F = P_x + Q_y + R_z = (del P)/(del x) + (del Q)/(del y) + (del R)/(del z) $

In terms of the $grad$ operator, divergence is the dot product:

$ div vec F = grad cdot vec F $

**Physical Properties & Interpretation:**
1. **Fluid flow interpretation:** If $vec F$ represents the velocity field of a flowing fluid, then $div vec F$ represents the **net rate of change of the mass of the fluid flowing from the point $(x, y, z)$ per unit volume** (the tendency of the fluid to diverge from a point).
2. **Incompressible field:** If $div vec F = 0$ everywhere, the vector field $vec F$ is called **incompressible** (or **solenoidal**).
3. **Divergence of a curl:** For any vector field $vec F$ with continuous second-order partial derivatives, $div(curl vec F) = 0$.
4. **Relation to the Laplace operator:** $div(grad f) = grad cdot grad f = f_(x x) + f_(yy) + f_(zz) = grad^2 f$.
5. **Vector form of Green's Theorem (flux form):** $oint_C vec F cdot vec n ds = int int_D div vec F dA$, where $vec n$ is the outward unit normal to $C$.

---

### (ii) Curl

**Definition:**
The **curl** of $vec F$ is a vector field defined by:

$$
curl vec F &= (R_y - Q_z) vec i + (P_z - R_x) vec j + (Q_x - P_y) vec k

&= ((del R)/(del y) - (del Q)/(del z)) vec i + ((del P)/(del z) - (del R)/(del x)) vec j + ((del Q)/(del x) - (del P)/(del y)) vec k
$$

In terms of the $grad$ operator, curl is the cross product:

$ curl vec F = grad xx vec F = |( vec i, vec j, vec k ), ( (del)/(del x), (del)/(del y), (del)/(del z) ), ( P, Q, R )| $

**Physical Properties & Interpretation:**
1. **Fluid flow interpretation:** If $vec F$ represents the velocity field of a flowing fluid, then $curl vec F$ represents the **tendency of particles at the point $(x, y, z)$ to rotate about the axis that points in the direction of $curl vec F$**.
2. **Irrotational field:** If $curl vec F = vec 0$ everywhere, the fluid is called **irrotational**.
3. **Curl of a gradient:** If $f(x, y, z)$ has continuous second-order partial derivatives, then $curl(grad f) = vec 0$.
4. **Conservative vector fields:**
   - If $vec F$ is a conservative vector field, then $curl vec F = vec 0$.
   - Conversely, if $vec F$ is defined on all of $RR^3$ with continuous first-order partial derivatives and $curl vec F = vec 0$, then $vec F$ is a conservative vector field.
5. **Vector form of Green's Theorem (circulation form):** $oint_C vec F cdot d vec r = int int_D (curl vec F) cdot vec k dA$, where $vec k$ is the standard unit vector in the positive $z$-direction.