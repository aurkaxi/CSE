---
type: question
source:
  - ct niter Q4
  - final 2024 Q3
method: differentiate vec r(t) to get vec v(t) and vec a(t); use vec r . vec v = 0 for perpendicularity, vec a = -omega^2 vec r for direction and magnitude, and the determinant for vec r xx vec v.
---

# question
a particle moves so that its position vector is given by $vec r = cos(omega t) hat i + sin(omega t) hat j$ where $omega$ is a constant. verify that:
1. the velocity $vec v$ of the particle is perpendicular to $vec r$,
2. the acceleration $vec a$ is directed toward the origin and has magnitude proportional to the distance from the origin, and
3. $vec r xx vec v =$ a constant vector.

# method
compute $vec v(t) = vec r'(t)$ and $vec a(t) = vec r''(t)$ component by component. then:
1. show $vec r . vec v = 0$ (orthogonal vectors have dot product zero).
2. factor $vec a(t)$ as $-omega^2 vec r(t)$ to see its direction is opposite to $vec r$ (toward the origin) and $||vec a|| = omega^2 ||vec r||$.
3. evaluate $vec r xx vec v$ with the 3x3 determinant and simplify using $cos^2(omega t) + sin^2(omega t) = 1$.

# solution
**given:**
- position vector: $vec r(t) = cos(omega t) hat i + sin(omega t) hat j = (: cos(omega t), sin(omega t), 0 :)$, where $omega$ is a constant.

differentiating component by component gives the velocity and acceleration vectors:
$$vec v(t) = vec r'(t) = -omega sin(omega t) hat i + omega cos(omega t) hat j = (: -omega sin(omega t), omega cos(omega t), 0 :)$$
$$vec a(t) = vec v'(t) = vec r''(t) = -omega^2 cos(omega t) hat i - omega^2 sin(omega t) hat j$$

### 1. velocity $vec v$ is perpendicular to $vec r$
take the dot product $vec r . vec v$:
$$vec r . vec v = (cos(omega t))(-omega sin(omega t)) + (sin(omega t))(omega cos(omega t))$$
$$= -omega sin(omega t) cos(omega t) + omega sin(omega t) cos(omega t) = 0$$

since $vec r . vec v = 0$, the velocity vector $vec v$ is perpendicular (orthogonal) to the position vector $vec r$.

### 2. acceleration $vec a$ is directed toward the origin and has magnitude proportional to the distance from the origin
factor $-omega^2$ out of $vec a(t)$:
$$vec a(t) = -omega^2 (cos(omega t) hat i + sin(omega t) hat j) = -omega^2 vec r(t)$$

- **direction:** since $omega^2 >= 0$ and $vec r(t)$ points from the origin to the particle, $-omega^2 vec r(t)$ points in the opposite direction—directly toward the origin.
- **magnitude:** taking the magnitude of both sides gives
  $$||vec a|| = ||-omega^2 vec r|| = omega^2 ||vec r||$$
  where $||vec r||$ is the distance of the particle from the origin (and $omega^2$ is constant), so $||vec a||$ is proportional to the distance from the origin.

### 3. $vec r xx vec v$ is a constant vector
compute the cross product using the 3x3 determinant:
$$vec r xx vec v = |(hat i, hat j, hat k), (cos(omega t), sin(omega t), 0), (-omega sin(omega t), omega cos(omega t), 0)|$$

expanding by cofactors:
$$vec r xx vec v = (0 - 0) hat i - (0 - 0) hat j + (cos(omega t)(omega cos(omega t)) - sin(omega t)(-omega sin(omega t))) hat k$$
$$= omega (cos^2(omega t) + sin^2(omega t)) hat k = omega hat k$$

since $omega$ is a constant and $hat k$ is a constant unit vector, $vec r xx vec v = omega hat k$ is a constant vector.
