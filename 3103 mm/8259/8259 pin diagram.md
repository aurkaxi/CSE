## Pin Configuration (28-Pin DIP)

| Signal                 | Pin | Pin | Signal                                      |
| :--------------------- | :-: | :-: | :------------------------------------------ |
| $\overline{\text{CS}}$ |  1  | 28  | $V_{CC}$                                    |
| $\overline{\text{WR}}$ |  2  | 27  | $A_0$                                       |
| $\overline{\text{RD}}$ |  3  | 26  | $\overline{\text{INTA}}$                    |
| $D_7$                  |  4  | 25  | $IR_7$                                      |
| $D_6$                  |  5  | 24  | $IR_6$                                      |
| $D_5$                  |  6  | 23  | $IR_5$                                      |
| $D_4$                  |  7  | 22  | $IR_4$                                      |
| $D_3$                  |  8  | 21  | $IR_3$                                      |
| $D_2$                  |  9  | 20  | $IR_2$                                      |
| $D_1$                  | 10  | 19  | $IR_1$                                      |
| $D_0$                  | 11  | 18  | $IR_0$                                      |
| $CAS_0$                | 12  | 17  | $INT$                                       |
| $CAS_1$                | 13  | 16  | $\overline{\text{SP}}/\overline{\text{EN}}$ |
| $GND$                  | 14  | 15  | $CAS_2$                                     |

## Pin Descriptions

| Symbol | Pin No. | Type | Name and Function |
| :--- | :---: | :---: | :--- |
| **VCC** | 28 | I | **Supply:** +5V supply. |
| **GND** | 14 | I | **Ground.** |
| **$\overline{\text{CS}}$** | 1 | I | **Chip Select:** A LOW on this pin enables $\overline{\text{RD}}$ and $\overline{\text{WR}}$ communication between the CPU and the 8259A. $\overline{\text{INTA}}$ functions are independent of $\overline{\text{CS}}$. |
| **$\overline{\text{WR}}$** | 2 | I | **Write:** A LOW on this pin when $\overline{\text{CS}}$ is LOW enables the 8259A to accept command words from the CPU. |
| **$\overline{\text{RD}}$** | 3 | I | **Read:** A LOW on this pin when $\overline{\text{CS}}$ is LOW enables the 8259A to release status onto the data bus for the CPU. |
| **$D_7–D_0$** | 4–11 | I/O | **Bidirectional Data Bus:** Control, status, and interrupt-vector information is transferred via this bus. |
| **$CAS_0–CAS_2$** | 12, 13, 15 | I/O | **Cascade Lines:** Form a private 8259A bus to control a multiple 8259A structure. Outputs for a master 8259A and inputs for a slave 8259A. |
| **$\overline{\text{SP}}/\overline{\text{EN}}$** | 16 | I/O | **Slave Program / Enable Buffer:** Dual-function pin. In Buffered Mode, used as an output to control buffer transceivers ($\overline{\text{EN}}$). In Non-Buffered Mode, used as an input to designate a master ($\overline{\text{SP}} = 1$) or slave ($\overline{\text{SP}} = 0$). |
| **$INT$** | 17 | O | **Interrupt:** Goes HIGH whenever a valid interrupt request is asserted. Connected to the CPU's interrupt pin (`INTR`) to interrupt the CPU. |
| **$IR_0–IR_7$** | 18–25 | I | **Interrupt Requests:** Asynchronous inputs. An interrupt request is executed by raising an IR input (LOW to HIGH) and holding it HIGH until acknowledged (Edge Triggered Mode), or by a HIGH level on an IR input (Level Triggered Mode). |
| **$\overline{\text{INTA}}$** | 26 | I | **Interrupt Acknowledge:** Enables 8259A interrupt-vector data onto the data bus via a sequence of interrupt acknowledge pulses issued by the CPU. |
| **$A_0$** | 27 | I | **A0 Address Line:** Acts with $\overline{\text{CS}}$, $\overline{\text{WR}}$, and $\overline{\text{RD}}$ to decipher Command Words written by the CPU and status read by the CPU. Typically connected to CPU $A_0$ ($A_1$ for 8086/8088). |
