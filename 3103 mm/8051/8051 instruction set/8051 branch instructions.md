Branch Control Instructions alter the sequence of execution and include:
* Unconditional Jumps: `SJMP`, `AJMP`, `LJMP`
* Subroutine Calls & Returns: `ACALL`, `LCALL`, `RET`, `RETI`
* Conditional Jumps: `CJNE`, `DJNZ`, `JC`, `JNC`, `JZ`, `JNZ`, `JB`, `JNB`, `JBC`

---

### 1. Branch Operations (`SJMP`, `AJMP`, and `LJMP`)

#### Short Jump (`SJMP`)
* **Syntax:** `SJMP radd` (Short Jump using relative address)
* **Range:** `-128 … +127` locations (because `radd` is an 8-bit signed number)
* **Size:** **2 Bytes** (Opcode = 1 Byte, `radd` = 1 Byte)
* **New Address Calculation:** `PC <- PC (address of next instruction) + radd`
* **Usage:** `SJMP` (unconditional) and **all conditional jumps** (`JC`, `JNC`, `CJNE`, `DJNZ`, etc.). **Cycles: 2**.

#### Absolute Jump (`AJMP`)
* **Syntax:** `AJMP sadd` (Absolute Jump using short address)
* **Range:** **Max 2 KB** within the **Same Page** (the 64 KB program memory is divided into 32 pages of 2 KB each)
* **Size:** **2 Bytes** (Opcode = 1 Byte, `sadd` = 1 Byte)
* **New Address Calculation:** Only the lower 11 bits of `PC` change: lower 8 bits come from `sadd`, higher 3 bits come from the opcode of `AJMP`, and the upper 5 bits of `PC` remain the same. Since 3 bits have 8 combinations, `AJMP` has **8 opcodes**.
* **Usage:** `AJMP` and `ACALL`. **Cycles: 2**.

#### Long Jump (`LJMP`)
* **Syntax:** `LJMP ladd` (Long Jump using long/full 16-bit address)
* **Range:** **64 KB** (`0000H … FFFFH`)
* **Size:** **3 Bytes** (Opcode = 1 Byte, `ladd` = 2 Bytes)
* **New Address Calculation:** `PC <- ladd`
* **Usage:** `LJMP` and `LCALL`. **Cycles: 2**.

---

### 2. Jump vs. Call & `RET` vs. `RETI`

| | Jump Operation | Call Operation |
| :--- | :--- | :--- |
| **1** | Simply branches to the new location and continues from there on. | Branches to a subroutine, executes it, and returns to the main program at the NEXT instruction after Call. |
| **2** | No intention to return to the previous location. | Uses `ACALL`/`LCALL` to invoke and `RET` to return. |
| **3** | Does not store any return address into the stack. | Pushes return address (`PC`) onto stack during Call; pops it back into `PC` during `RET`. |
| **4** | Three types: Short (`SJMP`), Absolute (`AJMP`), Long (`LJMP`). | Two types: Absolute (`ACALL`), Long (`LCALL`). |
| **5** | Can be unconditional or conditional. | Calls are always unconditional in 8051. |

| | `RET` | `RETI` |
| :--- | :--- | :--- |
| **1** | Used at the end of an ordinary Subroutine. | Used at the end of an Interrupt Service Routine (ISR). |
| **2** | Simply returns to the next instruction of the main program. | Returns to the next instruction **and** re-enables interrupts (`EA <- 1` in `IE` SFR). |
| **3** | `POP PC`: `PCH <- [SP]`, `PCL <- [SP-1]`, `SP <- SP-2` | `POP PC` + `EA <- 1` |

---

### 3. Conditional Jumps (All are Short Jumps, 2 Cycles)

* **`DJNZ Rr, radd` / `DJNZ addr, radd` (Decrement and Jump if Not Zero):** Decrements operand and jumps if not `0`.
  * Loop iterations for `DJNZ`: count `01H` $\rightarrow$ 1, `10H` $\rightarrow$ 16, `FFH` $\rightarrow$ 255, `00H` $\rightarrow$ **256** iterations.
* **`CJNE A, #n, radd` / `CJNE A, addr, radd` / `CJNE Rr, #n, radd` / `CJNE @Rp, #n, radd` (Compare and Jump if Not Equal):** Compares destination and source; jumps if not equal, and sets `CY = 1` if destination $<$ source (else `CY = 0`).
* **`JC radd` / `JNC radd`:** Jump if Carry (`CY = 1`) / Jump if No Carry (`CY = 0`).
* **`JZ radd` / `JNZ radd`:** Jump if `A = 0` / Jump if `A != 0` *(since 8051 has no Zero Flag, these check the A Register directly)*.

#### Boolean Conditional Instructions (Bit-Check Jumps)
* **`JB bit, radd`:** Jump if bit = `1`.
* **`JNB bit, radd`:** Jump if bit = `0`.
* **`JBC bit, radd`:** Jump if bit = `1`, and while jumping, clear that bit (`bit <- 0`).
