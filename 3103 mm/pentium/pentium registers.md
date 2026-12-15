The Intel architectures as a set just do not have enough registers to satisfy most assembly language programmers. Still, the processors have been around for a LONG time, and they have a sufficient number of registers to do whatever is necessary.

For our (mostly) general purpose use, we get:

| 32-bit | 16-bit | 8-bit (high part of 16) | 8-bit (low part of 16) |
| :--- | :--- | :--- | :--- |
| `EAX` | `AX` | `AH` | `AL` |
| `EBX` | `BX` | `BH` | `BL` |
| `ECX` | `CX` | `CH` | `CL` |
| `EDX` | `DX` | `DH` | `DL` |

and:
* `EBP` / `BP`
* `ESI` / `SI`
* `EDI` / `DI`
* `ESP` / `SP`

There are a few more, but we won't use or discuss them. They are only used for memory accessibility in the segmented memory model.

### Using the registers
* As an operand, just use the name (upper case and lower case both work interchangeably).
* `EBP` is a frame pointer.
* `ESP` is a stack pointer.
* **Oddities:** This is the only architecture where the programmer can designate part of a register as an operand. On ALL other machines, the whole register is designated and used.

### EFLAGS Register
Many bits used for controlling the action of the processor and setting state are in the register called `EFLAGS`. This register contains the condition codes:
* `OF` — Overflow flag
* `SF` — Sign flag
* `ZF` — Zero flag
* `PF` — Parity flag
* `CF` — Carry flag

The settings of these flags are checked in conditional control instructions. Many instructions set one or more of the flags. The use of the `EFLAGS` register is implied (rather than explicit) in instructions.

---

### Navigation
* [[pentium]]
* [[pentium memory models]]
* [[pentium instruction set]]
