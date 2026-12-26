---
type: question
source:
  - ct mec Q6
method: write omega and r in component form, compute v = omega xx r via cross product, then compute curl v = nabla xx v to show curl v = 2 omega
---
# Question
If $vec v = vec omega xx vec r$, prove that $vec omega = 1/2 "curl " vec v$, where $vec omega$ is a constant vector.

# Method
1. Write $vec omega$ and $vec r$ in component form.
2. Find $vec v = vec omega xx vec r$ using a determinant.
3. Find $"curl " vec v = grad xx vec v$ using a determinant.

# Solution
Let $vec r = x vec i + y vec j + z vec k$ and $vec omega = omega_1 vec i + omega_2 vec j + omega_3 vec k$, where $omega_1, omega_2, omega_3$ are constants.

$$
vec v & = vec omega xx vec r

& = det[vec i, vec j, vec k; omega_1, omega_2, omega_3; x, y, z]

& = (omega_2 z - omega_3 y) vec i + (omega_3 x - omega_1 z) vec j + (omega_1 y - omega_2 x) vec k
$$

Now,

$$
"curl " vec v & = grad xx vec v

& = det[vec i, vec j, vec k; del/(del x), del/(del y), del/(del z); omega_2 z - omega_3 y, omega_3 x - omega_1 z, omega_1 y - omega_2 x]

& = (omega_1 + omega_1) vec i + (omega_2 + omega_2) vec j + (omega_3 + omega_3) vec k

& = 2 (omega_1 vec i + omega_2 vec j + omega_3 vec k)

& = 2 vec omega
$$

$$
:. vec omega = 1/2 "curl " vec v

"(Proved)"
$$