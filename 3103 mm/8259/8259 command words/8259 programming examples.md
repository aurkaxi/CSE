### 8259 Programming Rules
* Remember that in any case **ICW1, ICW2, and ICW4** will be required (for 8086).
* If the system is **cascaded**, then **ICW3** is required.
* For a cascaded system, remember that **every 8259 has to be initialized**, i.e., the entire procedure has to be repeated for each 8259.
* If **masking** is asked, then **OCW1** is required.
* If **rotating priority** is asked, then **OCW2** is required.
* Finally, if **SMM or Polling** is asked, then **OCW3** is required.

---

### Example 1: Single 8259 Initialization
**Q 1) WAP to initialize Single 8259 as follows:**
* Edge triggered,
* Single,
* Auto EOI Mode,
* Buffered Mode,
* Mask IR3, IR4, IR5, IR6,
* Vector number of IR0 is 40H.
* Assume 8259 is at Port Address 80H.

**Soln:**
```asm
Code SEGMENT
ASSUME CS: Code
Start:  MOV AL, 13H
        OUT 80H, AL     ; ICW1 = 0001 0011 = 13H
        MOV AL, 40H
        OUT 82H, AL     ; ICW2 = 0100 0000 = 40H
        MOV AL, 0BH
        OUT 82H, AL     ; ICW4 = 0000 1011 = 0BH
        MOV AL, 78H
        OUT 82H, AL     ; OCW1 = 0111 1000 = 78H
        INT 03H
Code ENDS
END Start
```

---

### Example 2: Cascaded 8259 Initialization
**Q 2) WAP to initialize Cascaded 8259.**
* One Master, two slaves connected on IR2 and IR3 of master.
* **Master:** Port address 80H. Vector Number of IR6 is 46H. Edge triggered. AEOI Mode. SFNM. Keyboard Interrupt connected on IR4.
* **Slave2:** Port address 84H. Vector Number of IR0 is 50H. Level triggered. Normal EOI Mode. Printer Interrupt on IR0. Card Reader Interrupt on IR1.
* **Slave3:** Port address 90H. Vector Number of IR6 is 76H. Edge triggered. AEOI Mode. External Interrupts connected on IR0, IR1, IR2 and IR7.
* For all the above 8259's, mask the unwanted interrupts. Also show the decoding for the above circuit.

**Soln:**
```asm
Code SEGMENT
ASSUME CS: Code
Start:  MOV AL, 11H     ; MASTER 8259
        OUT 80H, AL     ; ICW1 = 0001 0001 = 11H
        MOV AL, 40H
        OUT 82H, AL     ; ICW2 = 0100 0000 = 40H
        MOV AL, 0CH
        OUT 82H, AL     ; ICW3 = 0000 1100 = 0CH
        MOV AL, 1FH
        OUT 82H, AL     ; ICW4 = 0001 1111 = 1FH
        MOV AL, E3H
        OUT 82H, AL     ; OCW1 = 1110 0011 = E3H

        MOV AL, 19H     ; SLAVE at IR2
        OUT 84H, AL     ; ICW1 = 0001 1001 = 19H
        MOV AL, 50H
        OUT 86H, AL     ; ICW2 = 0101 0000 = 50H
        MOV AL, 02H
        OUT 86H, AL     ; ICW3 = 0000 0010 = 02H
        MOV AL, 09H
        OUT 86H, AL     ; ICW4 = 0000 1001 = 09H
        MOV AL, FCH
        OUT 86H, AL     ; OCW1 = 1111 1100 = FCH

        MOV AL, 11H     ; SLAVE at IR3
        OUT 90H, AL     ; ICW1 = 0001 0001 = 11H
        MOV AL, 70H
        OUT 92H, AL     ; ICW2 = 0111 0000 = 70H
        MOV AL, 03H
        OUT 92H, AL     ; ICW3 = 0000 0011 = 03H
        MOV AL, 0BH
        OUT 92H, AL     ; ICW4 = 0000 1011 = 0BH
        MOV AL, 78H
        OUT 92H, AL     ; OCW1 = 0111 1000 = 78H

        INT 03H
Code ENDS
END Start
```
