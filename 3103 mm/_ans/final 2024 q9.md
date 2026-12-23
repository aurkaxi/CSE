# Final 2024 — Q9: 8086 Arithmetic & Flag Status (`ADD AX, BX` and `SUB AL, BL`)

**Question:** If `AX = 1001H`, `BX = 20FFH` and all flags are `0`, then perform the following operation and find the result with the status of flag bits (`CF`, `AF`, `SF`, `ZF`, `PF`, `OF`):
1. `ADD AX, BX`
2. `SUB AL, BL`

---

## 1. `ADD AX, BX` (`AX = 1001H`, `BX = 20FFH`)

1. **16-bit Binary Addition:**
   ```text
     0001 0000 0000 0001   (AX = 1001H)
   + 0010 0000 1111 1111   (BX = 20FFH)
   ---------------------
     0011 0001 0000 0000   (AX = 3100H)
   ```
   * Lower nibble ($D_0\text{–}D_3$): `0001 + 1111 = 1 0000` $\rightarrow$ carry $C_3 = 1$ into $D_4$.
   * Carry propagates through $D_4\text{–}D_7$ into $D_8$ ($C_7 = 1$), giving upper byte `10H + 20H + 1 = 31H`.
   * $C_{14} = 0$, $C_{15} = 0$.

2. **Result:** `AX = 3100H`

3. **Flag Status:**

| Flag | Value | Justification |
| :---: | :---: | :--- |
| **`CF`** | **`0`** | No carry out of MSB $D_{15}$ ($C_{15} = 0$). |
| **`AF`** | **`1`** | Carry generated from $D_3$ to $D_4$ ($C_3 = 1$). |
| **`SF`** | **`0`** | MSB $D_{15} = 0$ (positive result). |
| **`ZF`** | **`0`** | Result `3100H` $\neq 0000\text{H}$. |
| **`PF`** | **`1`** | Lower 8 bits (`00H = 0000 0000`) have **0** `1`-bits (even parity). |
| **`OF`** | **`0`** | $C_{15} \oplus C_{14} = 0 \oplus 0 = 0$ (no signed overflow). |

---

## 2. `SUB AL, BL` (from initial `AL = 01H`, `BL = FFH`)

1. **8-bit Binary Subtraction (`AL - BL`):**
   ```text
     0000 0001   (AL = 01H = 1 unsigned / +1 signed)
   - 1111 1111   (BL = FFH = 255 unsigned / -1 signed)
   -----------
     0000 0010   (AL = 02H = +2 signed)
   ```
   *(Via 2's complement addition: 2's complement of `FFH` is `01H`; `0000 0001 + 0000 0001 = 0000 0010`, with $C_6 = 0$, $C_7 = 0$.)*

2. **Result:** `AL = 02H` *(so `AX = 1002H`)*

3. **Flag Status:**

| Flag | Value | Justification |
| :---: | :---: | :--- |
| **`CF`** | **`1`** | Borrow required out of MSB $D_7$ ($01\text{H} < \text{FFH}$ unsigned; $\overline{C_7} = 1$). |
| **`AF`** | **`1`** | Borrow required from $D_4$ into $D_3$ (`0001 - 1111` in lower nibble). |
| **`SF`** | **`0`** | MSB $D_7 = 0$ (positive result). |
| **`ZF`** | **`0`** | Result `02H` $\neq 00\text{H}$. |
| **`PF`** | **`0`** | Result `0000 0010` has **1** `1`-bit (odd parity). |
| **`OF`** | **`0`** | $C_7 \oplus C_6 = 0 \oplus 0 = 0$ (signed check: $+1 - (-1) = +2 = 02\text{H}$, fits in $-80\text{H}$ to $+7\text{FH}$). |

*(Note: If `SUB AL, BL` were executed sequentially immediately after `ADD AX, BX` so `AL = 00H`, the result would be `AL = 01H` with `CF = 1, AF = 1, SF = 0, ZF = 0, PF = 0, OF = 0`.)*

---

### Navigation
* [[3103 mm/_que/_final 2024]]
* [[8086 flag operations]]
* [[8086 flag registers]]
