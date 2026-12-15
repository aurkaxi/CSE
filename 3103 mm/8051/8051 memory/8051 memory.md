8051 operates with 4 different memories:
* Internal ROM
* External ROM
* Internal RAM
* External RAM

Being based on **Harvard Model**, 8051 stores **programs and data in separate memory spaces**. Programs are stored in ROM, whereas data is stored in RAM. Microcontrollers are used in **appliances** (washing machines, remote controllers, microwave ovens are some of the examples), where **programs are generally permanent** in nature and very rarely need to be modified, and must be **retained** even after the device is completely **switched off**.

### Summary of 8051 Memories

| Memory | Size | Address Range | Control Signals / Pin |
| :--- | :--- | :--- | :--- |
| **Internal RAM** | 128 bytes | `00H`–`7FH` | — |
| **Internal ROM** | 4 KB | `0000H`–`0FFFH` | $\overline{\text{EA}} = 1$ |
| **External RAM** | 64 KB (max) | `0000H`–`FFFFH` | $\overline{\text{RD}}$, $\overline{\text{WR}}$ (`MOVX`) |
| **External ROM** | 64 KB (max) | `0000H`–`FFFFH` | $\overline{\text{PSEN}}$ (`MOVC`), $\overline{\text{EA}}$ |

8051 has a **16-bit address bus** ($A_{15}$–$A_0$), which allows it to access **64 KB of External ROM and 64 KB of External RAM**, making a total of 128 KB of external memory. Both have the same address range `0000H` to `FFFFH`. This does not lead to any confusion because there are separate control signals: $\overline{\text{RD}}$ and $\overline{\text{WR}}$ are control signals for External RAM, and $\overline{\text{PSEN}}$ is the READ signal for External ROM.

### ROM Organization (Code Memory / Program Memory)

![[8051 rom organization.jpg]]

We can implement ROM in three different ways in 8051:

1. **Only Internal ROM:** 8051 has 4 KB internal ROM (`0000H`–`0FFFH`). Any address beyond that will be invalid. In such systems, $\overline{\text{EA}}$ will be `1` as Internal ROM is being used.
2. **Internal and External ROM:** When 4 KB is insufficient, we can add External ROM. The **total** ROM that can be accessed is 64 KB. Since Internal ROM is 4 KB (`0000H`–`0FFFH`), the maximum External ROM that can be connected is 60 KB (`1000H`–`FFFFH`). In such systems, $\overline{\text{EA}}$ will be `1`.
3. **Only External ROM:** The user may choose to discard the 4 KB Internal ROM (e.g., if the stored program is outdated or the system needs to be upgraded) and connect up to 64 KB of External ROM (`0000H`–`FFFFH`). By making $\overline{\text{EA}} = 0$, we inform 8051 that the Internal ROM must be discarded and all ROM must be accessed externally.

#### Role of $\overline{\text{EA}}$ Pin
8051 checks the $\overline{\text{EA}}$ pin during every ROM operation where the address is `0000H`–`0FFFH`:
* If $\overline{\text{EA}} = 1$, this location is accessed from Internal ROM.
* If $\overline{\text{EA}} = 0$, this location is accessed from External ROM.
* If the address is `1000H` or more, 8051 does not check $\overline{\text{EA}}$ as this location can only be present in External ROM.

### External RAM (Data Memory)

This is read-write memory available for storage of data. Up to 64 KB of external RAM data memory is supported in a standard 8051. When working with External RAM (`MOVX`):
1. We **cannot use direct addressing mode**—only indirect addressing using `R0`/`R1` or `DPTR`:
   * **16-bit address (`DPTR`):** Full 64 KB range (`0000H`–`FFFFH`) is available (e.g., `MOVX A, @DPTR`, `MOVX @DPTR, A`).
   * **8-bit address (`R0` or `R1`):** Only the first 256 locations (`0000H`–`00FFH`) are available (e.g., `MOVX A, @R0`, `MOVX @R1, A`).
2. **All data can only be transferred to or from the `A` register.**
3. **We can only perform data transfers** with external RAM—we cannot directly perform `ADD`, `SUB`, etc. (such operations are only allowed with Internal RAM).

### Navigation
* [[8051 internal ram]]
* [[8051 sfr]]
