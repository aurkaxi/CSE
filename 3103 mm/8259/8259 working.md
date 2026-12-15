# 8259 Working (Single 8259)

![[8259 single interfacing.jpg]]

## Interfacing and Working of a "Single" 8259

A single 8259 can accept 8 interrupts. Whenever a device interrupts 8259, 8259 will interrupt the $\mu\text{P}$ on `INTR` pin.
* Hence, first the `INTR` signal of the $\mu\text{P}$ should be enabled using the `STI` instruction.
* 8259 is initialized by giving `ICW1` and `ICW2` (compulsory) and `ICW4` (optional).
* Note that `ICW3` is not given as Single 8259 is used. `OCW`s are given if required.

Once 8259 is initialized, the following sequence of events takes place when one or more interrupts occur on the `IR` lines of the 8259:

1. The corresponding bit for an interrupt is set in `IRR`.
2. The Priority Resolver checks the 3 registers:
   * `IRR` (for highest interrupt request)
   * `IMR` (for the masking status)
   * `InSR` (for the current level serviced)
   and determines the highest priority interrupt. It sends the `INT` signal to the $\mu\text{P}$.
3. The $\mu\text{P}$ finishes the current instruction and acknowledges the interrupt by sending the first $\overline{\text{INTA}}$ pulse.
4. On receiving the first $\overline{\text{INTA}}$ signal, the corresponding bit in the `InSR` is set (indicating that now this interrupt is in service) and the bit in the `IRR` is reset (to indicate that the request is accepted). 8259 now prepares to send the Vector number $N$ to the $\mu\text{P}$ on the data bus.
5. The $\mu\text{P}$ sends the second $\overline{\text{INTA}}$ pulse to 8259.
6. In response to the 2nd $\overline{\text{INTA}}$ pulse, 8259 sends the one byte Vector Number $N$ to $\mu\text{P}$.
7. Now the $\mu\text{P}$ multiplies $N \times 4$, to get the values of `CS` and `IP` from the IVT.
8. In the AEOI Mode the `InSR` bit is reset at this point, otherwise it remains set until an appropriate EOI command is given at the end of the ISR.
9. The $\mu\text{P}$ pushes the contents of Flag Register, `CS`, `IP` into the Stack, clears `IF` and `TF`, and transfers program to the address of the ISR.
10. The ISR thus begins.

---

## 8086 vs. MCS-80/85 Interrupt Sequence (from 8259A Datasheet)

### MCS-80/85 System
1. One or more of the INTERRUPT REQUEST lines ($IR_7$–$IR_0$) are raised high, setting the corresponding IRR bit(s).
2. The 8259A evaluates these requests, and sends an `INT` to the CPU, if appropriate.
3. The CPU acknowledges the `INT` and responds with an $\overline{\text{INTA}}$ pulse.
4. Upon receiving an $\overline{\text{INTA}}$ from the CPU group, the highest priority ISR bit is set, and the corresponding IRR bit is reset. The 8259A will also release a `CALL` instruction code (`11001101`) onto the 8-bit Data Bus through its $D_7$–$D_0$ pins.
5. This `CALL` instruction will initiate two more $\overline{\text{INTA}}$ pulses to be sent to the 8259A from the CPU group.
6. These two $\overline{\text{INTA}}$ pulses allow the 8259A to release its preprogrammed subroutine address onto the Data Bus. The lower 8-bit address is released at the first $\overline{\text{INTA}}$ pulse and the higher 8-bit address is released at the second $\overline{\text{INTA}}$ pulse.
7. This completes the 3-byte `CALL` instruction released by the 8259A. In the AEOI mode the ISR bit is reset at the end of the third $\overline{\text{INTA}}$ pulse. Otherwise, the ISR bit remains set until an appropriate EOI command is issued at the end of the interrupt sequence.

### 8086 / 8088 System
8086 mode is similar to MCS-80 mode except that only two Interrupt Acknowledge cycles are issued by the processor and no `CALL` opcode is sent to the processor. The events occurring in an 8086 system are the same until step 4:
4. Upon receiving an $\overline{\text{INTA}}$ from the CPU group, the highest priority ISR bit is set and the corresponding IRR bit is reset. The 8259A does not drive the Data Bus during this cycle (leaves its data bus buffers disabled) and, as a master, issues the interrupt code on the cascade lines at the end of the $\overline{\text{INTA}}$ pulse.
5. The 8086 will initiate a second $\overline{\text{INTA}}$ pulse. During this pulse, the 8259A releases an 8-bit pointer onto the Data Bus where it is read by the CPU (note the state of the `ADI` mode control is ignored and $A_5$–$A_{11}$ are unused in 8086 mode).
6. This completes the interrupt cycle. In the AEOI mode the ISR bit is reset at the end of the second $\overline{\text{INTA}}$ pulse. Otherwise, the ISR bit remains set until an appropriate EOI command is issued at the end of the interrupt subroutine.

#### Content of Interrupt Vector Byte for 8086 System Mode
| IR | $D_7$ | $D_6$ | $D_5$ | $D_4$ | $D_3$ | $D_2$ | $D_1$ | $D_0$ |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| $IR_7$ | $T_7$ | $T_6$ | $T_5$ | $T_4$ | $T_3$ | 1 | 1 | 1 |
| $IR_6$ | $T_7$ | $T_6$ | $T_5$ | $T_4$ | $T_3$ | 1 | 1 | 0 |
| $IR_5$ | $T_7$ | $T_6$ | $T_5$ | $T_4$ | $T_3$ | 1 | 0 | 1 |
| $IR_4$ | $T_7$ | $T_6$ | $T_5$ | $T_4$ | $T_3$ | 1 | 0 | 0 |
| $IR_3$ | $T_7$ | $T_6$ | $T_5$ | $T_4$ | $T_3$ | 0 | 1 | 1 |
| $IR_2$ | $T_7$ | $T_6$ | $T_5$ | $T_4$ | $T_3$ | 0 | 1 | 0 |
| $IR_1$ | $T_7$ | $T_6$ | $T_5$ | $T_4$ | $T_3$ | 0 | 0 | 1 |
| $IR_0$ | $T_7$ | $T_6$ | $T_5$ | $T_4$ | $T_3$ | 0 | 0 | 0 |

> **Default IR7 Note:** If no interrupt request is present at step 4 of either sequence (i.e., the request was too short in duration / went low before the falling edge of the first $\overline{\text{INTA}}$), the 8259A will issue an interrupt level 7 (`DEFAULT IR7`). Both the vectoring bytes and the `CAS` lines will look like an interrupt level 7 was requested.
