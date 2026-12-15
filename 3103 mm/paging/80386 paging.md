### Page Directory
* The page directory contains the location of up to 1024 page translation tables, which are each four bytes long.
* Each page translation table translates a logical address into a physical address.
* The page directory is stored in the memory and accessed by the page descriptor address register (`CR3`).
* Control register `CR3` holds the base address of the page directory, which starts at any 4K-byte boundary in the memory system.
* Each entry in the page directory translates the leftmost 10 bits of the memory address. This 10-bit portion of the linear address is used to locate different page tables for different page table entries.

### Page Directory Entry
* Total Page Directory Entries are 1024
* Each directory entry is of 4 byte

![[80386 paging directory entry.jpg]]

### Page Table
* The page table contains 1024 physical page addresses, accessed to translate a linear address into a physical address.

### Page Table Entry
* The page table entries contain the starting address of the page and the statistical information about the page.
* Total Entries are 1024
* Each page table entry is of 4 byte

![[80386 paging table entry.jpg]]

* **D-bit:** Dirty bit is undefined for page table directory entries by the 80386 microprocessor and is provided for use by the operating system.
* **A-bit:** Accessed bit is set to a logic 1 whenever the microprocessor accesses the page directory entry.
* **R/W and U/S:** Read/write and user/supervisor are both used in the protection scheme. Both bits combine to develop paging priority level protection for level 3, the lowest user level.

| U/S | R/W | Access Level 3 |
| :---: | :---: | :--- |
| 0 | 0 | None |
| 0 | 1 | None |
| 1 | 0 | Read-Only |
| 1 | 1 | Write-Only |

* **P-bit:** Present bit, if logic 1 indicates that the entry can be used in address translation. If `P = 0`, the entry cannot be used for translation. When `P = 0`, the remaining bits of the entry can be used to indicate the location of the page on the disk memory system.

### Page Translation Mechanism in 80386

![[80386 paging translation.jpg]]

* A page frame is a 4K-byte unit of contiguous addresses of physical memory. Pages begin on byte boundaries and are fixed in size.
* A linear address refers indirectly to a physical address by specifying a page table, a page within that table, and an offset within that page.
* The figure of page translation shows how processor converts the `DIR`, `PAGE`, and `OFFSET` fields of a linear address into the physical address by consulting two levels of page tables.
* The addressing mechanism uses the `DIR` field as an index into a page directory, uses the `PAGE` field as an index into the page table determined by the page directory, and uses the `OFFSET` field to address a byte within the page determined by the page table.
* In the second phase of address transformation, the 80386 transforms a linear address into a physical address.
* This phase of address transformation implements the basic features needed for page-oriented virtual-memory systems and page-level protection.
* Page translation is in effect only when the `PG` bit of `CR0` is set.

---

### Navigation
* [[paging]]
* [[80386]]
* [[80386 architecture]]
