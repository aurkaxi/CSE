# Memory Segmentation in 8086

* Segmentation means **dividing** the memory into **logically different parts called segments.**
* The process of dividing memory into segments of various sizes is called Segmentation. Segment is just an area in memory.
* 8086 has a **20-bit address bus,** hence it can access $2^{20}$ Bytes i.e. **1MB** memory ($1,048,576$ bytes, address ranging from `00000H` to `FFFFFH`).
* Here the memory is **divided into 4 segments:** Code, Stack, Data and Extra.
* The **max size** of a segment is **64KB** and the **minimum size** is **16 bytes.**
* The **Maximum Size** of a segment is **64KB because offset addresses are of 16 bits.** $2^{16} = 64\text{KB}$ (65536 bytes).
* $\text{Total Segments} = \frac{\text{Total memory available}}{\text{size of each segment}} = \frac{1\text{MB}}{64\text{KB}} = \frac{1024\text{KB}}{64\text{KB}} = \mathbf{16\text{ segments}}$.
* As max size of a segment is 64KB, programmer can create **multiple Code/Stack/Data segments** till the entire 1 MB is utilized, but **only one of each** type will be **currently active.**

![[8086 memory segmentation.jpg]]

---

## Virtual Address & Physical Address Calculation

* Programmer can access each location with a **VIRTUAL ADDRESS.**
* The Virtual Address is a **combination** of **Segment Address and Offset Address.**
  * **Segment Address indicates where the segment is located in the memory (base address)**
  * **Offset Address gives the offset of the target location within the segment.** (Offset is the displacement of the memory location from the starting location of the segment.)
* Segment Registers are used to hold the upper 16-bit of the starting address for each of the segment.
* The BIU always inserts zeros for the LSB of the 20-bit address for a segment, as the segment registers cannot store 20 bits, they only store the upper 16 bits.
* The physical address is calculated by the microprocessor, using the formula:
  $$\textbf{PHYSICAL ADDRESS} = \textbf{SEGMENT ADDRESS} \times \mathbf{10H} + \textbf{OFFSET ADDRESS}$$
* This formula automatically ensures that the **minimum size of a segment is 10H bytes (10H = 16 Bytes).**

### Examples

**Example 1 (`5_memory_segmentation.pdf`):**
If Segment Address = `1234H` and Offset Address is `0005H` then:
$$\text{Physical Address} = 1234\text{H} \times 10\text{H} + 0005\text{H} = 12345\text{H}$$

**Example 2 (`7. 80x86.pdf`):**
Base address `DS = 2222H`, Offset address = `0016H` (`PA = Base Address : Offset = 2222H : 0016H`):
* **Step 1:** Convert DS 16-bit address to 20-bit address — BIU appends `0H` to the LSBs of the base address: `22220H`
* **Step 2:** Retrieve offset address: `0016H`
* **Step 3:** $\text{Physical Address} = \text{Starting Address of Segment (20-bit)} + \text{Offset}$
  ```text
    22220H
  +  0016H
  --------
    22236H
  ```

---

## The 4 Segments

### 1. Code Segment
* This segment is used to hold the **program** to be executed.
* **Instructions are fetched** from the Code Segment.
* **CS** register holds the 16-bit **base** address for this segment.
* **IP** register (Instruction Pointer) holds the 16-bit **offset** address.

### 2. Data Segment
* This segment is used to hold **general data.**
* This segment also holds the **source** operands during **string** operations.
* **DS** register holds the 16-bit **base** address for this segment.
* **BX** register is used to hold the 16-bit **offset** for this segment.
* **SI** register (Source Index) holds the 16-bit **offset** address during String Operations.

### 3. Stack Segment
* This segment holds the **Stack** memory, which operates in LIFO manner.
* **SS** holds its **Base** address.
* **SP** (Stack Pointer) holds the 16-bit **offset** address of the **Top** of the Stack.
* **BP** (Base Pointer) holds the 16-bit **offset** address during **Random Access.**

### 4. Extra Segment
* This segment is used to hold **general data.**
* Additionally, this segment is used as the **destination** during **String Operations.**
* **ES** holds the **Base** Address.
* **DI** holds the **offset** address during string operations.

---

### Navigation
* [[8086 memory segmentation importance]]
