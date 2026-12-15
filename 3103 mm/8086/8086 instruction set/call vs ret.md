# `CALL` vs `RET` Instructions (8086)

Both `CALL` and `RET` are unconditional subroutine transfer instructions in the 8086 microprocessor that use the **Stack** to manage subroutine execution and return.

---

## 1. `CALL` (Unconditional Subroutine Call)

* Transfers program control to a subroutine with the intention of returning to the main program.
* Before branching, 8086 **pushes the return address (address of the next instruction) onto the stack**.
* There is **no conditional `CALL`** instruction in 8086.

### Types of `CALL`

1. **Intra-Segment (`NEAR`) `CALL`:**
   * The subroutine is in the **same Code Segment**.
   * Address can be specified directly or indirectly (register/memory).
   * **Steps:**
     1. `PUSH` current `IP` onto the stack (`SS:[SP-1], SS:[SP-2] ← IP`).
     2. Decrement `SP` by `2` (`SP ← SP - 2`).
     3. Load new offset address into `IP` and transfer control.
2. **Inter-Segment (`FAR`) `CALL`:**
   * The subroutine is in a **different Code Segment**.
   * Both `CS` and `IP` get new values.
   * **Steps:**
     1. `PUSH CS` onto the stack (`SP ← SP - 2`).
     2. `PUSH IP` onto the stack (`SP ← SP - 2`).
     3. Load `CS` with new segment address and `IP` with new offset address, then transfer control.

---

## 2. `RET` (Return from Subroutine)

* Placed at the end of a subroutine to return control to the main program using the return address saved on the stack.
* The programmer writes `RET` (or `RET n`) the same way for both types; the **assembler** distinguishes intra-segment vs. inter-segment `RET` and generates the appropriate opcode.

### Types of `RET`

1. **Intra-Segment (`NEAR`) `RET`:**
   * `RET`: Pops `IP` from stack (`IP ← SS:[SP], SS:[SP+1]`) and increments `SP` by `2` (`SP ← SP + 2`).
   * `RET n`: Pops `IP` and increments `SP` by `2 + n` (`SP ← SP + 2 + n`).
2. **Inter-Segment (`FAR`) `RET`:**
   * `RET`: Pops `IP` (`SS:[SP], SS:[SP+1]`) and `CS` (`SS:[SP+2], SS:[SP+3]`), and increments `SP` by `4` (`SP ← SP + 4`).
   * `RET n`: Pops `IP` and `CS`, and increments `SP` by `4 + n` (`SP ← SP + 4 + n`).

---

## 3. Comparison: `CALL` vs. `RET`

| Feature | `CALL` | `RET` |
| :--- | :--- | :--- |
| **Purpose** | Invokes a subroutine from the main program | Returns control from the subroutine to the main program |
| **Stack Operation** | **Pushes** return address onto the stack | **Pops** return address from the stack |
| **Stack Pointer (`SP`)** | **Decrements** (`SP - 2` for Near, `SP - 4` for Far) | **Increments** (`SP + 2` for Near, `SP + 4` for Far; `+ n` if `RET n`) |
| **Near (Intra-Segment)** | Saves `IP`; loads new `IP` (`CS` unchanged) | Restores `IP` from stack (`CS` unchanged) |
| **Far (Inter-Segment)** | Saves `CS` and `IP`; loads new `CS` and `IP` | Restores `IP` and `CS` from stack |
| **Operand** | Takes target subroutine address (direct or indirect) | No address operand (optional immediate `n` to pop extra bytes) |

---

### Navigation
* [[8086 instruction set]]
* [[8086 unconditional transfer instruction]]
* [[8086 conditional branch instruction]]
