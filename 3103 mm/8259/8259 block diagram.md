# 8259 Block Diagram

![[8259 block diagram.jpg]]

The internal architecture of the 8259A consists of **8 functional blocks**:

1. **Interrupt Request Register (IRR):**
   The 8259 has 8 interrupt input lines (`IR7–IR0`). The IRR is an 8-bit register having one bit for each interrupt line. When an interrupt request occurs on any of these lines, the corresponding bit is set in the IRR to store all interrupt levels requesting service.

2. **In-Service Register (ISR / InSR):**
   An 8-bit register that stores the level of the interrupt request currently being serviced.

3. **Interrupt Mask Register (IMR):**
   An 8-bit register that stores the masking pattern (one bit per interrupt level) for the interrupts of the 8259. The IMR operates on the IRR, and masking a higher-priority input does not affect lower-priority interrupt request lines.

4. **Priority Resolver:**
   Examines the IRR, ISR, and IMR to determine which unmasked interrupt request has the highest priority and should be sent to the microprocessor. The highest priority is selected and strobed into the corresponding bit of the ISR during the $\overline{\text{INTA}}$ pulse.

5. **Control Logic:**
   Has the `INT` output connected to the `INTR` of the microprocessor to send the interrupt request, and the $\overline{\text{INTA}}$ input connected to the $\overline{\text{INTA}}$ of the microprocessor to receive interrupt acknowledge pulses. It also controls the remaining internal blocks.

6. **Data Bus Buffer:**
   A 3-state, bidirectional 8-bit buffer (`D7–D0`) used to interface the internal data bus of the 8259A to the external system Data Bus. Control words, status information, and interrupt-vector information are transferred through this buffer.

7. **Read/Write Control Logic:**
   Accepts $\overline{\text{RD}}$, $\overline{\text{WR}}$, $A_0$, and $\overline{\text{CS}}$ signals from the CPU. It contains the Initialization Command Word (ICW) registers and Operation Command Word (OCW) registers, and allows the status of the 8259A to be transferred onto the Data Bus.

8. **Cascade Buffer / Comparator:**
   Used in cascaded mode of operation to store and compare the IDs of all 8259As in the system:
   - **$CAS_2, CAS_1, CAS_0$ lines:** Outputs for the master and inputs for the slave. The master sends the 3-bit address of the interrupting slave on these lines ($2^3 = 8$ slaves), and the slaves compare their ID against these lines.
   - **$\overline{\text{SP}}/\overline{\text{EN}}$ (Slave Program / Enable Buffer):** In Buffered Mode, it functions as the $\overline{\text{EN}}$ output line to enable bus transceivers. In Non-Buffered Mode, it functions as the $\overline{\text{SP}}$ input line ($\overline{\text{SP}} = 1$ for Master, $\overline{\text{SP}} = 0$ for Slave).
