# 8086 Programmer's Model (Software Model)

The **Programmer’s Model** (also called the **Software Model**) is the basic layout of the 8086 processor from the programmer’s point of view—showing the resources available while writing programs across three main aspects: **Registers**, **Flags**, and **Memory**.

---

### 8086 Software Model

```mermaid
flowchart LR
    subgraph MPU["8088 / 8086 MPU"]
        direction TB
        IP["IP (Instruction Pointer)"]
        subgraph SEG["Segment Registers"]
            CS["CS"]
            DS["DS"]
            SS["SS"]
            ES["ES"]
        end
        subgraph GPR["General Purpose Registers"]
            AX["AH | AL (AX)"]
            BX["BH | BL (BX)"]
            CX["CH | CL (CX)"]
            DX["DH | DL (DX)"]
        end
        subgraph PTR["Pointers & Index Registers"]
            SP["SP"]
            BP["BP"]
            SI["SI"]
            DI["DI"]
        end
        SR["SR (Status / Flag Register)"]
    end

    subgraph MEM["External Memory Address Space (00000H – FFFFFH)"]
        direction TB
        CSEG["Code Segment (64 K bytes)"]
        DSEG["Data Segment (64 K bytes)"]
        SSEG["Stack Segment (64 K bytes)"]
        ESEG["Extra Segment (64 K bytes)"]
    end

    CS --> CSEG
    DS --> DSEG
    SS --> SSEG
    ES --> ESEG
```

---

### 1. Registers

#### General Purpose Registers (`AX`, `BX`, `CX`, `DX`)
* Freely available to the programmer to store data during programs.
* Each 16-bit register can be used as a combined 16-bit register or split into two independent 8-bit registers (e.g., loading `4000H` into `AX` sets `AH = 40H` and `AL = 00H`).
* Each general-purpose register also has special uses:
  * **`AX` (Accumulator):**
    * Acts as the accumulator during `MUL` and `DIV`.
    * Implied operand in instructions like `DAA`, `DAS`.
    * Transfers data during I/O instructions `IN` and `OUT`.
    * Holds data during string instructions `LODS`, `STOS`, `SCAS`.
    * *Note:* Keep `AX` free if the program needs `MUL`, `DIV`, or `DAA`, as no other register can perform these operations.
  * **`BX` (Base / Memory Pointer):**
    * The only general-purpose register that can be used for indirect addressing to point to a memory address (e.g., initialized to the first address and incremented in a loop).
  * **`CX` (Count Register):**
    * Holds the loop count in repetitive instructions like `LOOP` (whereas `JNZ` allows the count in any register).
    * Holds the count for the `REP` prefix in string instructions.
    * `CL` holds the shift/rotate count in Rotate and Shift operations.
  * **`DX` (Data Register / Accumulator Extension):**
    * Holds the upper 16 bits of the 32-bit result during 16-bit `MUL` (`DX:AX`).
    * Holds the upper 16 bits of the 32-bit dividend during 32-bit ÷ 16-bit `DIV`.
    * Holds the 16-bit I/O port address for variable port addressing in I/O operations.

#### Segment, Pointer & Index Registers (Shown in the Software Model)
* **Segment Registers (`CS`, `DS`, `SS`, `ES`):** Point to the Code, Data, Stack, and Extra segments in external memory.
* **Pointer & Index Registers (`IP`, `SP`, `BP`, `SI`, `DI`):** Instruction Pointer, Stack Pointer, Base Pointer, Source Index, and Destination Index.

---

### 2. Flags (`SR` — Status Register)

The 8086 has **9 active flags** in total:
* **3 Control Flags:** `DF` (Direction), `IF` (Interrupt), `TF` (Trap).
* **6 Status Flags:** `OF` (Overflow), `SF` (Sign), `ZF` (Zero), `AF` (Auxiliary Carry), `PF` (Parity), `CF` / `CY` (Carry).

#### Most Commonly Used Flags by the Programmer
* **`CY` (Carry Flag):**
  * Set to `1` when there is a carry during addition or a borrow during subtraction.
  * Checked after `ADD` / `SUB` instructions and after `CMP` (`CY = 1` indicates the first operand is smaller).
  * Used to test even/odd numbers (rotate LSB into `CY`) and positive/negative numbers (rotate MSB into `CY`).
* **`ZF` (Zero Flag):**
  * Set to `1` when the result is zero.
  * Checked by `JNZ` to see if the loop count has reached zero, and after `CMP` to check if the two operands are equal.

---

### 3. External Memory Address Space

* External memory spans from **`00000H` to `FFFFFH`** (1 MB).
* Four active **64 KB segments** are addressed by the segment registers:
  * **Code Segment (64 KB)** $\leftarrow$ `CS`
  * **Data Segment (64 KB)** $\leftarrow$ `DS`
  * **Stack Segment (64 KB)** $\leftarrow$ `SS`
  * **Extra Segment (64 KB)** $\leftarrow$ `ES`
