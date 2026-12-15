# 8051 DAC Interfacing (DAC 0808)

### Overview
* **DAC 0808** is an 8-bit Digital-to-Analog Converter that converts an 8-bit digital data input into an analog voltage output.
* Reference voltage for conversion is provided using `+Vref` and `-Vref`.
* The output of the DAC is actually in **current form**, which can be converted into voltage using an op-amp (**IC 741**).
* DACs are used in PWM, motor control applications, DSP, etc. For waveform displays, the output is connected to a CRO.
* By simple programming, we can generate waveforms such as **Staircase**, **Ramp**, **Saw-tooth**, and **Triangular** waveforms.

![[8051 dac 0808 interfacing.jpg]]

---

### 1. Program to Generate Staircase Waveform
**Algorithm:**
1. Initialise `A = 00H`.
2. Send `A` on `P1`.
3. Call delay (`100 ms`).
4. Increment `A`.
5. Loop till `A` crosses `FFH` and rolls back to `00H`.

```asm
        MOV A, #00H         ; A <- 00H
Back:   MOV P1, A           ; P1 <- A register
        ACALL Delay         ; Call delay of 100 ms
        INC A               ; Increment A
        JNZ Back            ; Loop till A rolls back to 00H
Here:   SJMP Here           ; End the program
```
*(Note: For taller steps, increment `A` by `2` or higher. For wider or narrower steps, increase or reduce the delay duration.)*

---

### 2. Program to Generate Ramp Waveform
* **Algorithm & Program:** Same as the Staircase waveform—simply reduce the delay to `5–10 ms`.

---

### 3. Program to Generate Saw-Tooth Waveform
**Algorithm:**
1. Initialise `A = 00H`.
2. Send `A` on `P1`.
3. Call delay (`10 ms`).
4. Increment `A`.
5. Loop infinitely so output goes from `00H` gradually to `FFH`, then drops to `00H` and repeats.

```asm
        MOV A, #00H         ; A <- 00H
Back:   MOV P1, A           ; P1 <- A register
        ACALL Delay         ; Call delay of 10 ms
        INC A               ; Increment A
        SJMP Back           ; Loop back infinitely
```

---

### 4. Program to Generate Triangular Waveform
**Algorithm:**
1. Initialise `A = 00H`, send `A` on `P1`, call delay (`10 ms`).
2. Increment `A` gradually from `00H...FFH` and stop when it rolls over to `00H`.
3. Repeat the process decrementing `A` from `FEH...01H`.
4. Repeat the whole process infinitely.

```asm
        MOV A, #00H         ; A <- 00H
Back1:  MOV P1, A           ; P1 <- A register
        ACALL Delay         ; Call delay of 10 ms
        INC A               ; Increment A
        JNZ Back1           ; Loop till A rolls back to 00H

        MOV A, #0FEH        ; A <- FEH
Back2:  MOV P1, A           ; P1 <- A register
        ACALL Delay         ; Call delay of 10 ms
        DEC A               ; Decrement A
        JNZ Back2           ; Loop till A reduces to 00H (outputs 01H)
        SJMP Back1          ; Loop back infinitely
```
