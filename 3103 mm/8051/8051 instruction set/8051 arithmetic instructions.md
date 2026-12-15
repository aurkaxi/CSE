Arithmetic Instructions perform operations such as:
* Addition (`ADD`)
* Addition with Carry (`ADDC`)
* Subtraction with Borrow (`SUBB`)
* Increment (`INC`)
* Decrement (`DEC`)
* Multiply (`MUL`)
* Divide (`DIV`)
* Decimal Adjustment after addition (`DA A`)

---

### 1. `ADD` — Addition
Adds A Register with immediate data, register, direct address, or indirect RAM location, and stores the result in A Register. Remember to check for carry after performing addition using `JC` / `JNC`.

* `ADD A, #n` — `A <- A + 25H` (**Cycles: 1**)
* `ADD A, Rr` — `A <- A + R0` (**Cycles: 1**)
* `ADD A, addr` — `A <- A + [25H]` (**Cycles: 1**)
* `ADD A, @Rp` — `A <- A + [R0]` (**Cycles: 1**)

### 2. `ADDC` — Addition with Carry
Adds A Register with the operand along with the **Carry of the previous addition**. Result is stored in A Register. Used to add large (multi-byte) numbers so carry from the lower byte propagates into the higher byte.

* `ADDC A, #n` — `A <- A + 25H + CY` (**Cycles: 1**)
* `ADDC A, Rr` — `A <- A + R0 + CY` (**Cycles: 1**)
* `ADDC A, addr` — `A <- A + [25H] + CY` (**Cycles: 1**)
* `ADDC A, @Rp` — `A <- A + [R0] + CY` (**Cycles: 1**)

### 3. `SUBB` — Subtraction with Borrow
Performs `A Register - Operand - Carry Flag` (Carry Flag holds the borrow of the previous subtraction). Stores the result in A Register.

* `SUBB A, #n` — `A <- A - 25H - CY` (**Cycles: 1**)
* `SUBB A, Rr` — `A <- A - R0 - CY` (**Cycles: 1**)
* `SUBB A, addr` — `A <- A - [25H] - CY` (**Cycles: 1**)
* `SUBB A, @Rp` — `A <- A - [R0] - CY` (**Cycles: 1**)

### 4. `INC` — Increment
Increments the value of the destination by 1. During `INC A`, if `A` was `FFH`, it rolls over to `00H`.

* `INC A` — `A <- A + 1` (**Cycles: 1**)
* `INC Rr` — `R0 <- R0 + 1` (**Cycles: 1**)
* `INC addr` — `[25H] <- [25H] + 1` (**Cycles: 1**)
* `INC @Rp` — `[@R0] <- [@R0] + 1` (**Cycles: 1**)
* `INC DPTR` — `DPTR <- DPTR + 1` (16-bit increment; **Cycles: 2**)

### 5. `DEC` — Decrement
Decrements the value of the destination by 1. During `DEC A`, if `A` was `00H`, it rolls back to `FFH` (`00H - 1 = -(01H) = FFH` in 2's complement form). *(Note: There is no `DEC DPTR` instruction in 8051.)*

* `DEC A` — `A <- A - 1` (**Cycles: 1**)
* `DEC Rr` — `R0 <- R0 - 1` (**Cycles: 1**)
* `DEC addr` — `[25H] <- [25H] - 1` (**Cycles: 1**)
* `DEC @Rp` — `[@R0] <- [@R0] - 1` (**Cycles: 1**)

### 6. `MUL AB` — Multiply A and B
* **Example:** `MUL AB` (`B (Higher) . A (Lower) <- A x B`)
* **Operation:** Multiplies the 8-bit unsigned values of `A` register and `B` register. Stores the 16-bit result in `B` and `A` registers (`B` gets the **Higher Byte**, `A` gets the **Lower Byte**).
* **Cycles:** **4**.

### 7. `DIV AB` — Divide A by B
* **Example:** `DIV AB` (`B (Remainder) . A (Quotient) <- A ÷ B`)
* **Operation:** Divides the 8-bit value of `A` register by the 8-bit value of `B` register. `A` gets the **Quotient**, `B` gets the **Remainder**.
* **Division by Zero:** If `B` register is `00H`, the instruction is aborted, `A` and `B` contain garbage values, and the **Overflow Flag (`OV`) becomes `1`**.
* **Cycles:** **4**.

### 8. `DA A` — Decimal Adjust after Addition
* **Operation:** Used when adding two **decimal (BCD) numbers**. We first enter the decimal numbers as if they are hexadecimal, add them using normal `ADD` (or `ADDC`), and then adjust the answer using `DA A`.
* **`DA A` always works on A Register only** and can **only be used after performing an Addition** operation (it does not convert hex to decimal).
* Adjustment rules:
  1. Checks the **Lower nibble** of A: if lower nibble $> 9$ OR `AC = 1`, then **ADD `06H`** to A.
  2. Checks the **Higher nibble** of A: if higher nibble $> 9$ OR `CY = 1`, then **ADD `60H`** to A.
* The final answer is stored in `A` and `Carry Flag` (e.g., if `50H + 50H = A0H`, `DA A` gives `A = 00H, CY = 1` representing `100`; if `80H + 80H = 100H`, `DA A` gives `A = 60H, CY = 1` representing `160`).
* **Cycles:** **1**.
