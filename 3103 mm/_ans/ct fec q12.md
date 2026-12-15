# CT FEC — Q12: 8051 Program to Display Odd and Even Numbers Based on Switch State

**Question:** Write a program to display odd and even numbers when a switch is "ON" or "OFF" respectively by 8051 Microcontroller.

---

## 1. Port Configuration & Assumptions
* **Input Port (`P1.0`):** A switch `SW` is connected to pin `P1.0`. Writing `FFH` to `P1` configures Port 1 as an input port (quasi-bidirectional with internal pull-ups).
  * **Switch ON:** `P1.0 = 1` (logic HIGH) $\rightarrow$ display **Odd numbers** (`1, 3, 5, 7, 9`).
  * **Switch OFF:** `P1.0 = 0` (logic LOW) $\rightarrow$ display **Even numbers** (`0, 2, 4, 6, 8`).
* **Output Port (`P2`):** Connected to the display unit (8 LEDs or BCD/7-segment driver).

---

## 2. 8051 Assembly Program

```asm
        ORG 0000H
        SW  BIT P1.0          ; Define P1.0 as Switch input

START:  MOV P1, #0FFH         ; Configure Port 1 as input port
        MOV P2, #00H          ; Clear Port 2 (output port)

MAIN:   JB  SW, ODD_MODE      ; If SW = 1 (ON), jump to Odd number sequence

; --- Switch is OFF (P1.0 = 0): Display Even Numbers (0, 2, 4, 6, 8) ---
EVEN_MODE:
        MOV A, #00H           ; Start with first even number (0)
EVEN_LOOP:
        MOV P2, A             ; Send even number to Port 2
        ACALL DELAY           ; Wait so number is visible
        JB  SW, ODD_MODE      ; Re-check switch; if turned ON, switch to Odd
        ADD A, #02H           ; Next even number (+2)
        CJNE A, #0AH, EVEN_LOOP ; Repeat until A = 10 (0AH)
        SJMP MAIN             ; Restart sequence

; --- Switch is ON (P1.0 = 1): Display Odd Numbers (1, 3, 5, 7, 9) ---
ODD_MODE:
        MOV A, #01H           ; Start with first odd number (1)
ODD_LOOP:
        MOV P2, A             ; Send odd number to Port 2
        ACALL DELAY           ; Wait so number is visible
        JNB SW, EVEN_MODE     ; Re-check switch; if turned OFF, switch to Even
        ADD A, #02H           ; Next odd number (+2)
        CJNE A, #0BH, ODD_LOOP  ; Repeat until A = 11 (0BH)
        SJMP MAIN             ; Restart sequence

; --- Software Delay Subroutine ---
DELAY:  MOV R1, #0FFH
D1:     MOV R2, #0FFH
D2:     DJNZ R2, D2
        DJNZ R1, D1
        RET

        END
```

---

## 3. How It Works
1. **Input Initialization:** `MOV P1, #0FFH` sets all bits of Port 1 latches to `1` so `P1.0` can read the external switch state.
2. **Switch Testing (`JB` / `JNB`):**
   * `JB SW, ODD_MODE` checks `P1.0`: if `1` (**ON**), execution jumps to `ODD_MODE`; if `0` (**OFF**), execution falls through to `EVEN_MODE`.
3. **Number Generation (`ADD A, #02H`):**
   * `EVEN_MODE` starts `A` at `00H` and increments by `2` (`00H, 02H, 04H, 06H, 08H`) before wrapping back at `0AH`.
   * `ODD_MODE` starts `A` at `01H` and increments by `2` (`01H, 03H, 05H, 07H, 09H`) before wrapping back at `0BH`.
4. **Live Switching:** Inside both loops, `JB SW, ODD_MODE` and `JNB SW, EVEN_MODE` poll `P1.0` after each delay so toggling the switch immediately changes the displayed sequence.

*(Note: If driving a **Common-Anode 7-segment display** directly on `P2` instead of binary LEDs/BCD decoder, replace `MOV P2, A` with `MOV DPTR, #SEG_TABLE` + `MOVC A, @A+DPTR` + `MOV P2, A` using the common-anode 7-segment codes.)*

---

### Navigation
* [[_ct fec]]
* [[8051 io ports]]
* [[8051 instruction set]]
* [[seven segment led interfacing]]
