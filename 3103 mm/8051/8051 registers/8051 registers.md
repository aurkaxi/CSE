The primary CPU registers of 8051 are:

### 1. `A` – Register (Accumulator, 8-bit)
* In most arithmetic and logic operations, the `A` register holds the **first operand** and also gets the **result** of the operation (e.g., `ADD A, R1`).
* It is the **only register** that can be used for data transfers to and from **external memory** (`MOVX` with External RAM and `MOVC` with ROM).

### 2. `B` – Register (8-bit)
* Dedicated for **Multiplication and Division** (`MUL AB` stores the 16-bit result in `B` and `A`; `DIV AB` stores the quotient in `A` and remainder in `B`).
* Can also be used in other general operations.

### 3. `PC` – Program Counter (16-bit)
* Holds the **address of the next instruction** in program memory (ROM).
* Automatically **incremented** as soon as each instruction byte is fetched, making the program execute sequentially.
* In the case of a **branch**, a new address is loaded into `PC`. On reset, `PC` becomes `0000H` to execute the monitor program.

### 4. `DPTR` – Data Pointer (16-bit)
* Contains a higher byte (`DPH`) and a lower byte (`DPL`) of a 16-bit memory address. It can be accessed as a 16-bit register (`DPTR`) or as two 8-bit SFRs (`DPH` and `DPL`).
* Typically used to transfer data to/from **External RAM** (e.g., `MOVX A, @DPTR`).
* Also used as a base pointer to a **Look-Up Table** in ROM using **Indexed addressing mode** (e.g., `MOVC A, @A+DPTR`).

### 5. `SP` – Stack Pointer (8-bit)
* Contains the **address of the top of the stack** in [[8051 internal ram|Internal RAM]].
* Incremented before storing data during `PUSH` (and `CALL`), and decremented after reading during `POP` (and `RET`).
* Its default value after reset is **`07H`**, so the first `PUSH` stores data at `08H` without affecting Bank 0 (`00H`–`07H`).

### 6. General-Purpose Registers (`R0`–`R7`)
* 8051 has 32 8-bit general-purpose registers divided into **4 banks (Bank 0–Bank 3)** of 8 registers (`R0`–`R7`) located in [[8051 internal ram|Internal RAM]] (`00H`–`1FH`), selected via `RS1` and `RS0` in [[8051 psw|PSW]].

### Navigation
* [[8051 psw]]
* [[8051 sfr]]
