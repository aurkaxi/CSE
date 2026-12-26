---
type: question
source:
  - final 2022 Q8
method: expand curl(curl A) in Cartesian components using the del operator, add and subtract second-order x-derivatives in the i-component, apply Clairaut's Theorem, and combine all three components into grad(div A) - grad^2 A
---
# Question
Prove that $ul grad ^^ (ul grad ^^ ul A) = ul grad (ul grad . ul A) - grad^2 ul A$.

# Method
1. Write $ul A$ in component form.
2. Find $ul grad ^^ ul A$ using a determinant.
3. Take the curl of the result and simplify the $ul i$ component by adding and subtracting $(del^2 A_1)/(del x^2)$.
4. Write the other two components similarly and combine all three.

# Solution
Let $ul A = A_1 ul i + A_2 ul j + A_3 ul k$, where $A_1, A_2, A_3$ have continuous second order partial derivatives.

$$
ul grad ^^ ul A & = det[ul i, ul j, ul k; del/(del x), del/(del y), del/(del z); A_1, A_2, A_3]

& = ((del A_3)/(del y) - (del A_2)/(del z)) ul i + ((del A_1)/(del z) - (del A_3)/(del x)) ul j + ((del A_2)/(del x) - (del A_1)/(del y)) ul k
$$

Now,

$$
ul grad ^^ (ul grad ^^ ul A) = det[ul i, ul j, ul k; del/(del x), del/(del y), del/(del z); (del A_3)/(del y) - (del A_2)/(del z), (del A_1)/(del z) - (del A_3)/(del x), (del A_2)/(del x) - (del A_1)/(del y)]
$$

The $ul i$ component is:

$$
& del/(del y) ((del A_2)/(del x) - (del A_1)/(del y)) - del/(del z) ((del A_1)/(del z) - (del A_3)/(del x))

& = (del^2 A_2)/(del y del x) - (del^2 A_1)/(del y^2) - (del^2 A_1)/(del z^2) + (del^2 A_3)/(del z del x)

& = ((del^2 A_1)/(del x^2) + (del^2 A_2)/(del x del y) + (del^2 A_3)/(del x del z)) - ((del^2 A_1)/(del x^2) + (del^2 A_1)/(del y^2) + (del^2 A_1)/(del z^2))

& = del/(del x) ((del A_1)/(del x) + (del A_2)/(del y) + (del A_3)/(del z)) - grad^2 A_1

& = del/(del x) (ul grad . ul A) - grad^2 A_1
$$

Similarly, the $ul j$ and $ul k$ components are:

$$
del/(del y) (ul grad . ul A) - grad^2 A_2

del/(del z) (ul grad . ul A) - grad^2 A_3
$$

Combining all three components:

$$
ul grad ^^ (ul grad ^^ ul A) & = (ul i del/(del x) + ul j del/(del y) + ul k del/(del z)) (ul grad . ul A) - grad^2 (A_1 ul i + A_2 ul j + A_3 ul k)

& = ul grad (ul grad . ul A) - grad^2 ul A

& "(Proved)"
$$