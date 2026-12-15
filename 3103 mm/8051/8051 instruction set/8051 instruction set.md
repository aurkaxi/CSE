The **8051 instruction set** is classified into **5 main groups**:

1. **Data Transfer Instructions** — Move data between registers, Internal RAM, External RAM, Code memory (ROM), and stack (e.g., `MOV A, #25H`, `MOVX A, @DPTR`, `MOVC A, @A+DPTR`, `PUSH 25H`, `POP 25H`, `XCH A, R0`, `XCHD A, @R0`).
2. **Arithmetic Instructions** — Perform addition, subtraction, increment, decrement, multiplication, division, and decimal adjustment (e.g., `ADD A, #25H`, `ADDC A, @R0`, `SUBB A, #25H`, `INC A`, `DEC A`, `MUL AB`, `DIV AB`, `DA A`).
3. **Logical Instructions** — Perform byte-level AND, OR, XOR, clear, complement, rotate, swap, and no-operation (e.g., `ANL A, #25H`, `ORL A, #25H`, `XRL A, 25H`, `CLR A`, `CPL A`, `RL A`, `RLC A`, `RR A`, `RRC A`, `SWAP A`, `NOP`).
4. **Branch Control Instructions** — Alter program flow using unconditional jumps, subroutine calls/returns, and conditional jumps (e.g., `SJMP`, `AJMP`, `LJMP`, `ACALL`, `LCALL`, `RET`, `RETI`, `CJNE`, `DJNZ`, `JC`, `JNC`, `JZ`, `JNZ`, `JB`, `JNB`, `JBC`).
5. **Boolean (Bit-Manipulation) Instructions** — Operate on individual bits of the bit-addressable Internal RAM (`00H–7FH`), bit-addressable SFRs, and the Carry flag `C` (e.g., `SETB C`, `CLR C`, `CPL b`, `MOV C, b`, `MOV b, C`, `ANL C, b`, `ANL C, /b`, `ORL C, b`, `ORL C, /b`).

### Navigation
* [[8051 data transfer instructions]]
* [[8051 arithmetic instructions]]
* [[8051 logical instructions]]
* [[8051 branch instructions]]
* [[8051 boolean instructions]]
