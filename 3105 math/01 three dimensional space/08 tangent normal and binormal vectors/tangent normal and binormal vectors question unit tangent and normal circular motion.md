---
type: question
source:
  - ct mec Q29
method: Differentiate r(t) and divide by its magnitude to get T(t), then differentiate T(t) and divide by its magnitude to get N(t).
---

# Question
Find $T$ and $N$ for the circular motion $r(t) = (cos 2t) hat i - (sin 2t) hat j$, where $T$ and $N$ are the unit tangent and normal vectors.

# Method
1. Compute the tangent vector $vec r'(t)$ and its magnitude $||vec r'(t)||$.
2. Find the unit tangent vector using $vec T(t) = (vec r'(t))/(||vec r'(t)||)$.
3. Compute $vec T'(t)$ and its magnitude $||vec T'(t)||$.
4. Find the unit normal vector using $vec N(t) = (vec T'(t))/(||vec T'(t)||)$.

# Solution
**Given:**
$$vec r(t) = (cos 2t) hat i - (sin 2t) hat j$$

### 1. Find the Unit Tangent Vector $vec T(t)$
Differentiate $vec r(t)$ component-by-component:
$$vec r'(t) = (-2 sin 2t) hat i - (2 cos 2t) hat j$$

Find the magnitude of $vec r'(t)$:
$$||vec r'(t)|| = sqrt((-2 sin 2t)^2 + (-2 cos 2t)^2) = sqrt(4 sin^2 2t + 4 cos^2 2t) = sqrt(4(sin^2 2t + cos^2 2t)) = sqrt(4) = 2$$

Divide $vec r'(t)$ by its magnitude:
$$vec T(t) = (vec r'(t))/(||vec r'(t)||) = ((-2 sin 2t) hat i - (2 cos 2t) hat j)/2 = (-sin 2t) hat i - (cos 2t) hat j$$

### 2. Find the Unit Normal Vector $vec N(t)$
Differentiate $vec T(t)$ component-by-component:
$$vec T'(t) = (-2 cos 2t) hat i + (2 sin 2t) hat j$$

Find the magnitude of $vec T'(t)$:
$$||vec T'(t)|| = sqrt((-2 cos 2t)^2 + (2 sin 2t)^2) = sqrt(4 cos^2 2t + 4 sin^2 2t) = sqrt(4(cos^2 2t + sin^2 2t)) = sqrt(4) = 2$$

Divide $vec T'(t)$ by its magnitude:
$$vec N(t) = (vec T'(t))/(||vec T'(t)||) = ((-2 cos 2t) hat i + (2 sin 2t) hat j)/2 = (-cos 2t) hat i + (sin 2t) hat j$$

**Answer:**
- $vec T(t) = (-sin 2t) hat i - (cos 2t) hat j$
- $vec N(t) = (-cos 2t) hat i + (sin 2t) hat j$
