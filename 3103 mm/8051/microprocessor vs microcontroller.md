A **microcontroller** differs from a **microprocessor**, which is a general-purpose chip used to create a multi-function computer or device and requires multiple chips to handle various tasks. A microcontroller is meant to be more self-contained and independent, and functions as a tiny, dedicated computer.

### Key Differences

| Microprocessor | Microcontroller |
| :--- | :--- |
| A microprocessor is a general purpose device which is called a CPU. | A microcontroller is a dedicated chip which is also called a single chip computer. |
| A microprocessor does not contain on-chip I/O Ports, Timers, Memories etc. | A microcontroller includes RAM, ROM, serial and parallel interface, timers, interrupt circuitry (in addition to CPU) in a single chip. |
| Microprocessors are most commonly used as the CPU in microcomputer systems. | Microcontrollers are used in small, minimum component designs performing control-oriented applications. |
| Microprocessor instructions are mainly nibble or byte addressable. | Microcontroller instructions are both bit addressable as well as byte addressable. |
| Microprocessor based system design is complex and expensive. | Microcontroller based system design is rather simple and cost effective. |
| The instruction set of a microprocessor is complex with a large number of instructions. | The instruction set of a microcontroller is very simple with a smaller number of instructions (for example, PIC microcontrollers have only 35 instructions). |
| A microprocessor has a zero status flag. | A microcontroller has no zero flag. |

### Functional & Architectural Notes
* **Functionality:** For a microprocessor to be used, external components such as memory or components for receiving and sending data must be added to it—meaning the microprocessor is the heart of the computer. On the other hand, a microcontroller is designed to be all of that in one chip, with no other external components needed for its basic application, saving time and space needed to construct devices.
* **Advantages of Microcontrollers:**
  * Parts-count and design costs of the controlled item are kept to a minimum, providing a one-chip solution with a tremendous space advantage.
  * Typically designed using **CMOS** (complementary metal oxide semiconductor) technology, an efficient fabrication technique that uses less power and is more immune to power spikes than other techniques.
  * Reduces power consumption, increases reliability, makes operations faster, and reduces the overall cost of system development and maintenance.
* **Instruction Set Architecture:** The predominant architecture used in microcontrollers is **CISC** (Complex Instruction Set Computer), allowing multiple control instructions to be executed with a single macro instruction. Some use a **RISC** (Reduced Instruction Set Computer) architecture, which implements fewer instructions for greater simplicity and lower power consumption.
* **Applications:** Because they usually control a single process and execute simple instructions, microcontrollers do not require significant processing power and are common in home appliances, computer equipment, instrumentation, automobiles, and industrial robotics.
