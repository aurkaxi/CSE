![[8051 block diagram.png]]

![[8051 architecture.png]]

8051 is a microcontroller. This means it has an internal processor, internal memory, and an I/O section. The architecture of 8051 is thus divided into three main sections:
* The CPU
* Internal Memory
* I/O components

The Intel 8051 contains two separate buses for both program and data. So, it has two distinctive memory spaces of 64K $\times$ 8 size for both program and data. It is based on an 8-bit central processing unit with an 8-bit accumulator and another 8-bit B register as main processing blocks. Other portions of the architecture include a few 8-bit and 16-bit registers and 8-bit memory locations. It has some amount of data RAM built in the device for internal processing; this area is used for stack operations and temporary storage of data. 8051 is supported with on-chip peripheral functions like I/O ports, Timers/Counters, and a Serial communication port.

---

### 1. The CPU

8051 has an 8-bit CPU. This is where all 8-bit arithmetic and logic operations are performed. Its primary elements are an Accumulator (ACC), Stack Pointer (SP), Program Counter (PC), Program Status Word (PSW), Data Pointer (DPTR), and a few more 8-bit registers.

#### ALU – Arithmetic Logic Unit
It performs 8-bit arithmetic and logic operations. It includes the accumulator, temporary registers (TMP1, TMP2), and arithmetic and logic circuits. The temporary registers are used to hold data during an arithmetic/logic operation, and the result is stored in the accumulator register. It can also perform some bit operations.

Example:
```asm
ADD A, R0    ; Adds contents of A register and R0 register and stores the result in A register.
ANL A, R0    ; Logically ANDs contents of A register and R0 register and stores the result in A register.
CPL P0.0     ; Complements the value of P0.0 pin.
```

#### A – Register (Accumulator)
It is an 8-bit register. In most arithmetic and logic operations, A register holds the first operand and also gets the result of the operation. This may either be implicit or specified in the instruction. Moreover, it is the only register to be used for data transfers to and from external memory. The ACC register has been allotted an address in the on-chip Special Function Register bank.

Example:
```asm
ADD A, R1        ; Adds contents of A register and R1 register and stores the result in A register.
MOVX A, @DPTR    ; A gets the data from External RAM location pointed by DPTR.
```

#### B – Register
It is an 8-bit register. It is dedicated for Multiplication and Division. It can also be used in other operations.

Example:
```asm
MUL AB    ; Multiplies contents of A and B registers. Stores 16-bit result in B and A registers.
DIV AB    ; Divides contents of A by those of B. Stores quotient in A and remainder in B.
```

#### PC – Program Counter
It is a 16-bit register. It holds the address of the next instruction in program memory (ROM). PC gets automatically incremented as soon as any instruction is fetched. That's what makes the program move ahead in a sequential manner. In the case of a branch, a new address is loaded into PC.

#### DPTR – Data Pointer
It is a 16-bit register. It holds the address of data in data memory (RAM). DPTR is divided into two 8-bit registers: DPH (higher byte) and DPL (lower byte). It is typically used by the programmer to transfer data from External RAM. It can also be used as a pointer to a look-up table in ROM using Indexed addressing mode.

Example:
```asm
MOVX A, @DPTR       ; A gets the data from External RAM location pointed by DPTR.
MOVC A, @A+DPTR     ; A gets the data from ROM location pointed by A + DPTR.
```

#### SP – Stack Pointer
It is an 8-bit register. It contains the address of the top of the stack.

#### Instruction Register, Timing & Control Unit, and Oscillator
* **Instruction Register:** Decodes the opcode of an instruction to be executed and gives information to the timing and control unit to generate necessary signals for the execution of the instruction.
* **Timing and Control Unit:** Derives all the necessary timing and control signals required for the internal operation of the circuit. It also derives control signals required for controlling the system bus.
* **Oscillator:** Generates the basic timing clock signal for the operation of the circuit using a crystal oscillator.

---

### 2. Internal Memory

8051 has 128 bytes of Internal RAM and 4 KB of Internal ROM.

#### Internal RAM (Data Memory)
* 8051 has 128 bytes of Internal RAM (128 locations, each containing one byte of information).
* RAM is used to store data, hence is also called Data Memory.
* The address range is `00H` to `7FH`.
* It contains Register Banks, a Bit-addressable area, and a General-purpose area (accessed internally via the RAM Address Register).

#### Internal ROM / EPROM (Program / Code Memory)
* 8051 has 4 KB of Internal ROM (4K locations, each containing one byte of information).
* ROM is used to store programs, hence is also called Program Memory or Code Memory.
* The address range is `0000H` to `0FFFH`.
* It mainly contains programs and may also contain some permanent data stored in the form of look-up tables.
* To access programs, the address is given by PC (Program Counter). To access data, the address is given by DPTR (Data Pointer).
* The EPROM and Program Address Register block provides an on-chip EPROM and a mechanism to internally address it (note that EPROM is not available in all versions of 8051).

---

### 3. I/O Components & SFRs

Like any other typical microcontroller, 8051 has several I/O components:
* **4, 8-bit I/O Ports (`P0`, `P1`, `P2`, `P3`):** Support bit and byte operations, and also have several alternate functions.
* **Two 16-bit Timers (`Timer 0`, `Timer 1`):** Operate as counters/timers under the control of the timing and control unit.
* **Serial Port:** Having pins `RxD` and `TxD` to receive and transmit data serially.
* **External Interrupts:** Two external interrupt pins (`INT0`, `INT1`).
* **External Memory Signals:** Address, data, and control signals for transfers with External RAM and External ROM.
* **21, 8-bit Internal SFRs (Special Function Registers):** Addressed in the range `80H` to `FFH`, used to control operations of the various I/O components (such as `IP`, `IE`, `TMOD`, `TCON`, `SCON`, `PCON`, `TH0`, `TL0`, `TH1`, `TL1`, `SBUF`, etc.).

### Navigation
* [[8051 memory]]
* [[8051 registers]]
* [[8051 io ports]]
