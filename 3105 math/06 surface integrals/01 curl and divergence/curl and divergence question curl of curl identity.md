---
type: question
source:
  - final 2022 Q8
method: expand curl(curl A) in Cartesian components using the del operator, add and subtract second-order x-derivatives in the i-component, apply Clairaut's Theorem, and combine all three components into grad(div A) - grad^2 A
---

# Question
Prove that $ul(grad) ^^ (ul(grad) ^^ ul(A)) = ul(grad)(ul(grad) . ul(A)) - grad^2 ul(A)$.

# Method
1. Write $vec A = A_1 vec i + A_2 vec j + A_3 vec k$ (with continuous second-order partial derivatives) and $grad = (del)/(del x) vec i + (del)/(del y) vec j + (del)/(del z) vec k$, where $^^$ denotes the cross product $xx$ and $.$ denotes the dot product $cdot$.
2. Compute $grad xx vec A$ using the $3 xx 3$ determinant formula for curl.
3. Compute $grad xx (grad xx vec A)$ and expand its $vec i$-component, adding and subtracting $(del^2 A_1)/(del x^2)$ and applying Clairaut's Theorem to rewrite it as $(del)/(del x)(grad cdot vec A) - grad^2 A_1$.
4. Repeat for the $vec j$- and $vec k$-components (by cyclic symmetry) and combine all three components to obtain $grad(grad cdot vec A) - grad^2 vec A$.

# Solution

Let $vec A = A_1 vec i + A_2 vec j + A_3 vec k$ be a vector field whose components have continuous second-order partial derivatives, and let $grad = (del)/(del x) vec i + (del)/(del y) vec j + (del)/(del z) vec k$. Here $^^$ denotes the cross product ($xx$) and $.$ denotes the dot product ($cdot$).

First, compute $grad xx vec A$:

$$
grad xx vec A &= |(vec i, vec j, vec k), ((del)/(del x), (del)/(del y), (del)/(del z)), (A_1, A_2, A_3)|

&= ((del A_3)/(del y) - (del A_2)/(del z)) vec i + ((del A_1)/(del z) - (del A_3)/(del x)) vec j + ((del A_2)/(del x) - (del A_1)/(del y)) vec k
$$

Next, compute $grad xx (grad xx vec A)$:

$grad xx (grad xx vec A) = |(vec i, vec j, vec k), ((del)/(del x), (del)/(del y), (del)/(del z)), ((del A_3)/(del y) - (del A_2)/(del z), (del A_1)/(del z) - (del A_3)/(del x), (del A_2)/(del x) - (del A_1)/(del y))|$

Expanding the $vec i$-component and adding and subtracting $(del^2 A_1)/(del x^2)$ (using Clairaut's Theorem for mixed partial derivatives):

$$
[grad xx (grad xx vec A)]_x &= (del)/(del y)((del A_2)/(del x) - (del A_1)/(del y)) - (del)/(del z)((del A_1)/(del z) - (del A_3)/(del x))

&= (del^2 A_2)/(del y del x) - (del^2 A_1)/(del y^2) - (del^2 A_1)/(del z^2) + (del^2 A_3)/(del z del x)

&= ((del^2 A_1)/(del x^2) + (del^2 A_2)/(del x del y) + (del^2 A_3)/(del x del z)) - ((del^2 A_1)/(del x^2) + (del^2 A_1)/(del y^2) + (del^2 A_1)/(del z^2))

&= (del)/(del x)((del A_1)/(del x) + (del A_2)/(del y) + (del A_3)/(del z)) - ((del^2)/(del x^2) + (del^2)/(del y^2) + (del^2)/(del z^2)) A_1

&= (del)/(del x)(grad cdot vec A) - grad^2 A_1
$$

Similarly, expanding the $vec j$- and $vec k$-components (by cyclic permutation of $(x, y, z)$ and $(A_1, A_2, A_3)$):

$$
[grad xx (grad xx vec A)]_y &= (del)/(del z)((del A_3)/(del y) - (del A_2)/(del z)) - (del)/(del x)((del A_2)/(del x) - (del A_1)/(del y))

&= (del)/(del y)(grad cdot vec A) - grad^2 A_2
$$

$$
[grad xx (grad xx vec A)]_z &= (del)/(del x)((del A_1)/(del z) - (del A_3)/(del x)) - (del)/(del y)((del A_3)/(del y) - (del A_2)/(del z))

&= (del)/(del z)(grad cdot vec A) - grad^2 A_3
$$

Combining all three components gives:

$$
grad xx (grad xx vec A) &= [(del)/(del x)(grad cdot vec A) vec i + (del)/(del y)(grad cdot vec A) vec j + (del)/(del z)(grad cdot vec A) vec k] - [(grad^2 A_1) vec i + (grad^2 A_2) vec j + (grad^2 A_3) vec k]

&= grad(grad cdot vec A) - grad^2 vec A
$$

Hence, $ul(grad) ^^ (ul(grad) ^^ ul(A)) = ul(grad)(ul(grad) . ul(A)) - grad^2 ul(A)$ (Proved).
