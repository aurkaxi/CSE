# CT SAIC — Q4: `MOV AX, [BX+SI+08H]`

**Question:** The contents of the registers are `DS = 2000H`, `BX = 0300H`, `SI = 0050H`, and the displacement is `08H`. For the instruction `MOV AX, [BX+SI+08H]`, identify the addressing mode used and calculate the physical address of the source operand.

---

## 1. Addressing Mode Used
* **Based Indexed with Displacement Addressing Mode**
* **Reason:** The effective (offset) address of the source operand `[BX+SI+08H]` is calculated as the sum of a **Base register (`BX`)**, an **Index register (`SI`)**, and an **8-bit displacement (`08H`)**.
* Because the base register is `BX`, the active segment is the **Data Segment (`DS`)**.

---

## 2. Physical Address Calculation

### Step 1: Calculate the Effective Address (Offset)
$$\text{Effective Address (EA)} = \text{BX} + \text{SI} + \text{Displacement}$$
$$\text{EA} = 0300\text{H} + 0050\text{H} + 08\text{H} = 0358\text{H}$$

### Step 2: Calculate the 20-Bit Physical Address (PA)
$$\text{PA} = (\text{DS} \times 10\text{H}) + \text{EA}$$
$$\text{PA} = (2000\text{H} \times 10\text{H}) + 0358\text{H}$$
$$\text{PA} = 20000\text{H} + 0358\text{H} = 20358\text{H}$$

* **Physical Address of the source operand:** **`20358H`** (since `AX` is a 16-bit register, `AL` is loaded from `20358H` and `AH` is loaded from `20359H`).

---

### Navigation
* [[_ct saic]]
* [[8086 addressing modes]]
