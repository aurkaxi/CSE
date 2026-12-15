### System Address Register
Four memory management registers are used to specify the locations of data structures which control segmented memory management.

![[80386 system address registers.jpg]]

* **`GDTR` (Global Descriptor Table Register) and `IDTR` (Interrupt Descriptor Table Register):** Loaded with instructions which get a 6 byte data item from memory.

![[80386 system segment registers.jpg]]

* **`LDTR` (Local Descriptor Table Register) and `TR` (Task Register):** Can be loaded with instructions which take a 16-bit segment selector as an operand.

### Special 80386 Register
* **Control Register:** Four Control Register (`CR0`-`CR3`)
* **Debug Register:** Eight Debug Register (`DR0`-`DR7`)
* **Test Register:** Two Test Register (`TR6`-`TR7`)

### Navigation
* [[80386 registers]]
* [[descriptor table]]
* [[80386 paging]]
