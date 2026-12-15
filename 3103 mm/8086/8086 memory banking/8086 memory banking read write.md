# 8086 Memory Banking: Read and Write Operations

## Bank Selection ($\overline{BHE}$ and $A_0$)
In 8086, **address lines $A_1\text{--}A_{19}$** select the memory location within the banks, while **$A_0$** (for the Even/Lower Bank) and **$\overline{BHE}$** (Bus High Enable, for the Odd/Higher Bank) select which bank(s) are enabled during a Read or Write operation:

| $\overline{BHE}$ | $A_0$ | Operation |
| :---: | :---: | :--- |
| **0** | **0** | Read / Write **16-bit** word from **both banks** (Even + Odd) |
| **0** | **1** | Read / Write **8-bit** byte from **higher (Odd) bank** |
| **1** | **0** | Read / Write **8-bit** byte from **lower (Even) bank** |
| **1** | **1** | **No Operation (Idle)** |

* **8-bit Read/Write at an Even Address ($A_0 = 0, \overline{BHE} = 1$):** Only the **Even (Lower) Bank** is selected, transferring the byte over the lower data bus ($D_0\text{--}D_7$).
* **8-bit Read/Write at an Odd Address ($A_0 = 1, \overline{BHE} = 0$):** Only the **Odd (Higher) Bank** is selected, transferring the byte over the higher data bus ($D_8\text{--}D_{15}$).
* **16-bit Read/Write ($A_0 = 0, \overline{BHE} = 0$):** Both **Even and Odd Banks** are selected simultaneously—the Even Bank handles the lower byte ($D_0\text{--}D_7$) and the Odd Bank handles the higher byte ($D_8\text{--}D_{15}$).

---

## Aligned Data vs. Misaligned Data (16-bit Access)

### 1. Aligned Data (Even-Addressed Word — 1 Bus Cycle)
* **Example:** Accessing locations **`24000H` and `24001H`** simultaneously.
* **How it works:** By ignoring $A_0$, both `24000H` (Even Bank) and `24001H` (Odd Bank) have the **exact same bit pattern on $A_1\text{--}A_{19}$**.
* Because locations are selected by $A_1\text{--}A_{19}$ while $A_0 = 0$ and $\overline{BHE} = 0$ enable both banks, both bytes are read or written **simultaneously in 1 bus cycle**.

### 2. Misaligned Data (Odd-Addressed Word — 2 Bus Cycles)
* **Example:** Accessing locations **`24001H` and `24002H`**.
* **How it works:** Even after ignoring $A_0$, `24001H` and `24002H` **do not have the same address on $A_1\text{--}A_{19}$**.
* Therefore, they cannot be accessed simultaneously and must be accessed in **2 bus cycles**:
  1. **Cycle 1:** Access the odd address (`24001H`) from the **Odd (Higher) Bank** ($\overline{BHE} = 0, A_0 = 1$).
  2. **Cycle 2:** Access the next even address (`24002H`) from the **Even (Lower) Bank** ($\overline{BHE} = 1, A_0 = 0$).

---

### Navigation
* [[8086 memory banking]]
