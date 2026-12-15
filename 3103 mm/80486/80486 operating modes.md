The **Intel 80486** supports the same **three operating modes** as the 80386, maintaining full compatibility with 80386/80387 software while adding faster instruction execution, an internal **8 KB set-associative cache**, and selective TLB flushing.

---

### 1. Real Address Mode (Real Mode)
* **Default startup mode** after reset with paging disabled and no memory protection.
* Operates like a fast 8086 with access to **1 MB** of physical memory using segment:offset addressing.
* Used during boot initialization (BIOS, bootloader) before switching to Protected Mode.

---

### 2. Protected Virtual Address Mode (PVAM / Protected Mode)
* Activated by setting the **PE (Protection Enable)** bit in `CR0`.
* Provides full **32-bit addressing** across a **4 GB physical address space** and **64 TB virtual address space**.
* Supports hardware memory protection, privilege levels, segmentation, and **80386-compatible 4 KB paging** (when `CR0.PG = 1`), plus **selective TLB entry flushing** (unlike 80386, which could only flush the entire TLB at once).

---

### 3. Virtual 8086 Mode (VM86)
* Runs as a protected-mode task that emulates an 8086 environment.
* Allows multiple unmodified real-mode (DOS/8086) applications to execute concurrently under the supervision and memory protection of a 32-bit protected-mode operating system.

---

### Navigation
* [[80486]]
* [[80486 features]]
* [[80386 operating modes]]
