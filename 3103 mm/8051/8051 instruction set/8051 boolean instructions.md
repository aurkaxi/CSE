Boolean Instructions perform **bit-wise operations** where the Carry Flag (`C`) acts as the "Accumulator".

`b` represents:
1. Any bit from the **bit-addressable area** of Internal RAM (bit addresses `00H … 7FH`), OR
2. Any bit from a **bit-addressable SFR** (e.g., `PSW.3`, `P0.7`, `TCON.4`).

---

### List of Boolean Instructions

| Instruction | Example | Operation | Cycles |
| :--- | :--- | :--- | :---: |
| `SETB C` | `SETB C` | `CY <- 1` (Set Carry Flag) | 1 |
| `CLR C` | `CLR C` | `CY <- 0` (Clear Carry Flag) | 1 |
| `CPL C` | `CPL C` | `CY <- NOT CY` (Complement Carry Flag) | 1 |
| `SETB b` | `SETB P0.2` / `SETB 00H` | `b <- 1` (Set bit `b`) | 1 |
| `CLR b` | `CLR P0.2` / `CLR 00H` | `b <- 0` (Clear bit `b`) | 1 |
| `CPL b` | `CPL P0.2` / `CPL 00H` | `b <- NOT b` (Complement bit `b`) | 1 |
| `MOV C, b` | `MOV C, P0.2` / `MOV C, 25H` | `CY <- b` (Copy bit `b` into Carry Flag) | 1 |
| `MOV b, C` | `MOV P0.2, C` / `MOV 25H, C` | `b <- CY` (Copy Carry Flag into bit `b`) | 2 |
| `ANL C, b` | `ANL C, P0.2` / `ANL C, 25H` | `CY <- CY AND b` | 2 |
| `ANL C, /b` | `ANL C, /P0.2` / `ANL C, /25H` | `CY <- CY AND (NOT b)` | 2 |
| `ORL C, b` | `ORL C, P0.2` / `ORL C, 25H` | `CY <- CY OR b` | 2 |
| `ORL C, /b` | `ORL C, /P0.2` / `ORL C, /25H` | `CY <- CY OR (NOT b)` | 2 |

*(Note: `MOV A, 25H` refers to **Byte** Location `25H` because `A` is an 8-bit register, whereas `MOV C, 25H` refers to **Bit** Location `25H` because `C` is the Carry Flag.)*

*(For Boolean conditional jump instructions `JB`, `JNB`, `JBC`, see [[8051 branch instructions]].)*
