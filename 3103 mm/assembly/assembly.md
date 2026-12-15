# Introduction to IBM PC Assembly Language (MASM)

*(Extracted from `assembly.pdf` — Chapter 4, pp. 53–80)*

---

## 1. Assembly Language Syntax
Assembly language programs consist of statements, one per line—either an **instruction** (translated into machine code) or an **assembler directive / pseudo-op** (instructs the assembler to perform a specific task). Both follow up to four fields:

```text
name    operation    operand(s)    comment
```
*(Separated by at least one blank or tab character.)*

### Name Field
* Used for instruction labels, procedure names, and variable names (`1` to `31` characters).
* May consist of letters, digits, and special characters `?`, `.`, `@`, `_`, `$`, `%` (case-insensitive).
* **Rules:** No embedded blanks; may not begin with a digit; if a period (`.`) is used, it must be the **first** character.
* **Legal examples:** `COUNTER1`, `@character`, `SUM_OF_DIGITS`, `$1000`, `DONE?`, `.TEST`
* **Illegal examples:** `TWO WORDS` (blank), `2abc` (starts with digit), `A45.28` (`.` not first), `YOU&ME` (illegal character `&`).

### Operation, Operand, & Comment Fields
* **Operation Field:** Symbolic opcode (`MOV`, `ADD`, `SUB`) for instructions, or pseudo-op (`PROC`, `DB`) for directives.
* **Operand Field:** `0`, `1`, or `2` operands (`NOP`, `INC AX`, `ADD WORD1, 2`). In a two-operand instruction, the **first** is the **destination** and the **second** is the **source**.
* **Comment Field:** Begins with a semicolon (`;`); ignored by the assembler.

---

## 2. Program Data & Variables

### Numbers & Characters
* **Binary:** Bit string followed by `B` or `b` (e.g., `1010B`, `11011B`).
* **Decimal:** Decimal digits with optional `D` or `d` (e.g., `11011`, `-21843D`).
* **Hexadecimal:** Must **begin with a decimal digit (`0–9`)** and end with `H` or `h` (e.g., `0ABCH`, `0FFFFH`, `1B4DH`). `FFFFH` is illegal because it does not begin with a decimal digit.
* **Characters / Strings:** Enclosed in single or double quotes (e.g., `'A'`, `'hello'`); translated to ASCII (`'A'` = `41H`).

### Data-Defining Pseudo-Ops
| Pseudo-op | Meaning | Size / Notes |
| :---: | :--- | :--- |
| **`DB`** | Define Byte | 1 byte (`-128` to `127` signed, `0` to `255` unsigned) |
| **`DW`** | Define Word | 2 bytes (`-32768` to `32767` signed, `0` to `65535` unsigned) |
| **`DD`** | Define Doubleword | 4 bytes (two consecutive words) |
| **`DQ`** | Define Quadword | 8 bytes (four consecutive words) |
| **`DT`** | Define Tenbytes | 10 consecutive bytes |

* **Uninitialized variable:** Use `?` (e.g., `BYT DB ?`).
* **Arrays:** `B_ARRAY DB 10H, 20H, 30H` (byte offsets `B_ARRAY`, `B_ARRAY+1`, `B_ARRAY+2`); `W_ARRAY DW 1000, 40, 29887, 329` (word offsets `+0`, `+2`, `+4`, `+6`).
* **High/Low Bytes of a Word:** For `WORD1 DW 1234H`, the low byte (`34H`) is at `WORD1` and the high byte (`12H`) is at `WORD1+1`.

---

## 3. Basic Instructions & Rules

* **`MOV destination, source`:** Copies data from source to destination.
* **`XCHG destination, source`:** Swaps contents of two registers or a register and a memory location.
* **`ADD` / `SUB` / `INC` / `DEC`:** Arithmetic addition, subtraction, increment by 1, decrement by 1.
* **`NEG destination`:** Replaces destination with its 2's complement.

### Operand Restrictions
* **No direct memory-to-memory operations:** `MOV WORD1, WORD2`, `XCHG WORD1, WORD2`, and `ADD WORD1, WORD2` are **illegal**—use a general register as an intermediate:
  ```asm
  MOV AX, WORD2
  MOV WORD1, AX
  ```
* **Type agreement:** Both operands must be the same size (both bytes or both words). `MOV AX, BYTE1` is illegal.
* **Segment registers:** Cannot be loaded from a constant directly (`MOV DS, 1000H` is illegal) and cannot be moved directly to another segment register (`MOV CS, ES` is illegal).

---

## 4. Program Structure (MASM Simplified Segments)

### Memory Models (`.MODEL`)
| Model | Description |
| :--- | :--- |
| **`SMALL`** | Code in one segment; data in one segment |
| **`MEDIUM`** | Code in more than one segment; data in one segment |
| **`COMPACT`** | Code in one segment; data in more than one segment |
| **`LARGE`** | Code and data both in more than one segment (no array > 64 KB) |
| **`HUGE`** | Code and data in more than one segment (arrays may be > 64 KB) |

### Standard `.MODEL SMALL` Template
```asm
.MODEL SMALL
.STACK 100H          ; Reserves 100H bytes for stack (default 1 KB if omitted)
.DATA
    ; Variable & constant declarations (DB, DW, EQU)
.CODE
MAIN PROC
    MOV AX, @DATA    ; Initialize DS (needed when variables are used)
    MOV DS, AX
    ; Program instructions
    MOV AH, 4CH      ; Return control to DOS
    INT 21H
MAIN ENDP
END MAIN
```

---

## 5. DOS Input/Output (`INT 21H`)

| Function (`AH`) | Routine | Input | Output |
| :---: | :--- | :--- | :--- |
| **`01H`** | Single-Key Input | `AH = 1` | `AL` = ASCII code (`0` if non-character key) |
| **`02H`** | Display Character / Control | `AH = 2`, `DL` = ASCII / control char | `AL` = ASCII of displayed char |
| **`09H`** | Character String Output | `AH = 9`, `DX` = offset of `$`-terminated string | Displays string |
| **`4CH`** | Terminate Program | `AH = 4CH` | Exits to DOS |

* **Control Characters for Function `02H`:** `07H` (`BEL`, beep), `08H` (`BS`, backspace), `09H` (`HT`, tab), `0AH` (`LF`, line feed), `0DH` (`CR`, carriage return).

---

## 6. Creating and Running a Program (MASM Workflow)
1. **Edit (`.ASM`):** Create the source file in a text editor.
2. **Assemble (`.OBJ`):** Run `MASM filename;` to produce the machine-language object file (and optional `.LST` source listing and `.CRF` cross-reference files).
3. **Link (`.EXE`):** Run `LINK` to combine object files into an executable run file.
4. **Execute:** Run the `.EXE` file at the DOS prompt.
