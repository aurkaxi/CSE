# 8086 Flag Register Operations (Addition & Subtraction)

The 8086 Flag Register is a 16-bit register containing **6 status flags** (`CF`, `PF`, `AF`, `ZF`, `SF`, `OF`) that are automatically updated by the ALU after arithmetic operations such as `ADD` and `SUB`, and **3 control flags** (`TF`, `IF`, `DF`).

---

## Quick Flag Rules (8-Bit & 16-Bit)

| Flag | Bit | Set (`= 1`) When | Reset (`= 0`) When |
| :--- | :---: | :--- | :--- |
| **CF** (Carry) | `D0` | Carry out of MSB (addition) or borrow into MSB (subtraction) | No carry/borrow out of MSB |
| **PF** (Parity) | `D2` | Lower 8 bits of result have an **even** number of `1`s | Lower 8 bits have an **odd** number of `1`s |
| **AF** (Auxiliary Carry) | `D4` | Carry/borrow between lower nibble (`D0–D3`) and upper nibble (`D4–D7`) | No carry/borrow between `D3` and `D4` |
| **ZF** (Zero) | `D6` | Result is `0` (`00H` or `0000H`) | Result is non-zero |
| **SF** (Sign) | `D7` | MSB of result is `1` (`D7` for 8-bit, `D15` for 16-bit) | MSB of result is `0` |
| **OF** (Overflow) | `D11` | Signed result is out of range (`C7 ⊕ C6 = 1` for 8-bit, `C15 ⊕ C14 = 1` for 16-bit) | Signed result fits in range (`C7 ⊕ C6 = 0` or `C15 ⊕ C14 = 0`) |

* **8-bit signed range:** `-80H` to `+7FH` (`-128` to `+127`)
* **16-bit signed range:** `-8000H` to `+7FFFH` (`-32768` to `+32767`)

---

## 1. Addition Flag Operations (Line-by-Line)

### Example A: 8-Bit Signed Addition — `(-25H) + (-35H)`
*(From `8086_viva_chat.pdf`, Q48)*

1. **Convert operands to 8-bit 2's complement:**
   * `+25H = 0010 0101` $\rightarrow$ `-25H = 1101 1011` (`DBH`)
   * `+35H = 0011 0101` $\rightarrow$ `-35H = 1100 1011` (`CBH`)
2. **Perform binary addition bit by bit (tracking carries $C_0 \dots C_7$):**
   ```text
   Carry:    1  1101 1011
             1101 1011   (DBH = -25H)
           + 1100 1011   (CBH = -35H)
           -----------
   Result: 1 1010 0110   (A6H = -5AH)
   ```
   * $D_0$: $1 + 1 = 0$, carry $C_0 = 1$
   * $D_1$: $1 + 1 + 1 = 1$, carry $C_1 = 1$
   * $D_2$: $0 + 0 + 1 = 1$, carry $C_2 = 0$
   * $D_3$: $1 + 1 + 0 = 0$, carry $C_3 = 1$ (carry from lower nibble to upper nibble)
   * $D_4$: $1 + 0 + 1 = 0$, carry $C_4 = 1$
   * $D_5$: $0 + 0 + 1 = 1$, carry $C_5 = 0$
   * $D_6$: $1 + 1 + 0 = 0$, carry $C_6 = 1$
   * $D_7$: $1 + 1 + 1 = 1$, carry $C_7 = 1$ (carry out of MSB)
3. **Determine each flag:**
   * **`CF = 1`** — Carry out of MSB ($C_7 = 1$).
   * **`PF = 1`** — Result `1010 0110` has four `1`s (even parity).
   * **`AF = 1`** — Carry generated from $D_3$ to $D_4$ ($C_3 = 1$).
   * **`ZF = 0`** — Result `A6H` $\neq 00\text{H}$.
   * **`SF = 1`** — MSB $D_7 = 1$ (negative result, `-5AH`).
   * **`OF = 0`** — $C_7 \oplus C_6 = 1 \oplus 1 = 0$ (no signed overflow; `-5AH` fits in `-80H` to `+7FH`).

---

### Example B: 16-Bit Addition — `ADD AX, BX` (`AX = 1001H`, `BX = 20FFH`)
*(From `_final 2023.md`, Q9.1)*

1. **Write operands in 16-bit binary:**
   * `AX = 1001H = 0001 0000 0000 0001`
   * `BX = 20FFH = 0010 0000 1111 1111`
2. **Perform binary addition:**
   ```text
     0001 0000 0000 0001   (1001H)
   + 0010 0000 1111 1111   (20FFH)
   ---------------------
     0011 0001 0000 0000   (3100H)
   ```
   * Lower nibble $D_0\text{–}D_3$: `0001 + 1111 = 1 0000` $\rightarrow$ carry $C_3 = 1$ into $D_4$.
   * Carry propagates through $D_4\text{–}D_7$ into $D_8$ ($C_7 = 1$), making upper byte `10H + 20H + 1 = 31H`.
   * $C_{14} = 0$, $C_{15} = 0$.
3. **Determine each flag:**
   * **`CF = 0`** — No carry out of MSB $D_{15}$ ($C_{15} = 0$).
   * **`PF = 1`** — Lower 8 bits are `0000 0000` (zero `1`s $\rightarrow$ even parity).
   * **`AF = 1`** — Carry generated from $D_3$ to $D_4$ ($C_3 = 1$).
   * **`ZF = 0`** — Result `3100H` $\neq 0000\text{H}$.
   * **`SF = 0`** — MSB $D_{15} = 0$ (positive result).
   * **`OF = 0`** — $C_{15} \oplus C_{14} = 0 \oplus 0 = 0$.

---

## 2. Subtraction Flag Operations (Line-by-Line)

In 8086, `SUB destination, source` computes `destination - source` (internally via 2's complement addition) and sets **`CF = 1` if a borrow is required** (`destination < source` unsigned), or **`CF = 0` if no borrow is required**.

### Example C: 8-Bit Subtraction — `SUB AL, 1BH` (`AL = 9BH`)
*(From `_ct saic.md`, Q2)*

1. **Write operands in 8-bit binary:**
   * `AL = 9BH = 1001 1011`
   * `1BH = 0001 1011`
2. **Perform binary subtraction:**
   ```text
     1001 1011   (9BH = -101 signed / 155 unsigned)
   - 0001 1011   (1BH = +27 signed / 27 unsigned)
   -----------
     1000 0000   (80H = -128 signed / 128 unsigned)
   ```
   * Lower nibble ($D_0\text{–}D_3$): `1011 - 1011 = 0000` $\rightarrow$ no borrow from $D_4$.
   * Upper nibble ($D_4\text{–}D_7$): `1001 - 0001 = 1000` $\rightarrow$ no borrow out of $D_7$.
   * *(Via 2's complement addition: `9BH + E5H = 1 80H`, where $C_6 = 1$, $C_7 = 1$, and borrow $\text{CF} = \overline{C_7} = 0$.)*
3. **Determine each flag:**
   * **`CF = 0`** — No borrow out of MSB ($9\text{BH} \ge 1\text{BH}$).
   * **`PF = 0`** — Result `1000 0000` has one `1` (odd parity).
   * **`AF = 0`** — No borrow from $D_4$ into $D_3$.
   * **`ZF = 0`** — Result `80H` $\neq 00\text{H}$.
   * **`SF = 1`** — MSB $D_7 = 1$.
   * **`OF = 0`** — $C_7 \oplus C_6 = 1 \oplus 1 = 0$ (signed check: `-101 - (+27) = -128 = 80H`, which fits in `-80H` to `+7FH`).
