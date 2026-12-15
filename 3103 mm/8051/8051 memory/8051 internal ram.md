The 8051's on-chip memory consists of 256 memory bytes: the first 128 bytes (`00H`–`7FH`) are **Internal RAM (IRAM)**, and the upper 128 bytes (`80H`–`FFH`) are the **[[8051 sfr|Special Function Registers (SFRs)]]**.

![[8051 internal ram.jpg]]

Internal RAM has 128 locations of 1 byte each (address range `00H`–`7FH`), used for storing data. It is divided into three main parts:

### 1. Register Banks (`00H`–`1FH`, 32 Bytes)
* The first 32 locations (bytes) of Internal RAM from `00H`–`1FH` are used as general-purpose registers.
* Dividing 32 registers into **4 banks (Bank 0–Bank 3)**, each having **8 registers (`R0`–`R7`)**, avoids tremendously increasing the number of opcodes.
* **Bank addresses:**
  * Bank 0: `00H`–`07H` *(selected by default on reset)*
  * Bank 1: `08H`–`0FH`
  * Bank 2: `10H`–`17H`
  * Bank 3: `18H`–`1FH`
* At a time, only one of the four banks is the "active bank", selected at run-time by the `RS1` and `RS0` bits of [[8051 psw|PSW]].
* A register can be accessed by its name in the active bank (e.g., `MOV A, R0`) or directly by its byte address irrespective of the active bank (e.g., `MOV A, 00H`).

### 2. Bit-Addressable Area (`20H`–`2FH`, 16 Bytes)
* The next 16 bytes of RAM, from `20H`–`2FH`, are available as the **Bit-Addressable Area**.
* As each location has 8 bits, there are $16 \times 8 = 128$ addressable bits, numbered with individual bit addresses `00H`–`7FH` (e.g., `SETB 00H` sets the LSB of byte `20H`; `CLR 07H` clears the MSB of byte `20H`).
* Normal **byte** operations can also be performed on addresses `20H`–`2FH` (e.g., `MOV 20H, #00H`).
* Although both byte addresses of Internal RAM and bit addresses of the bit-addressable area span `00H`–`7FH`, there is no confusion because the instruction itself indicates whether it is a bit operation (`SETB`, `CLR`) or a byte operation (`ADD`, `SUB`, `MOV A, 00H`).

### 3. General-Purpose / Scratchpad Area (`30H`–`7FH`, 80 Bytes)
* Ranges from location `30H`–`7FH` (80 bytes), available for general-purpose data storage.
* Access to this area is fast using direct or indirect addressing modes, though it is also shared with the system stack in practice.

### Stack of 8051
* Stack is a set of memory locations operating in Last In First Out (LIFO) manner, used to store return addresses during ISRs and subroutine calls (`CALL`), and data during programs (`PUSH`/`POP`).
* In 8051, the **Stack can only be present in Internal RAM**, because the [[8051 registers|Stack Pointer (SP)]] is an 8-bit register and can only hold an 8-bit address (`00H`–`7FH`), whereas External RAM has 16-bit addresses.
* Unlike other Intel processors (which use a top-down stack), 8051 increments `SP` before storing data on `PUSH` and decrements `SP` after reading on `POP`:
  * **PUSH:** $\text{SP} \leftarrow \text{SP} + 1$, then $[\text{SP}] \leftarrow \text{New data}$
  * **POP:** $\text{Data} \leftarrow [\text{SP}]$, then $\text{SP} \leftarrow \text{SP} - 1$
* On **reset, `SP` is initialized to `07H`**. Thus, the first `PUSH` increments `SP` to `08H` and stores data at `08H`, avoiding overwriting default Register Bank 0 (`00H`–`07H`) while giving the stack maximum space to grow.
* The programmer can relocate the stack to any desired location in Internal RAM by loading a new value into `SP`.
