When more than one 8259s are connected to the $\mu\text{P}$, it is called as a **Cascaded configuration**. A Cascaded configuration increases the number of interrupts handled by the system.
* As the maximum number of 8259s interfaced can be **9** (1 Master and 8 Slaves), the maximum number of interrupts handled can be **64** (up to 64 priority levels).

![[8259 cascade interfacing.jpg]]
## Hardware Interconnection & Initialization Rules
* The **Master 8259** has $\overline{\text{SP}}/\overline{\text{EN}} = +5\text{V}$ ($\overline{\text{SP}} = 1$) and the **Slave** has $\overline{\text{SP}}/\overline{\text{EN}} = 0\text{V}$ ($\overline{\text{SP}} = 0$) in Non-Buffered Mode (or configured via `BUF` and `M/S` bits in `ICW4` in Buffered Mode).
* **Each slave's `INT` output** is connected to an `IR` input of the Master.
* The **`INT` output of the Master** is connected to the `INTR` input of the $\mu\text{P}$.
* The master controls/addresses the individual slaves through the **3-line cascade bus (`CAS2, CAS1, CAS0`)** connected from the master to each of the slaves. The cascade bus acts like chip selects to the slaves during the $\overline{\text{INTA}}$ sequence.
  * The cascade bus lines are normally low and will contain the slave address code from the trailing edge of the first $\overline{\text{INTA}}$ pulse to the trailing edge of the third pulse (for 8086/8088, during the $\overline{\text{INTA}}$ sequence).
  * The cascade lines of the Master 8259A are activated only for slave inputs; non-slave inputs leave the cascade lines inactive (low).
* First, the `INTR` signal of the $\mu\text{P}$ should be enabled using the `STI` instruction.
* **An address decoder** is required to activate the Chip Select ($\overline{\text{CS}}$) input of each 8259A.
* Each 8259 (Master or Slave) has its own address and must follow a **separate initialization sequence** (`ICW1`, `ICW2`, `ICW3`, and `ICW4` if needed), and can be programmed to work in a different mode.
* **An EOI command must be issued twice** (unless in AEOI mode): once for the master and once for the corresponding slave.

## Sequence of Events (When an Interrupt Occurs on a Slave)
1. The **slave 8259** resolves the priority of the interrupt and sends the interrupt to the **master 8259**.
2. The **master** resolves the priority among its slaves and sends the interrupt to the $\mu\text{P}$.
3. The $\mu\text{P}$ finishes the current instruction and responds to the interrupt by sending **2 $\overline{\text{INTA}}$ pulses**.
4. In response to the **first $\overline{\text{INTA}}$ pulse**, the following events occur:
   5. The master sends the **3-bit slave identification number** on the `CAS` lines.
   6. The master sets the corresponding bit in its `InSR`.
   7. The slave identifies its number on the `CAS` lines and sets the corresponding bit in its `InSR`.
8. In response to the **second $\overline{\text{INTA}}$ pulse**, the slave places **Vector Number $N$** on the data bus (or bytes 2 and 3 of `CALL` in MCS-80/85 mode; byte 2 only for 8086/8088).
9. During the 2nd $\overline{\text{INTA}}$ pulse, the `InSR` bit of the slave is cleared in AEOI mode; otherwise it is cleared by the EOI command at the end of the ISR (issued twice: once for the master and once for the slave).
10. The $\mu\text{P}$ pushes the contents of Flag Register, `CS`, `IP` into the Stack, clears `IF` and `TF`, and transfers program to the address of the ISR.
11. The ISR thus begins.
