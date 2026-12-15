# 8051 4x4 Matrix Keyboard Interfacing

### Working of a Key
* A keyboard is the most basic input device.
* When a key is connected to a port pin, the port pin must be configured as an input pin.

### Interface & Program
Interface a 4x4 matrix keyboard to 8051, read the pressed key, and display its 7-segment code on Port 0 (`P0`).

![[8051 4x4 matrix keyboard.jpg]]

```asm
SOLN:   MOV DPTR, #0200H    ; Base Address of lookup table for Seven Segment Code
        MOV P2, #0FFH       ; Send all 1's and make P2 an input port (Columns)

REPEAT: MOV P1, #00H        ; Send 0's on all Rows
        MOV A, P2           ; Read the Columns
        CJNE A, #0FH, PRESSED ; If key is pressed, then go to PRESSED
        SJMP REPEAT         ; Else keep checking

PRESSED: ACALL DELAY        ; Call a delay routine of 20ms for key de-bouncing
        MOV R0, #00H        ; Assume Key "0"
        MOV P1, #0EH        ; Test for Row P1.0
        MOV A, P2           ; Read the Columns
        CJNE A, #0FH, DETECT ; P1.0 Row is Identified. Now Identify the Column

        MOV R0, #04H        ; Assume Key "4"
        MOV P1, #0DH        ; Test for Row P1.1
        MOV A, P2           ; Read the Columns
        CJNE A, #0FH, DETECT ; P1.1 Row is Identified. Now Identify the Column

        MOV R0, #08H        ; Assume Key "8"
        MOV P1, #0BH        ; Test for Row P1.2
        MOV A, P2           ; Read the Columns
        CJNE A, #0FH, DETECT ; P1.2 Row is Identified. Now Identify the Column

        MOV R0, #0CH        ; Assume Key "C"
        MOV P1, #07H        ; Test for Row P1.3
        MOV A, P2           ; Read the Columns

DETECT: RRC A               ; Test for each Column
        JNC FOUND           ; If no carry then Key is detected as the value of R0
        INC R0              ; Else increment R0
        SJMP DETECT         ; Check next Column

FOUND:  MOV A, R0           ; Transfer Key value into A register
        MOVC A, @A+DPTR     ; Read Seven Segment Code from look-up table
        MOV P0, A           ; Display the Key-Pressed on port 0
        ACALL DELAY         ; Call a delay routine of 20 ms for key release
        SJMP REPEAT
```
