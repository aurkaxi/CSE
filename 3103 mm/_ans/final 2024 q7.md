# Final 2024 — Q7: Flag Derivation (`CMP AL, FFh` and `INC AL`)

**Question:** Derive the contents of the Flags (`CF`, `PF`, `ZF`, `OF`) register of 8086 microprocessor upon executing the following instructions:
1. `CMP AL, FFh` ; Assume `AL` initially contains `FFh`.
2. `INC AL` ; Assume `AL` initially contains `FFh`.

---

## 1. `CMP AL, FFh` (with `AL = FFh`)

* **Operation:** `CMP` internally computes `AL - FFh` (`FFh - FFh`) without storing the result (`AL` remains `FFh`), and updates the status flags.
* **Binary Calculation:**
  ```text
    1111 1111   (AL = FFh = 255 unsigned / -1 signed)
  - 1111 1111   (FFh = 255 unsigned / -1 signed)
  -----------
    0000 0000   (00h = 0)
  ```
  *(Via 2's complement addition: `1111 1111 + 0000 0001 = 1 0000 0000`, where $C_6 = 1$ and $C_7 = 1$.)*

### Flag Status
| Flag | Value | Justification |
| :---: | :---: | :--- |
| **`CF`** | **`0`** | No borrow out of MSB $D_7$ ($\text{FFh} \ge \text{FFh}$, or $\overline{C_7} = 0$). |
| **`PF`** | **`1`** | Result `0000 0000` has **0** `1`-bits (even parity). |
| **`ZF`** | **`1`** | Result of the internal subtraction is **`00h`** (zero). |
| **`OF`** | **`0`** | $C_7 \oplus C_6 = 1 \oplus 1 = 0$ (signed check: $-1 - (-1) = 0$, which fits within $-80\text{H}$ to $+7\text{FH}$). |

---

## 2. `INC AL` (with `AL = FFh`)

* **Operation:** `INC AL` adds `1` to `AL` (`AL ← AL + 1`) and stores the result back in `AL`.
  * **Important Rule:** `INC` does **not** affect the Carry Flag (`CF`).
* **Binary Calculation:**
  ```text
  Carry:  1 1111 1110
            1111 1111   (AL = FFh = -1 signed)
          + 0000 0001   (+1)
          -----------
  Result: 1 0000 0000   (AL = 00h = 0)
  ```
  * Carries: $C_6 = 1$ and $C_7 = 1$.

### Flag Status
| Flag | Value | Justification |
| :---: | :---: | :--- |
| **`CF`** | **Unchanged** | `INC` never modifies the Carry Flag (retains its previous value). |
| **`PF`** | **`1`** | Result `0000 0000` has **0** `1`-bits (even parity). |
| **`ZF`** | **`1`** | Result in `AL` is **`00h`** (zero). |
| **`OF`** | **`0`** | $C_7 \oplus C_6 = 1 \oplus 1 = 0$ (signed check: $-1 + 1 = 0$, which fits within $-80\text{H}$ to $+7\text{FH}$). |

---

### Navigation
* [[3103 mm/_que/_final 2024]]
* [[8086 flag operations]]
* [[8086 flag registers]]
