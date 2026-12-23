---
type: question
source:
  - ct mec Q17
method: Compute the dot product A . B and squared magnitude ||vec B||^2, then apply proj_(vec B) vec A = ((vec A . vec B)/(||vec B||^2)) vec B.
---

# Question
Find the projection of the vector $A = hat i - 2 hat j + hat k$ on the vector $B = 4 hat i - 4 hat j + 7 hat k$.

# Method
Use the vector projection formula $"proj"_(vec B) vec A = (vec A . vec B)/(||vec B||^2) vec B$.

# Solution
**Given:**
- $vec A = hat i - 2 hat j + hat k = (: 1, -2, 1 :)$ (vector being projected)
- $vec B = 4 hat i - 4 hat j + 7 hat k = (: 4, -4, 7 :)$ (vector being projected onto)

**Let:**
- $"proj"_(vec B) vec A$ be the vector projection of $vec A$ onto $vec B$

Compute the dot product $vec A . vec B$:
$$vec A . vec B = (1)(4) + (-2)(-4) + (1)(7) = 4 + 8 + 7 = 19$$

Compute the squared magnitude $||vec B||^2$:
$$||vec B||^2 = 4^2 + (-4)^2 + 7^2 = 16 + 16 + 49 = 81$$

Apply the vector projection formula from Paul's Notes:
$$"proj"_(vec B) vec A = (vec A . vec B)/(||vec B||^2) vec B = 19/81 (4 hat i - 4 hat j + 7 hat k) = 76/81 hat i - 76/81 hat j + 133/81 hat k$$

(Note: The corresponding scalar projection is $"comp"_(vec B) vec A = (vec A . vec B)/(||vec B||) = 19/9$.)
