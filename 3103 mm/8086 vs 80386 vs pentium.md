# 8086 vs 80386 vs Pentium Processor

| Feature | Intel 8086 | Intel 80386 | Intel Pentium |
| :--- | :--- | :--- | :--- |
| **Architecture** | 16-bit microprocessor | 32-bit architecture (32-bit ALU & extended registers `EAX–EFLAGS`) | Superscalar architecture (inherits all 80486 features + dual execution units) |
| **Data Bus Width** | 16-bit ($D_0\text{--}D_{15}$) | 32-bit | 64-bit (transfers 8 bytes per bus cycle) |
| **Address Bus Width** | 20-bit ($A_0\text{--}A_{19}$; $AD_0\text{--}AD_{15}$ multiplexed) | 32-bit | 32-bit |
| **Physical Memory** | 1 MB ($2^{20}$ bytes) | 4 GB (`80386DX`); variants: 16 MB (`SX`), 32 MB (`SL/SLC`) | 4 GB (32-bit address bus) |
| **Virtual Memory & MMU** | Segmentation only (no paging) | Segmentation + **Paging** (introduced in 80386); up to 64 TB virtual memory; 4 protection levels | Segmentation + Paging (enhanced from 80486) |
| **Memory Banking / Bus Pipelining** | 2 memory banks (Even & Odd) | 4 memory banks; pipelined bus mode | Bus cycle pipelining (2 bus cycles in progress simultaneously) |
| **Pipelining & Execution** | Fetch/Execute overlap (BIU + EU) | 3-stage pipeline (Fetch, Decode, Exec) | **Superscalar:** 2 parallel integer execution units + dual instruction pipelines (executes 2 integer or 2 FP instructions per clock) |
| **On-Chip Cache & Prefetch** | No on-chip cache; 6-byte instruction queue | 16-byte prefetch queue (`80386SLC` adds internal cache) | 8 KB instruction cache (2-way set associative, 32-byte line) + 8 KB data cache + two 64-byte prefetch buffers |
| **Floating-Point Unit (FPU)** | External (`8087` math coprocessor) | External (`80387` numeric data processor) | Integrated, redesigned FPU (up to 10× speedup over 80486 for add/multiply) |
| **Branch Prediction** | Not available | Not available | Branch Target Buffer (BTB) with dual prefetch buffers (linear + predicted target) |
| **Error Detection & Integrity** | Not available | Not available | Byte-by-byte data parity, address parity checking, and Functional Redundancy Checking (Master/Checker) |
| **Operating Modes** | Single-processor (Minimum) & Multiprocessor (Maximum) | Real Mode, Protected Mode (compatible with 80286), Virtual 8086 Mode | Protected / Real / Virtual modes (inherits 80486) |
| **Transistors & Package** | ~29,000 transistors; 40-pin DIP; +5V | 275K transistors; 132-pin PGA; 0.8-micron CHMOS | — |
| **Clock Frequency** | 5 MHz (standard), 8 MHz (`8086-2`), 4 MHz (`8086-4`) via `8284` | 16 MHz – 33 MHz | — |

---

### Navigation
* [[8086 characteristics]]
* [[80386 features]]
* [[pentium features]]
* [[80286 vs 80386 vs 80486]]
