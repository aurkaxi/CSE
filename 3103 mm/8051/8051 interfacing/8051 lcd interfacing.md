# 8051 16x2 LCD Interfacing

### Overview
* LCD displays are far more useful than 7-segment LEDs because they can display text adequately. Complex characters like `W`, `M`, `K`, `Q`, etc. can be easily displayed using a matrix of pixels.
* In most cases, a **5x7 matrix** (5 columns and 7 rows) is used to display one character.
* An LCD unit comes with an LCD display and its own controller.

### Pin Description of the 16x2 LCD Unit

| Pin Number | Function |
| :--- | :--- |
| **1** | Ground |
| **2** | $V_{CC}$ |
| **3** | Brightness (Contrast) Adjust |
| **4** | Register Select (`RS`): `0` = Command \| `1` = Data |
| **5** | Read/Write Select (`R/W`): `0` = Write \| `1` = Read |
| **6** | Latch Enable (`EN`): Falling Edge Latches Command / Data |
| **7–14** | 8-bit Command or Data Value (`D0–D7`) |

---

### Typical LCD Command Codes

| Command Value | Function |
| :---: | :--- |
| **38H** | Initialise 16-character, 2-row, 5x7 matrix display layout |
| **0FH** | Display ON, Cursor ON, Cursor Blinking |
| **01H** | Clear Display (clears the on-chip DRAM of the LCD unit) |
| **06H** | Cursor Increment Mode (moves cursor from left to right) |
| **80H** | Cursor Home Command |

---

### Steps to Send Command or Data to the LCD Unit

| Steps for Sending Command | Steps for Sending Data |
| :--- | :--- |
| Put out the command on the port (`P1`) | Put out the data on the port (`P1`) |
| Make Register Select (`RS`) = `0` (Command) | Make Register Select (`RS`) = `1` (Data) |
| Make `R/W` = `0` (Write) | Make `R/W` = `0` (Write) |
| Make Latch Enable (`EN`) = `1` | Make Latch Enable (`EN`) = `1` |
| Make Latch Enable (`EN`) = `0` (Falling Edge) | Make Latch Enable (`EN`) = `0` (Falling Edge) |
| Call a delay of `10 ms` | Call a delay of `10 ms` |

---

### Program: Display `"Happy Diwali"` on 16x2 LCD
Interface a 16x2 line LCD unit to 8051 (`P1` connected to `D0–D7`, `P2.0` to `RS`, `P2.1` to `R/W`, `P2.2` to `EN`) and write a program to display `"Happy Diwali"`.

![[8051 lcd interfacing.jpg]]

**Algorithm:**
1. Create a look-up table of ASCII codes of `"Happy Diwali"` at `0400H`.
2. Make `DPTR` point to the table.
3. Initialise LCD unit by sending command codes: `38H`, `0FH`, `01H`, `06H`, `80H`.
4. Initialise `R7` with loop count of `12` (`"Happy Diwali"` has 12 characters including the space).
5. Initialise `R6` with index `0`.
6. Using `R6` as index, obtain ASCII code of each character from look-up table into `A`.
7. Send this code as Data to the LCD unit.
8. Increment index `R6`.
9. Decrement loop count `R7` and loop until all characters are displayed.

```asm
        ORG 0400H
Table:  DB "Happy Diwali"

Initialise:
        MOV A, #38H         ; Call Command with 38H
        ACALL Command
        MOV A, #0FH         ; Call Command with 0FH
        ACALL Command
        MOV A, #01H         ; Call Command with 01H
        ACALL Command
        MOV A, #06H         ; Call Command with 06H
        ACALL Command
        MOV A, #80H         ; Call Command with 80H
        ACALL Command

        MOV DPTR, #0400H    ; Initialise DPTR to look-up table = 0400H
        MOV R7, #0CH        ; Loop count = 12
        MOV R6, #00H        ; Index = 0

Display:
        MOV A, R6           ; A <- Index from R6
        MOVC A, @A+DPTR     ; A <- ASCII code from look-up table
        ACALL Data          ; Call Data function with ASCII value in A
        INC R6              ; Increment index
        DJNZ R7, Display    ; Loop till all 12 characters are displayed

Here:   SJMP Here           ; End the program

Command:
        MOV P1, A           ; Put Command value in P1
        CLR P2.0            ; RS = 0 for Command
        CLR P2.1            ; R/W = 0 for Write
        SETB P2.2           ; EN = 1
        CLR P2.2            ; EN = 0 (Falling Edge)
        ACALL Delay         ; 10 ms delay
        RET

Data:
        MOV P1, A           ; Put Data value (ASCII) in P1
        SETB P2.0           ; RS = 1 for Data
        CLR P2.1            ; R/W = 0 for Write
        SETB P2.2           ; EN = 1
        CLR P2.2            ; EN = 0 (Falling Edge)
        ACALL Delay         ; 10 ms delay
        RET
```
