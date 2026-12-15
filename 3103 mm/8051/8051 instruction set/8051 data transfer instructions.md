Data Transfer Instructions perform operations such as:
* `MOV` (Internal RAM / Registers / SFRs)
* `MOVX` (External RAM)
* `MOVC` (Code Memory / ROM)
* `PUSH`
* `POP`
* Exchange (`XCH`)
* Exchange Digit (`XCHD`)

---

### 1. `MOV` — Move (Internal RAM / Registers / SFRs)

| Instruction | Example | Operation | Cycles |
| :--- | :--- | :--- | :---: |
| `MOV A, #n` | `MOV A, #25H` | `A <- 25H` (A gets immediate data) | 1 |
| `MOV A, Rr` | `MOV A, R0` | `A <- R0` (A gets value of RAM register; value remains in R0) | 1 |
| `MOV A, addr` | `MOV A, 25H` | `A <- [25H]` (A gets contents of address) | 1 |
| `MOV A, @Rp` | `MOV A, @R0` | `A <- [R0]` (A gets contents of location pointed by R0/R1) | 1 |
| `MOV Rr, A` | `MOV R0, A` | `R0 <- A` | 1 |
| `MOV Rr, #n` | `MOV R0, #25H` | `R0 <- 25H` | 1 |
| `MOV Rr, addr` | `MOV R0, 25H` | `R0 <- [25H]` | 2 |
| `MOV addr, A` | `MOV 25H, A` | `[25H] <- A` | 1 |
| `MOV addr, Rr` | `MOV 25H, R0` | `[25H] <- R0` | 2 |
| `MOV addr, #n` | `MOV 25H, #30H` | `[25H] <- 30H` | 2 |
| `MOV addr1, addr2` | `MOV 30H, 25H` | `[30H] <- [25H]` (RAM location 1 gets contents of RAM location 2) | 2 |
| `MOV addr, @Rp` | `MOV 25H, @R0` | `[25H] <- [R0]` | 2 |
| `MOV @Rp, A` | `MOV @R0, A` | `[R0] <- A` | 1 |
| `MOV @Rp, #n` | `MOV @R0, #25H` | `[R0] <- 25H` | 1 |
| `MOV @Rp, addr` | `MOV @R0, 25H` | `[R0] <- [25H]` | 2 |
| `MOV DPTR, #nn` | `MOV DPTR, #2000H` | `DPTR <- 2000H` (16-bit immediate data) | 2 |

---

### 2. `MOVX` — Move External RAM

* **`MOVX A, @Rp`:** `A <- [R0]^` — A Register gets the data from the location pointed by `R0`/`R1` in External RAM (if `R0 = 20H`, A gets data from External RAM location `0020H`). **Cycles: 2**.
* **`MOVX A, @DPTR`:** `A <- [DPTR]^` — A Register gets the data from the 16-bit location pointed by `DPTR` in External RAM (e.g., `4000H`). **Cycles: 2**.
* **`MOVX @Rp, A`:** `[R0]^ <- A` — Location pointed by `R0`/`R1` in External RAM gets data from A Register. **Cycles: 2**.
* **`MOVX @DPTR, A`:** `[DPTR]^ <- A` — Location pointed by `DPTR` in External RAM gets data from A Register. **Cycles: 2**.

---

### 3. `MOVC` — Move Code Memory (ROM)

* **`MOVC A, @A + PC`:** `A <- [A + PC]_ROM` — A Register gets the data from the location pointed by `A + PC` in ROM (e.g., if `A = 25H` and `PC = 0400H`, A gets data from ROM location `0425H`). **Cycles: 2**.
* **`MOVC A, @A + DPTR`:** `A <- [A + DPTR]_ROM` — Extremely useful in accessing **Look Up Tables**. `DPTR` is initialized with the starting address of the table (e.g., `0400H`), and the required index is in `A` (e.g., `05H`). **Cycles: 2**.
  * If `A + DPTR >= 1000H`, operation happens on External ROM.
  * If `A + DPTR < 1000H` and $\overline{\text{EA}} = 0$, operation happens on External ROM.
  * If `A + DPTR < 1000H` and $\overline{\text{EA}} = 1$, operation happens on Internal ROM.

---

### 4. `PUSH` & `POP` — Stack Operations

* **`PUSH addr`:** `PUSH 25H` — First `SP <- SP + 1`, then `[SP] <- [25H]`. Pushes new data from the specified direct address onto the top of stack. **Cycles: 2**.
* **`POP addr`:** `POP 25H` — First `[25H] <- [SP]`, then `SP <- SP - 1`. Pops data from the top of stack into the specified direct address. **Cycles: 2**.

---

### 5. `XCH` & `XCHD` — Exchange Operations

* **`XCH A, Rr`:** `XCH A, R0` — Interchanges the values of A Register and the specified RAM Register (`A <-> R0`). **Cycles: 1**.
* **`XCH A, addr`:** `XCH A, 25H` — Interchanges the values of A Register and the contents of the specified RAM location (`A <-> [25H]`). **Cycles: 1**.
* **`XCH A, @Rp`:** `XCH A, @R0` — Interchanges the values of A Register and the contents of the location pointed by `R0`/`R1` (`A <-> [R0]`). **Cycles: 1**.
* **`XCHD A, @Rp` (Exchange Digit):** `XCHD A, @R0` — Interchanges **only the lower nibbles** of A Register and the contents of the location pointed by `R0`/`R1` (`A_Lower Nibble <-> [R0]_Lower Nibble`). For example, if `A = 34H` and `[R0] = 67H`, then after execution `A = 37H` and `[R0] = 64H`. **Cycles: 1**.
