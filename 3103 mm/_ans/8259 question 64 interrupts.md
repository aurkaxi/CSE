---
type: question
source:
  - _final 2022 Q8
---
# How can the 8259 PIC be extended to handle 64 interrupt requests?

See: [[8259 cascade mode]]

A single 8259A provides 8 interrupt inputs (`IR0–IR7`). To handle up to **64 interrupt requests**, 8259As are interconnected in a **Cascaded configuration** using **1 Master 8259A and 8 Slave 8259As** ($1 + 8 = 9$ chips; $8 \times 8 = 64$ interrupts):

1. **Interrupt Routing:** Each slave's `INT` output is connected to one of the 8 `IR` inputs (`IR0–IR7`) of the Master, and the Master's `INT` output is connected to the `INTR` input of the $\mu\text{P}$.
2. **Master/Slave Designation:** In Non-Buffered Mode, the Master has $\overline{\text{SP}}/\overline{\text{EN}} = +5\text{V}$ ($\overline{\text{SP}} = 1$) and each Slave has $\overline{\text{SP}}/\overline{\text{EN}} = 0\text{V}$ ($\overline{\text{SP}} = 0$). (In Buffered Mode, `BUF = 1` and `M/S` in `ICW4` designates Master vs. Slave.)
3. **Cascade Lines (`CAS2, CAS1, CAS0`):** The 3-line cascade bus connects the Master (outputs) to all Slaves (inputs). During the first $\overline{\text{INTA}}$ pulse, the Master sends the 3-bit ID of the interrupting slave on `CAS2–CAS0` ($2^3 = 8$ slaves), enabling that slave to place its interrupt vector on the Data Bus during the second $\overline{\text{INTA}}$ pulse.
4. **Separate Addressing & Initialization:** An address decoder activates the $\overline{\text{CS}}$ input of each 8259A individually. Each 8259 (Master and each Slave) must be initialized separately with `ICW1` (`SNGL = 0` for Cascade Mode), `ICW2`, `ICW3` (identifying which Master `IR` lines have slaves, and each Slave's 3-bit ID), and `ICW4` if required.
5. **EOI Handling:** If not in AEOI mode, an EOI command must be issued twice at the end of the ISR—once for the Master and once for the corresponding Slave.
