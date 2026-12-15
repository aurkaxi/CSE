Addressing Modes is the manner in which operands are given in the instruction. The 8051 mnemonics are written with the destination address named first followed by the source address.

8051 supports the following **5 addressing modes**:

1. **Immediate Addressing Mode**
2. **Register Addressing Mode**
3. **Direct Addressing Mode**
4. **Register Indirect Addressing Mode**
5. **Indexed Addressing Mode**

---

### 1. Immediate Addressing Mode

* In this addressing mode, the **Data** is given **in** the **Instruction** itself.
* When a source operand is a constant rather than a variable, the constant can be embedded into the instruction itself. The operand comes immediately after the Opcode.
* This kind of instruction takes two bytes (or three bytes for 16-bit DPTR): the first specifies the Opcode and the next byte(s) give the required constant.
* We put a **`#`** symbol (pound sign) before the data to identify it as an immediate data value and not as an address.
* This addressing mode can be used to load information into any of the registers including the `DPTR` register.

**Examples:**
```asm
MOV A, #35H       ; A <- 35H
MOV DPTR, #3000H  ; DPTR <- 3000H
```

---

### 2. Register Addressing Mode

* In this addressing mode, **Data** is given by **a Register** in the instruction.
* The permitted registers are **`A, R7 … R0`** of the selected register bank.

**Examples:**
```asm
MOV A, R0         ; A <- R0
```

---

### 3. Direct Addressing Mode

* In this addressing mode, the **address** of the operand in Internal RAM or an SFR is given directly in the instruction.
* It is valid for Internal RAM (`00H–7FH`) and Special Function Registers (`80H–FFH`).

**Examples:**
```asm
MOV R2, 61H       ; R2 <- [61H]
MOV 6FH, A        ; [6FH] <- A
MOV A, 80H        ; A <- Contents of Port 0 (SFR at address 80H)
MOV 20H, 30H      ; [20H] <- [30H] (Location 20H gets the contents of Location 30H)
```

---

### 4. Register Indirect Addressing Mode

* Here, the **address** of the operand is given **in** a **register** (a register is used as a pointer to the data).
* When `R0` and `R1` hold the addresses of RAM locations, they must be preceded by the **`@`** sign.
* Internal RAM and External RAM can be accessed using this mode:
  * **Internal RAM:** 8-bit address given by `R0` or `R1` (e.g., `MOV @R1, A`, `MOV B, @R0`, `MOV A, @R0`).
  * **External RAM:** 8-bit address given by `R0` or `R1` (`MOVX A, @Rp`, `MOVX @Rp, A`) or 16-bit address given by `DPTR` (`MOVX A, @DPTR`, `MOVX @DPTR, A`).
* The advantage of giving an address using a register is that we can increment the address in a loop, by simply incrementing the register, and hence access a series of locations.

**Examples:**
```asm
MOV @R1, A        ; Move contents of A into RAM location whose address is held by R1
MOV B, @R0        ; Move contents of RAM location whose address is held by R0 into B
```

---

### 5. Indexed Addressing Mode

* Only the **Code memory** (**Internal ROM or External ROM**) can be accessed by this mode. This mode is intended for reading **lookup tables** in program memory.
* In this addressing mode, the address is indirectly specified as a **SUM** of `(A and DPTR)` or `(A and PC)`.
* A 16-bit base register (`DPTR` or `PC`) points to the base of the lookup table, and the Accumulator (`A`) carries the constant indicating the table entry number (index).
* The address of the exact location of the table is formed by adding the accumulator data to the base pointer.
* A **`C`** is present in such instructions (`MOVC`) to indicate Code Memory.

**Examples:**
```asm
MOVC A, @A+DPTR   ; A <- Contents of ROM location pointed by A + DPTR
MOVC A, @A+PC     ; A <- Contents of ROM location pointed by A + PC
```

#### `MOVX` vs. `MOVC`
* **`MOVX`** works on **External RAM**. Address can be given by `DPTR` or `R0`/`R1`.
* **`MOVC`** works on **ROM** (Internal or External depending on address and $\overline{\text{EA}}$). Address is given by `A + PC` or `A + DPTR`:
  * If Address $> \text{0FFFH}$ $\rightarrow$ External ROM.
  * Else if $\overline{\text{EA}} = 0$ $\rightarrow$ External ROM.
  * Else ($\overline{\text{EA}} = 1$) $\rightarrow$ Internal ROM.
