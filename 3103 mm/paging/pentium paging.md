Starting with the **Intel Pentium** processor, the x86 architecture supports **Extended Paging**—allowing **4 MB pages** to coexist alongside the standard **4 KB two-level paging** introduced in the 80386/80486.

---

### 1. Control & Directory Flags
* **`CR0.PG`:** Enables paging when set to `1` (`CR3` holds the physical base address of the Page Directory).
* **`CR4.PSE` (Page Size Extension, bit 4):** Enables 4 MB page support when set to `1`.
  * If `CR4.PSE = 0`, Pentium always uses standard 4 KB paging regardless of `PDE.PS`.
* **`PDE.PS` (Page Size, bit 7 of Page Directory Entry):**
  * `PDE.PS = 0` → Standard **4 KB** page (two-level translation).
  * `PDE.PS = 1` (with `CR4.PSE = 1`) → Extended **4 MB** page (single-level translation).

---

### 2. Translation Mechanisms

#### A. Standard 4 KB Paging (`PDE.PS = 0`)
The 32-bit linear address is split into three fields:
* **Bits `31–22` (10 bits):** Index into the **Page Directory** (pointed to by `CR3`). The PDE provides a **20-bit pointer** to a Page Table.
* **Bits `21–12` (10 bits):** Index into the **Page Table**, yielding the 20-bit base address of a 4 KB page frame.
* **Bits `11–0` (12 bits):** Byte offset within the 4 KB page.

#### B. Extended 4 MB Paging (`CR4.PSE = 1` and `PDE.PS = 1`)
The **Page Table lookup is eliminated**—the Page Directory Entry points directly to a 4 MB page frame:
* **Bits `31–22` (10 bits):** Index into the **Page Directory**. The PDE supplies a **10-bit pointer** (bits `31–22`) to the 4 MB page frame (which must reside on a 4 MB boundary).
* **Bits `21–0` (22 bits):** Used directly as the byte offset within the 4 MB page ($2^{22} = 4\text{ MB}$).
* The 10-bit frame pointer from the PDE is combined with the low-order 22 bits of the linear address to form the **32-bit physical address**.

---

### 3. TLB & Protection
* **Protection & Caching Flags:** Each entry checks Present (`P`), Read/Write (`R/W`), User/Supervisor (`U/S`), Page Write-Through (`PWT`), Page Cache Disabled (`PCD`), Accessed (`A`), and Dirty (`D`) bits; insufficient rights raise a **page fault** (`CR2` stores the faulting linear address).
* **TLB:** Hardware Translation Lookaside Buffers cache recent translations for `< 1` cycle lookup, avoiding repeated RAM table walks.

---

### Navigation
* [[paging]]
* [[80386 paging]]
* [[pentium]]
