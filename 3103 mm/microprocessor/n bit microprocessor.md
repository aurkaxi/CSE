An **$n$-bit microprocessor** is defined by the width of its **data bus**, **internal general-purpose registers**, and **Arithmetic Logic Unit (ALU)**—meaning it can transfer $n$ bits of data and perform arithmetic/logic operations on $n$ bits in a **single clock cycle**.

* **Word Size ($n$):** Represents the native data size processed per cycle (e.g., 4-bit, 8-bit, 16-bit, 32-bit, or 64-bit).
* **Address Bus Independence:** The $n$-bit classification depends on the **data bus and ALU**, *not* the address bus width (which determines maximum addressable physical memory).

---

### Examples
| Processor | Data Bus & ALU | Address Bus | Max Physical Memory | Classification |
| :--- | :---: | :---: | :---: | :--- |
| **Intel 8085** | 8-bit data bus, 8-bit ALU | 16-bit | $2^{16} = 64\text{ KB}$ | **8-bit microprocessor** |
| **Intel 8086** | 16-bit data bus, 16-bit ALU | 20-bit | $2^{20} = 1\text{ MB}$ | **16-bit microprocessor** |
| **Intel 80386** | 32-bit data bus, 32-bit ALU | 32-bit | $2^{32} = 4\text{ GB}$ | **32-bit microprocessor** |

---

### Navigation
* [[microprocessor]]
* [[4-bit vs 8-bit microprocessor]]
* [[8086 characteristics]]
