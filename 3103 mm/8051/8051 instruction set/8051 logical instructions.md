Logic Instructions perform byte-level operations such as:
* AND (`ANL`)
* OR (`ORL`)
* XOR (`XRL`)
* Clear (`CLR`)
* Complement (`CPL`)
* Rotate (`RL`, `RR`)
* Rotate with Carry (`RLC`, `RRC`)
* Swap (`SWAP`)
* No Operation (`NOP`)

---

### 1. `ANL` — Logical AND
Used to **CLEAR** any bit of a register (AND that particular bit with `0` and the remaining bits with `1`).

* `ANL A, #n` — `A <- A AND 25H` (**Cycles: 1**)
* `ANL A, Rr` — `A <- A AND R0` (**Cycles: 1**)
* `ANL A, addr` — `A <- A AND [25H]` (**Cycles: 1**)
* `ANL A, @Rp` — `A <- A AND [R0]` (**Cycles: 1**)
* `ANL addr, A` — `[25H] <- [25H] AND A` (**Cycles: 1**)
* `ANL addr, #n` — `[25H] <- [25H] AND 30H` (**Cycles: 2**)

### 2. `ORL` — Logical OR
Used to **SET** any bit of a register (OR that bit with `1` and the remaining bits with `0`).

* `ORL A, #n` — `A <- A OR 25H` (**Cycles: 1**)
* `ORL A, Rr` — `A <- A OR R0` (**Cycles: 1**)
* `ORL A, addr` — `A <- A OR [25H]` (**Cycles: 1**)
* `ORL A, @Rp` — `A <- A OR [R0]` (**Cycles: 1**)
* `ORL addr, A` — `[25H] <- [25H] OR A` (**Cycles: 1**)
* `ORL addr, #n` — `[25H] <- [25H] OR 30H` (**Cycles: 2**)

### 3. `XRL` — Logical Exclusive-OR (XOR)
Used to **COMPLEMENT** any bit of a register (XOR that bit with `1` and the remaining bits with `0`).

* `XRL A, #n` — `A <- A XOR 25H` (**Cycles: 1**)
* `XRL A, Rr` — `A <- A XOR R0` (**Cycles: 1**)
* `XRL A, addr` — `A <- A XOR [25H]` (**Cycles: 1**)
* `XRL A, @Rp` — `A <- A XOR [R0]` (**Cycles: 1**)
* `XRL addr, A` — `[25H] <- [25H] XOR A` (**Cycles: 1**)
* `XRL addr, #n` — `[25H] <- [25H] XOR 30H` (**Cycles: 2**)

### 4. Rotate Instructions
* **`RL A` (Rotate Left):** Rotates the bits of A register left by one position. MSB goes to LSB (without Carry). **Cycles: 1**.
* **`RR A` (Rotate Right):** Rotates the bits of A register right by one position. LSB goes to MSB (without Carry). **Cycles: 1**.
* **`RLC A` (Rotate Left with Carry):** Rotates the bits of A register left by one position along with the Carry flag. MSB goes to Carry flag, and Carry flag goes to LSB. **Cycles: 1**.
* **`RRC A` (Rotate Right with Carry):** Rotates the bits of A register right by one position along with the Carry flag. LSB goes to Carry flag, and Carry flag goes to MSB. **Cycles: 1**.

### 5. `CPL A`, `CLR A`, `SWAP A`, `NOP`
* **`CPL A` (Complement A):** `A <- One's complement of A`. Works like a NOT gate (doing `CPL A` after `ANL` works like NAND; `CPL A` after `ORL` works like NOR; `CPL A` after `XRL` works like XNOR). **Cycles: 1**.
* **`CLR A` (Clear A):** `A <- 00H`. Clears the entire A register. **Cycles: 1**.
* **`SWAP A` (Swap Nibbles of A):** `A_Lower Nibble <-> A_Higher Nibble`. Interchanges the nibbles of A register (e.g., `35H` becomes `53H`; equivalent to rotating A four times). **Cycles: 1**.
* **`NOP` (No Operation):** `PC <- PC + 1`. Performs no operation; typically used to produce a delay. **Cycles: 1**.
