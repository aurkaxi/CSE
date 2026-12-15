# Program-Invisible Registers (`RM`, `VM`)

In Intel **80286 through Core2** microprocessors, registers are divided into:
* **Program-Visible Registers:** Registers directly addressed and used by application instructions (`AX–DX`, `SI`, `DI`, `BP`, `SP`, `IP`, `FLAGS`, segment registers, etc.).
* **Program-Invisible Registers:** Registers that **cannot be directly addressed by application software** (though some are loaded by system/OS instructions). Introduced in the **80286 and above**, they control the processor in **Protected Mode (`PM`)** and **Virtual Mode (`VM`)**.

![[program invisible registers.png]]

---

### The Program-Invisible Registers

#### 1. Descriptor Cache Portions of Segment Registers (`CS`, `DS`, `ES`, `SS`, `FS`, `GS`)
* Every segment register has an invisible **descriptor cache** portion (not to be confused with L1/L2 data/instruction caches).
* When a new 16-bit **selector** is loaded into a segment register in Protected Mode, the CPU automatically reads the 8-byte descriptor from the GDT/LDT and caches its **Base Address**, **Limit**, and **Access Rights** inside this hidden portion.
* As long as the selector does not change, the CPU accesses the segment repeatedly using the cached values **without re-reading the descriptor table from memory**.
* *(Note: `FS` and `GS` and their hidden caches exist in 80386 and above, not 80286. Base address is 24 bits in 80286 and 32 bits in 80386+; Limit is 16 bits in 80286 and 20 bits in 80386+.)*

#### 2. System / Descriptor Table Address Registers
* **`GDTR` (Global Descriptor Table Register):** Holds the **base address** and **16-bit limit** (up to 64 KB) of the Global Descriptor Table (loaded via `LGDT`).
* **`IDTR` (Interrupt Descriptor Table Register):** Holds the **base address** and **16-bit limit** of the Interrupt Descriptor Table (loaded via `LIDT`), replacing the Real Mode IVT in Protected Mode.
* **`LDTR` (Local Descriptor Table Register):** Holds a **16-bit selector** (loaded via `LLDT`) pointing to an LDT descriptor in the GDT; its hidden cache stores the LDT's base address, limit, and access rights.
* **`TR` (Task Register):** Holds a **16-bit selector** (loaded via `LTR` or task switch) pointing to a Task State Segment (TSS) descriptor in the GDT; its hidden cache holds the TSS base, limit, and access rights for fast task switching (~17 μs).

---

### Behavior in Real Mode (`RM`) vs. Protected / Virtual Mode (`VM`)

| Mode | How Segment Registers & Program-Invisible Registers Operate |
| :--- | :--- |
| **Real Mode (`RM`)** | The CPU acts like an 8086 (1 MB memory). Segment registers hold a **16-bit segment base directly** (`Segment × 10H + Offset`), and the descriptor tables (`GDTR`, `LDTR`, `TR`) are not used for segment translation. |
| **Protected / Virtual Mode (`PM` / `VM`)** | Segment registers hold a **16-bit selector** (13-bit Index + `TI` + `RPL`). The CPU uses **`GDTR` / `LDTR` / `IDTR` / `TR`** and the **hidden descriptor caches** to translate addresses, enforce privilege levels, and support Virtual 8086 Mode (`VM = 1` in `EFLAGS` for running multiple 1 MB DOS tasks under Protected Mode). |

---

### Navigation
* [[80286 pvam]]
* [[descriptor table]]
* [[gdt vs ldt]]
* [[80386 system registers]]
* [[80386 virtual 8086 mode]]
