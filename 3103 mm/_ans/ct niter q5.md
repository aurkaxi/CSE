# Physical Address Calculation (`_ct niter.md` Q5)

> [!question]
> Calculate the physical address for the given values as follows:
> 1. `CS = 2000H` and `IP = 1000H`
> 2. `DS = 3000H` and `Offset = 2500H`

---

## Formula

In the 8086 microprocessor, the Bus Interface Unit (BIU) forms the 20-bit Physical Address by shifting the 16-bit Segment Address left by 4 bits (multiplying by `10H`, i.e., appending `0H` to the LSBs) and adding the 16-bit Offset Address:

$$\text{Physical Address (PA)} = \text{Segment Address} \times 10\text{H} + \text{Offset Address}$$

---

## 1. `CS = 2000H` and `IP = 1000H`

* **Segment:** Code Segment (`CS = 2000H` holds the 16-bit base address; `IP = 1000H` holds the 16-bit offset)
* **Logical (Virtual) Address:** `2000H : 1000H`
* **Step 1 — Convert `CS` to 20-bit base address:**
  $$2000\text{H} \times 10\text{H} = 20000\text{H}$$
* **Step 2 — Add the offset (`IP`):**
  ```text
    20000H
  +  1000H
  --------
    21000H
  ```

$$\textbf{Physical Address} = \mathbf{21000\text{H}}$$

---

## 2. `DS = 3000H` and `Offset = 2500H`

* **Segment:** Data Segment (`DS = 3000H` holds the 16-bit base address; `Offset = 2500H`)
* **Logical (Virtual) Address:** `3000H : 2500H`
* **Step 1 — Convert `DS` to 20-bit base address:**
  $$3000\text{H} \times 10\text{H} = 30000\text{H}$$
* **Step 2 — Add the offset:**
  ```text
    30000H
  +  2500H
  --------
    32500H
  ```

$$\textbf{Physical Address} = \mathbf{32500\text{H}}$$

---

### Navigation
* [[8086 memory segmentation]]
* [[3103 mm/_que/_ct niter]]
