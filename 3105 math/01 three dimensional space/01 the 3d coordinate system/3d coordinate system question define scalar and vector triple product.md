---
type: question
source:
  - final 2022 Q4
method: define
---

# Question
Define Scalar triple product and vector triple product.

# Solution
**Let:**
- $\vec{a} = \langle a_1, a_2, a_3 \rangle$, $\vec{b} = \langle b_1, b_2, b_3 \rangle$, and $\vec{c} = \langle c_1, c_2, c_3 \rangle$ be three vectors in $\mathbb{R}^3$ (three-dimensional space).

### 1. Scalar Triple Product
The **scalar triple product** of $\vec{a}$, $\vec{b}$, and $\vec{c}$ is the dot product of $\vec{a}$ with the cross product $\vec{b} \times \vec{c}$, denoted $\vec{a} \cdot (\vec{b} \times \vec{c})$ or $[\vec{a}\;\vec{b}\;\vec{c}]$. It produces a **scalar** quantity.

$$\vec{a} \cdot (\vec{b} \times \vec{c}) = (\vec{a} \times \vec{b}) \cdot \vec{c} = \begin{vmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ c_1 & c_2 & c_3 \end{vmatrix}$$

- **Geometric meaning:** $|\vec{a} \cdot (\vec{b} \times \vec{c})|$ gives the volume of the parallelepiped determined by the three vectors $\vec{a}$, $\vec{b}$, and $\vec{c}$ (and equals $0$ if and only if the three vectors are coplanar).

### 2. Vector Triple Product
The **vector triple product** of $\vec{a}$, $\vec{b}$, and $\vec{c}$ is the cross product of $\vec{a}$ with the cross product $\vec{b} \times \vec{c}$, denoted $\vec{a} \times (\vec{b} \times \vec{c})$. It produces a **vector** quantity.

By the **BAC–CAB** identity:
$$\vec{a} \times (\vec{b} \times \vec{c}) = (\vec{a} \cdot \vec{c})\vec{b} - (\vec{a} \cdot \vec{b})\vec{c}$$

- **Geometric meaning:** $\vec{a} \times (\vec{b} \times \vec{c})$ is orthogonal to both $\vec{a}$ and $(\vec{b} \times \vec{c})$, and therefore lies in the plane spanned by $\vec{b}$ and $\vec{c}$.
