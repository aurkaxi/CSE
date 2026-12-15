---
type: direct-describe
source:
  - _final 2022 Q19
---
### Control Register
![[8255 control register.jpg]]

**Control Word:** Content of Control register is known as Control Word.
* Control word specifies an I/O function for each port.
* Accessed to write a control word when $A_0$ and $A_1$ are at logic 1; the register is not accessible for a read operation.

![[8255 control word.jpg]]

### Basic Modes of Operation
These are two basic modes of operation of 8255: **I/O mode** and **Bit Set-Reset mode (BSR)**.
* In I/O mode, the 8255 ports work as programmable I/O ports, while in BSR mode only port C ($PC_0–PC_7$) can be used to set or reset its individual port bits.
* Under the I/O mode of operation, further there are three modes of operation of 8255, so as to support different types of applications: mode 0, mode 1 and mode 2.

### Control Word Bit $D_7$ Selection
* Bit $D_7$ of the control register either specifies the I/O function or the bit Set/Reset function:
  * If bit $D_7 = 1$, bits $D_6–D_0$ determine I/O function in various modes. *(See: [[8255 io command]])*
  * If bit $D_7 = 0$, port C operates in the bit Set/Reset (BSR) mode. *(See: [[8255 bsr mode]])*
* The BSR control word does not affect the function of port A and B.
