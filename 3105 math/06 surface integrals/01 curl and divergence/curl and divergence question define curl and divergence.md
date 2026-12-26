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
* [ct mec Q19] Write short notes and physical properties of (i) Divergence, (ii) Curl.
* [ct niter Q2] Define Divergence and Curl.
* [final 2022 Q16] Define Curl and Divergence of the vector field.
* [final 2024 Q4] Describe Divergence and Curl.
* [final 2022 Q7] Short note: curl of a vector function.

# Method
1. Define the operator $grad$ and take a vector field $vec F = P vec i + Q vec j + R vec k$.
2. For divergence, give the definition, physical meaning and properties.
3. For curl, give the definition, physical meaning and properties.

# Solution
Let $vec F = P vec i + Q vec j + R vec k$ be a vector field whose components have continuous first order partial derivatives, and let

$$
grad = del/(del x) vec i + del/(del y) vec j + del/(del z) vec k
$$

## (i) Divergence

**Definition:** The divergence of $vec F$ is the scalar function

$$
"div " vec F = grad . vec F = (del P)/(del x) + (del Q)/(del y) + (del R)/(del z)
$$

**Physical properties:**

1. **Fluid flow:** If $vec F$ is the velocity field of a fluid, $"div " vec F$ is the net rate of change of the mass of fluid flowing from the point $(x, y, z)$ per unit volume.
2. **Incompressible field:** If $"div " vec F = 0$ everywhere, $vec F$ is called incompressible (solenoidal).
3. **Divergence of a curl:** If $vec F$ has continuous second order partial derivatives, then $"div " ("curl " vec F) = 0$.
4. **Laplace operator:** $"div " (grad f) = f_(x x) + f_(yy) + f_(zz) = grad^2 f$
5. **Green's theorem (flux form):** $oint_C vec F . vec n ds = int int_D "div " vec F dA$, where $vec n$ is the outward unit normal to $C$.

## (ii) Curl

**Definition:** The curl of $vec F$ is the vector field

$$
"curl " vec F & = grad xx vec F

& = det[vec i, vec j, vec k; del/(del x), del/(del y), del/(del z); P, Q, R]

& = ((del R)/(del y) - (del Q)/(del z)) vec i + ((del P)/(del z) - (del R)/(del x)) vec j + ((del Q)/(del x) - (del P)/(del y)) vec k
$$

**Physical properties:**

1. **Fluid flow:** If $vec F$ is the velocity field of a fluid, $"curl " vec F$ shows the tendency of particles at $(x, y, z)$ to rotate about an axis in the direction of $"curl " vec F$.
2. **Irrotational field:** If $"curl " vec F = vec 0$ everywhere, the flow is called irrotational.
3. **Curl of a gradient:** If $f$ has continuous second order partial derivatives, then $"curl " (grad f) = vec 0$.
4. **Conservative fields:** If $vec F$ is conservative, then $"curl " vec F = vec 0$. Conversely, if $vec F$ is defined on all of $RR^3$, has continuous first order partial derivatives and $"curl " vec F = vec 0$, then $vec F$ is conservative.
5. **Green's theorem (circulation form):** $oint_C vec F . d vec r = int int_D ("curl " vec F) . vec k dA$, where $vec k$ is the unit vector in the positive $z$ direction.