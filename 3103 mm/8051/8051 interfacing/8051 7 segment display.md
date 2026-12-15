# 8051 7-Segment LED Display Interfacing

### Basics of LED
An LED (Light Emitting Diode) is one of the most basic output devices, used in TV ON/OFF lights, decoration lights, traffic indicators, etc. They are turned ON or OFF by a basic 1/0 logic.
* The LED has an **Anode** which needs a logic `1` and a **Cathode** which needs a logic `0`.
* Physically, the Anode is slightly longer than the Cathode.

### 7-Segment LED
A 7-segment LED is used in lift floor indicators, temperature indicators, time indicators, cab meters, and so on. It is formed by 7 LEDs put together to display digits (named `a`, `b`, `c`, `d`, `e`, `f`, `g`), plus an 8th LED (`dp`) for the decimal point.

A 7-segment LED can be connected in two ways:
* **Common Cathode:** The cathode of all LEDs is commonly connected to ground and the anode is connected to the port pins. Sending a `1` on any LED turns it ON.
* **Common Anode:** The anode of all LEDs is commonly connected to $V_{CC}$ and the cathode is connected to the port pins. Sending a `0` on any LED turns it ON.

---

### Look-Up Table (Port 1: `P1.7` = `dp` ... `P1.0` = `a`)
To display a digit like `1`, we send a **7-segment code** that turns ON segments `b` and `c` and turns OFF the rest.

| Value | `P1.7` (`dp`) | `P1.6` (`g`) | `P1.5` (`f`) | `P1.4` (`e`) | `P1.3` (`d`) | `P1.2` (`c`) | `P1.1` (`b`) | `P1.0` (`a`) | Common Anode Code | Common Cathode Code |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | **C0H** | **3FH** |
| **1** | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | **F9H** | **06H** |
| **2** | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | **A4H** | **5BH** |
| **3** | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | **B0H** | **4FH** |
| **4** | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | **99H** | **66H** |
| **5** | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | **92H** | **6DH** |
| **6** | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | **82H** | **7DH** |
| **7** | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | **F8H** | **07H** |
| **8** | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **80H** | **7FH** |
| **9** | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | **90H** | **67H** |

*(Note: If a programmer connects `P1.0...P1.7` in the order `dp` to `a` instead of `a` to `dp`, the nibbles will be interchanged. In Common Cathode, all bit values are inverted relative to Common Anode because `1` turns the LED ON and `0` turns it OFF.)*

To store the Common Anode look-up table at ROM location `0400H` and fetch the code for `5`:
```asm
        ORG 0400H
Table:  DB C0H, F9H, A4H, B0H, 99H, 92H, 82H, F8H, 80H, 90H

        MOV DPTR, #0400H    ; Initialise DPTR as pointer to look-up table = 0400H
        MOV A, #05H         ; A has the number to be translated = 05H
        MOVC A, @A+DPTR     ; A gets 7-segment code of 5 from 0400H + 5 = 0405H
```

---

### Program: Countdown from 9 to 0 (Single 7-Segment LED on Port 1)
Interface a 7-segment LED to Port 1 and display a countdown from `9` to `0` with a 1-second delay after each count.

**Algorithm:**
1. Create look-up table at `0400H`.
2. Initialise `DPTR` to look-up table address.
3. Initialise `R7` as loop count of `10` (`0AH`).
4. Initialise `R6 = 9` as the starting number to be displayed.
5. Move `R6` into `A`.
6. Translate `A` into its 7-segment code using the look-up table.
7. Output `A` on Port 1.
8. Call a delay of 1 second.
9. Decrement `R6` (number to be displayed).
10. Decrement `R7` (loop count) and loop back till `R7` becomes `0`.

```asm
        ORG 0400H
Table:  DB C0H, F9H, A4H, B0H, 99H, 92H, 82H, F8H, 80H, 90H

        MOV DPTR, #0400H    ; Initialise DPTR to look-up table = 0400H
        MOV R7, #0AH        ; Loop count of 10
        MOV R6, #09H        ; Starting number to be displayed
Back:   MOV A, R6           ; A <- Number to be displayed
        MOVC A, @A+DPTR     ; A <- 7-segment code
        MOV P1, A           ; Display on 7-segment LED at P1
        ACALL Delay         ; Call 1-second delay
        DEC R6              ; Decrement number to be displayed
        DJNZ R7, Back       ; Repeat 10 times
Here:   SJMP Here           ; Program ends
```

---

### 4-Digit Multiplexed 7-Segment LED (Display `1605`)
A 4-digit 7-segment display is formed by multiplexing 4 digits on a single port (`P1`), while lines of `P2` (`P2.3–P2.0`) select which digit is activated.

![[8051 4digit 7segment display.png]]

* **Principle (Persistence of Vision):** The human eye needs roughly `80–100 ms` to register an event. By cycling through all 4 digits rapidly (with a `5–10 ms` delay per digit so the LEDs fire up), the human eye gets the illusion that all 4 digits are ON simultaneously.

| Select Digit | `P2.7` | `P2.6` | `P2.5` | `P2.4` | `P2.3` | `P2.2` | `P2.1` | `P2.0` | Value on Port 2 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1st Digit** | 0 | 0 | 0 | 0 | **0** | 1 | 1 | 1 | **07H** |
| **2nd Digit** | 0 | 0 | 0 | 0 | 1 | **0** | 1 | 1 | **0BH** |
| **3rd Digit** | 0 | 0 | 0 | 0 | 1 | 1 | **0** | 1 | **0DH** |
| **4th Digit** | 0 | 0 | 0 | 0 | 1 | 1 | 1 | **0** | **0EH** |

**Algorithm:**
1. Create look-up table of 7-segment codes at `0400H` and point `DPTR` to it.
2. Send code of `1` on `P1`, activate `P2.3`, call 10 ms delay.
3. Send code of `6` on `P1`, activate `P2.2`, call 10 ms delay.
4. Send code of `0` on `P1`, activate `P2.1`, call 10 ms delay.
5. Send code of `5` on `P1`, activate `P2.0`, call 10 ms delay.
6. Repeat sending the 4 codes continuously.

```asm
        ORG 0400H
Table:  DB C0H, F9H, A4H, B0H, 99H, 92H, 82H, F8H, 80H, 90H

        MOV DPTR, #0400H    ; Initialise DPTR to look-up table = 0400H
First:  MOV A, #01H         ; A <- "1"
        MOVC A, @A+DPTR     ; A <- 7-segment code of "1"
        MOV P1, A           ; Send code of "1" on P1
        MOV P2, #07H        ; P2 = 0000 0111 -> select 1st digit on P2.3
        ACALL Delay         ; 10 ms delay

Second: MOV A, #06H         ; A <- "6"
        MOVC A, @A+DPTR     ; A <- 7-segment code of "6"
        MOV P1, A           ; Send code of "6" on P1
        MOV P2, #0BH        ; P2 = 0000 1011 -> select 2nd digit on P2.2
        ACALL Delay         ; 10 ms delay

Third:  MOV A, #00H         ; A <- "0"
        MOVC A, @A+DPTR     ; A <- 7-segment code of "0"
        MOV P1, A           ; Send code of "0" on P1
        MOV P2, #0DH        ; P2 = 0000 1101 -> select 3rd digit on P2.1
        ACALL Delay         ; 10 ms delay

Fourth: MOV A, #05H         ; A <- "5"
        MOVC A, @A+DPTR     ; A <- 7-segment code of "5"
        MOV P1, A           ; Send code of "5" on P1
        MOV P2, #0EH        ; P2 = 0000 1110 -> select 4th digit on P2.0
        ACALL Delay         ; 10 ms delay

        SJMP First          ; Repeat sending the four codes
```
