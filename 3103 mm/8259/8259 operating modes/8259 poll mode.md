### Poll Mode
In Poll mode the INT output functions as it normally does, but the INT line of 8259 is not used hence 8259 cannot interrupt the $\mu\text{P}$. The microprocessor should ignore this output (either by not connecting the INT output or by masking interrupts within the microprocessor, thereby disabling its interrupt input).

Instead, service to devices is achieved by software: the $\mu\text{P}$ will give a Poll command to 8259 using OCW3 (setting $P = 1$ in OCW3). The 8259A treats the next $\overline{\text{RD}}$ pulse to the 8259A (i.e., $\overline{\text{RD}} = 0$, $\overline{\text{CS}} = 0$) as an interrupt acknowledge, sets the appropriate IS bit if there is a request, and reads the priority level. Interrupt is frozen from $\overline{\text{WR}}$ to $\overline{\text{RD}}$.

In return, 8259 provides a **Poll Word** onto the data bus during $\overline{\text{RD}}$ indicating the highest priority interrupt which requires service. Thereafter the $\mu\text{P}$ services the interrupt.

#### Poll Word Format
| D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
| -- | -- | -- | -- | -- | -- | -- | -- |
| $I$ | — | — | — | — | $W_2$ | $W_1$ | $W_0$ |

* **$I$:** Equal to `1` if there is a valid interrupt; `0` = No valid interrupt.
* **$W_2, W_1, W_0$:** Binary code (`000` to `111`) of the highest priority level requesting service.

#### Advantage & Drawback
* **Advantage:** The $\mu\text{P}$'s program is not disturbed. It can be used when the ISR is common for several interrupts (so that the $\overline{\text{INTA}}$ sequence is not needed, saving ROM space). It can be used to expand the total number of priority levels beyond 64.
* **Drawback:** If the polling interval is too large, the interrupts will be serviced after long intervals. If the polling interval is small, lot of time may be wasted in unnecessary polls.
