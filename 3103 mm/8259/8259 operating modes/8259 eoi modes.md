### End of Interrupt (EOI)
When the $\mu\text{P}$ responds to an interrupt request by sending the first $\overline{\text{INTA}}$ signal, the 8259 sets the corresponding bit in the In-Service Register (InSR/ISR). This begins the service of the interrupt. When this bit in the In-Service Register is cleared, it is called as End of Interrupt (EOI).

The In-Service (IS) bit can be reset either automatically following the trailing edge of the last in-sequence $\overline{\text{INTA}}$ pulse (when AEOI bit in ICW4 is set) or by a command word that must be issued to the 8259A before returning from a service routine (EOI command).

An EOI command must be issued twice if in the Cascade mode, once for the master and once for the corresponding slave.

---

### EOI Modes

#### 1) Normal EOI Mode
Here an EOI Command is necessary. The EOI Command is given by the programmer at the end of the ISR. It causes 8259 to clear the bit from In-Service Register. There are two types of EOI Commands:
* **Non-Specific EOI Command:** Here the programmer doesn't specify the Bit number to be cleared. When a Non-Specific EOI command is issued the 8259A will automatically reset the highest IS bit of those that are set, since in the fully nested mode the highest IS level was necessarily the last level acknowledged and serviced.
  * Issued with OCW2 (`EOI = 1, SL = 0, R = 0`).
  * *(Note: An IS bit that is masked by an IMR bit will not be cleared by a non-specific EOI if the 8259A is in the Special Mask Mode.)*
* **Specific EOI Command:** When a mode is used which may disturb the fully nested structure, the 8259A may no longer be able to determine the last level acknowledged. Here the programmer specifies the Bit number (IS level) to be cleared from In-Service Register.
  * Issued with OCW2 (`EOI = 1, SL = 1, R = 0`, and $L_0$–$L_2$ is the binary level of the IS bit to be reset).

#### 2) Auto EOI (AEOI) Mode
If `AEOI = 1` in ICW4, then the 8259A will operate in AEOI mode continuously until reprogrammed by ICW4. In AEOI mode the EOI command is not needed. Instead, 8259 will itself automatically perform a non-specific EOI operation (clear the corresponding bit from In-Service Register) at the trailing edge of the last interrupt acknowledge pulse (third pulse in MCS-80/85, second in 8086).

*Note: From a system standpoint, this mode should be used only when a nested multilevel interrupt structure is not required within a single 8259A. (8259As with a copyright date of 1985 or later will operate in the AEOI mode as a master or a slave.)*
