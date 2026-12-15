# CT SAIC — Q5: 16-Bit Read from `30016H`

**Question:** A 16-bit word is to be read from memory starting at physical address `30016H`. State whether this is an aligned or misaligned word access, and give the values of `BHE` and `A0`, along with the bytes fetched, in each required bus cycle.

---

## 1. Aligned or Misaligned Word Access?
* **Aligned word access**
* **Reason:** The starting physical address **`30016H`** ends in `6` (binary `0110`), so its least significant bit is $A_0 = 0$ (**even address**).
* The 16-bit word occupies two consecutive locations: **`30016H`** (Even Bank) and **`30017H`** (Odd Bank).
* Ignoring $A_0$, both `30016H` (`0011 0000 0000 0001 0110`) and `30017H` (`0011 0000 0000 0001 0111`) have the **exact same bit pattern on $A_1\text{--}A_{19}$**. Therefore, both bytes are read simultaneously in **1 bus cycle**.

---

## 2. Bus Cycle Details

| Bus Cycle | $\overline{BHE}$ | $A_0$ | Banks Enabled | Bytes Fetched |
| :---: | :---: | :---: | :--- | :--- |
| **Cycle 1** | **`0`** | **`0`** | Both **Even (Lower) Bank** and **Odd (Higher) Bank** | **Lower byte** from **`30016H`** (via $D_0\text{--}D_7$) and **higher byte** from **`30017H`** (via $D_8\text{--}D_{15}$) |

---

### Navigation
* [[_ct saic]]
* [[8086 memory banking]]
* [[8086 memory banking read write]]
