A **microprocessor** is commonly classified by its **word length** (data width)—the number of bits it can process in a single operation. A **4-bit microprocessor** operates on 4 bits (a nibble) at a time, whereas an **8-bit microprocessor** operates on 8 bits (1 byte) at a time.

---

### Comparison: 4-bit vs. 8-bit Microprocessor

| Parameter | 4-bit Microprocessor | 8-bit Microprocessor |
| :--- | :--- | :--- |
| **Word Size / Data Width** | **4 bits** (1 nibble) | **8 bits** (1 byte) |
| **ALU & Register Width** | 4-bit ALU and 4-bit general-purpose registers | 8-bit ALU and 8-bit general-purpose registers |
| **Address Bus / Memory** | Narrow addressing (typically 4–8-bit wide addresses; 12-bit multiplexed on Intel 4004 for 4 KB) | Wider addressing (typically **16-bit** address bus, e.g., Intel 8085 addressing **64 KB**) |
| **Instruction Set & Complexity** | Simple, limited instruction set (e.g., Intel 4004/4040 had 4-bit data words with 8-bit instructions) | Richer instruction set supporting more complex arithmetic, logical, and memory operations |
| **Processing Speed** | Lower clock speeds and throughput (e.g., Intel 4004: 740 kHz, ~60,000 instructions/sec) | Higher clock speeds and throughput (e.g., Intel 8085: 3 MHz, ~769,230 instructions/sec) |
| **Transistor Count** | Fewer transistors (e.g., Intel 4004: **2,300** transistors, PMOS) | More transistors (e.g., Intel 8008: **3,500**; 8080: **6,000**; 8085: **6,500**) |
| **Hardware & Power** | Smaller die, lower complexity, very low power | Slightly larger die, still power-efficient for embedded control |
| **Typical Applications** | Calculators, simple dedicated/embedded controllers | Early general-purpose microcomputers, printers, terminals, industrial automation |
| **Common Examples** | **Intel 4004** (1971), **Intel 4040**, **TI TMS1000**, **NEC μPD751** | **Intel 8008** (1972), **Intel 8080** (1974), **Intel 8085** (1976), **Motorola 6800**, **Zilog Z80** |

---

### Key Historical & Architectural Notes

* **4-bit Microprocessors:**
  * The **Intel 4004** (1971, 2,300 transistors, 740 kHz) was the first commercial single-chip microprocessor, originally designed for calculators rather than general-purpose computing.
  * 4-bit word sizes proved limiting in speed and memory capacity, prompting a rapid industry shift toward 8-bit architectures by 1974.
* **8-bit Microprocessors:**
  * **Intel 8008** (1972) and **Intel 8080** (1974) introduced 8-bit word processing, followed by the **Intel 8085** (1976, 3 MHz, 16-bit address bus) and **Zilog Z80** (1976, 8-bit ALU/registers with 16-bit memory addressing).
  * Affordable 8-bit microprocessors with 16-bit addressing enabled the first general-purpose **microcomputers** in the mid-1970s while remaining widely used in low-power embedded systems.
