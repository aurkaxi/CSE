---
type: note
source:
  - 8086_mem_mapped.pdf
  - 6. (8255, 8259).pdf (Q8)
---
### Important Points to Remember for 8086 I/O Designing
* **Normally** I/O devices are mapped using **I/O mapped I/O** which means I/O devices are given I/O addresses.
* Here **I/O addresses** can be either **8-bit or 16 bit.**
* If the question says **direct addressing mode** or **fixed port addressing,** then use an **8-bit address like `80H` ($A_7–A_0$).**
* If the question says **indirect addressing** or **variable port addressing,** then use **16-bit address like `8000H` ($A_{15}–A_0$).**
* If nothing is mentioned, use any of the above techniques.
* If **memory mapped I/O** is asked (Very rare), then remember the **following changes:**
  * Give the I/O device a **20-bit unused memory address like `80000H` ($A_{19}–A_0$)**
  * Connect **$\overline{\text{MEMR}}$ and $\overline{\text{MEMW}}$** signals to the I/O device instead of the usual $\overline{\text{IOR}}$ and $\overline{\text{IOW}}$ signals.

---

### Differentiate Between I/O Mapped I/O and Memory Mapped I/O (8086)
| No. | I/O MAPPED I/O | MEMORY MAPPED I/O |
| :---: | :--- | :--- |
| 1 | I/O device is **treated as an I/O device** and hence **given an I/O** address. | I/O device is **treated like a memory device** and hence **given a memory** address. |
| 2 | I/O device has an **8 or 16 bit I/O** address. | I/O device has a **20 bit Memory address.** |
| 3 | I/O device is given **$\overline{\text{IOR}}$ and $\overline{\text{IOW}}$** control signals | I/O device is given **$\overline{\text{MEMR}}$ and $\overline{\text{MEMW}}$** control signals |
| 4 | **Decoding is easier** due to lesser address lines | **Decoding is more complex** due to more address lines |
| 5 | Decoding is **cheaper** | Decoding is more **expensive** |
| 6 | Works **faster due to less delays** | More gates add more delays hence **slower** |
| 7 | Allows **max $2^{16} = 65536$ I/O devices** | Allows **many more I/O devices** as I/O addresses are now 20 bits. |
| 8 | I/O devices can **only** be accessed by **IN and OUT** instructions. | I/O devices can now be accessed using **any memory** instruction. |
| 9 | ONLY **AL/ AH/ AX registers** can be used to transfer data with the I/O device. | **Any register** can be used to transfer data with the I/O device. |
| 10 | **Popular** technique in Microprocessors. | **Popular** technique in Microcontrollers. |

---

### I/O Interfacing Methods (8085 Context)
There are two methods of interfacing memory or I/O devices with the microprocessor as follows:
1. I/O mapped I/O
2. Memory mapped I/O

#### 1) I/O Mapped I/O
* In this technique, I/O device is treated as an I/O device and memory as memory. Each I/O device uses eight address lines.
* If eight address lines are used to interface to generate the address of the I/O port, then 256 Input/output devices can be interfaced with the microprocessor.
* The 8085 microprocessor has 16 bit address bus, so we can either use lower order address lines ($A_0 – A_7$) or higher order address lines ($A_8 – A_{15}$) to address I/O devices. We used lower order address bus & address available on $A_0 – A_7$ will be copied on the address lines $A_8 – A_{15}$.
* In I/O mapped I/O, the complete 64 Kbytes of memory can be used to address memory locations separately as the address space is not shared with I/O devices.
* In this interface type, the data transfer is possible between accumulator (A) and I/O devices only. Arithmetic and logical operation are not possible directly.
* As 8 bit device address used, Address decoding is simple so less hardware is required.
* The separate control signals are used to access I/O devices and memory such as $\text{IOR}$, $\text{IOW}$ for I/O port and $\text{MEMR}$, $\text{MEMW}$ for memory hence memory location are protected from the I/O access.

#### 2) Memory Mapped I/O
* In this technique, I/O devices are treated as memory and memory as memory, hence the address of the I/O devices are as same as that of memory i.e. 16 bit for 8085 microprocessor.
* So, the address space of the memory i.e. 64 Kbytes will be shared by the I/O devices as well as by memory. All 16 address lines i.e. $A_0-A_{15}$ is used to address memory locations as well as I/O devices.
* The control signals $\text{MEMR}$ and $\text{MEMW}$ are used to access memory devices as well as I/O devices.

#### Comparison of Memory-Mapped I/O and Peripheral Mapped I/O (8085)
| No | Characteristics | Memory mapped I/O | I/O mapped I/O |
| :---: | :--- | :--- | :--- |
| 1 | Device Address | 16 bit | 8 Bit |
| 2 | Control signals for inputs | $\text{MEMR}$ & $\text{MEMW}$ | $\text{IOR}$ & $\text{IOW}$ |
| 3 | Instruction Available | All memory related instruction : `LDA`; `STA`; `LDAX`; `STAX`; `MOV M,R`; `ADD M`; `SUB M` | `IN` and `OUT` instructions only |
| 4 | Data Transfer | Between any register and I/O devices. | Between I/O device and Accumulator only. |
| 5 | Maximum Numbers of I/Os Possible | Memory Map (64K) is shared between I/Os and System memory. | I/O Mapped is independent of memory map; 256 Input and 256 output devices can be connected. |
| 6 | Execution Speed | 13 T-State (`LDA`, `STA`, ..) 7 T-State (`MOV M,R`) | 10 T-State |
| 7 | Hardware Requirement | More hardware is needed to decode 16 bit address | Less hardware is needed to decode 8 bit address |
| 8 | Other Feature | Arithmetic and logical operations are directly performed with I/O devices. | Not available |
