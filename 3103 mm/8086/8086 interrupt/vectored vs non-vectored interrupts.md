### 8086 Vectored vs. Non-Vectored Interrupts
* Interrupts that have a **Fixed Vector Number** are called **Vectored.** All Software interrupts and `NMI` are Vectored.
* An interrupt whose **Vector Number is Not Fixed** is called **Non-Vectored.** `INTR` is the only Non-Vectored Interrupt of 8086.
* **`INTA#`** is given in response to `INTR` to obtain the Vector Number as `INTR` is Non-Vectored. 8086 gives two `INTA#`. On first `INTA#` device generates the value of Vector Number. On 2nd `INTA#` device sends the value of Vector Number to 8086.

---

### 8085 Vectored vs. Non-Vectored Interrupts

#### VECTORED INTERRUPT
* In vectored interrupts, the processor automatically branches to the specific address in response to an interrupt.
* In vectored interrupts, the manufacturer fixes the address of the ISR to which the program control is to be transferred.
* The `TRAP`, `RST 7.5`, `RST 6.5` and `RST 5.5` are vectored interrupts.
* `TRAP` is the only non-maskable interrupt in the 8085.

#### NON-VECTORED INTERRUPT
* In non-vectored interrupts the interrupted device should give the address of the interrupt service routine (ISR).
* The `INTR` is a non-vectored interrupt.
* Hence when a device interrupts through `INTR`, it has to supply the address of ISR after receiving interrupt acknowledge signal.

| Interrupt | Maskable | Vectored |
| :--- | :---: | :---: |
| **`INTR`** | Yes | No |
| **`RST 5.5`** | Yes | Yes |
| **`RST 6.5`** | Yes | Yes |
| **`RST 7.5`** | Yes | Yes |
| **`TRAP`** | No | Yes |

---

#### Vectored Interrupts of the 8085 Microprocessor
The vector addresses of 8085 interrupts are given below:

| Software Interrupt | Vector Address | Hardware Interrupt | Vector Address |
| :--- | :--- | :--- | :--- |
| **`RST 0`** | `0000H` | **`RST 7.5`** | `003CH` |
| **`RST 1`** | `0008H` | **`RST 6.5`** | `0034H` |
| **`RST 2`** | `0010H` | **`RST 5.5`** | `002CH` |
| **`RST 3`** | `0018H` | **`TRAP`** | `0024H` |
| **`RST 4`** | `0020H` | | |
| **`RST 5`** | `0028H` | | |
| **`RST 6`** | `0030H` | | |
| **`RST 7`** | `0038H` | | |

* **Software Interrupt:**
  * The software interrupts of 8085 are `RST 0`, `RST 1`, `RST 2`, `RST 3`, `RST 4`, `RST 5`, `RST 6` and `RST 7`.
  * The software interrupts cannot be masked and they cannot be disabled.
* **Hardware Interrupt:**
  * The vectored hardware interrupts of 8085 are `TRAP`, `RST 7.5`, `RST 6.5`, `RST 5.5`.
  * An external device initiates the hardware interrupts of 8085 by placing an appropriate signal at the interrupt pin of the processor.
  * The processor keeps on checking the interrupt pins at the second T-state of last machine cycle of every instruction.
  * If the processor finds a valid interrupt signal and if the interrupt is unmasked and enabled, then the processor accepts the interrupt.
  * The acceptance of the interrupt is acknowledged by sending an `INTA` signal to the interrupted device.
  * The processor saves the content of `PC` (Program Counter) in stack and then loads the vector address of the interrupt in `PC`. (If the interrupt is non-vectored, then the interrupting device has to supply the address of ISR when it receives `INTA` signal).
  * It starts executing ISR in this address.
  * At the end of ISR, a return instruction, `RET` will be placed.
  * When the processor executes the `RET` instruction, it POP the content of top of stack to `PC`.
  * Thus the processor control returns to main program after servicing interrupt.
