The Register organization of 80386 is as follows:

![[80386 registers.jpg]]

### General Purpose Register
* Registers `EAX`, `EBX`, `ECX`, `EDX`, `EBP`, `EDI` and `ESI` are regarded as general purpose or multipurpose registers.
* **`EAX` (ACCUMULATOR):** The accumulator is used for instructions such as multiplication, division and some of the adjustment instructions. In 80386 and above, the `EAX` register may also hold the offset address of a location in memory system.
* **`EBX` (BASE INDEX):** This can hold the offset address of a location in the memory system in all version of the microprocessor. In the 80386 and above `EBX` also can address memory data.
* **`ECX` (count):** This acts as a counter for various instructions.
* **`EDX` (data):** `EDX` is a general-purpose registers that holds a part of the result for multiplication or part of the division. In the 80386 and above this register can also address memory data.

### Pointer and Index Register
* **`EBP` (Base Pointer):** `EBP` points to a memory location in all version of the microprocessor for memory data transfers.
* **`ESP` (Stack Pointer):** `ESP` addresses an area of memory called the stack. The stack memory is a data LIFO data structure. The register is referred to as `SP` if used in 16 bit mode and `ESP` if referred to as a 32 bit register.
* **`EDI` (Destination index):** `EDI` often addresses string destination data for the string instruction. It also functions as either a 32-bit (`EDI`) or 16-bit (`DI`) general-purpose register.
* **`ESI` (Source index):** `ESI` can either be used as `ESI` or `SI`. It is often used to address source string data for the string instructions. Like `EDI`, `ESI` also functions as a general-purpose registers.

### Segment Register
![[80386 segment registers.jpg]]

* **`CS` (Code):** The code segment is a section of memory that holds the code used by the microprocessor. The code segment registers defines the starting address of the section of memory holding code.
* **`SS` (Stack):** The stack segment defines the area of memory used for the stack. The stack entry point is determined by the stack segment and stack pointer registers. The `BP` registers also addresses data within the stack segment.
* **`DS` (Data):** The data section contains most data used by a program. Data are accessed in the data segment by an offset address or the contents of other registers that hold the offset address.
* **`ES` (extra):** The extra segment is used to hold information about string transfer and manipulation.
* **`FS` and `GS`:** These are supplement segment registers available in the 80386 and above microprocessors to allow two additional memory segments for access by programs.

### Instruction Pointer (`EIP`)
![[80386 eip eflags.jpg]]

* **`EIP` (Instruction Pointer):** `EIP` addresses the next instruction in a section of memory defined as a code segment. This register is `IP` (16bit) when microprocessor operates in the real mode and `EIP` (32 bits) when 80386 and above operate in protected mode.

### Navigation
* [[80386]]
* [[80386 eflags]]
* [[80386 system registers]]
