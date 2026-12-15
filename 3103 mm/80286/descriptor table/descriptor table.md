# Descriptor Table

![[80286 protected mode descriptor addressing.jpg]]

A **descriptor** is an **8-byte** block of contiguous memory locations containing information about a memory segment:
1. **Segment base address**
2. **Segment limit**
3. **Segment type**
4. **Privilege level** (prevents unauthorized access)
5. **Segment availability** in physical memory
6. **Descriptor type**
7. **Segment use** by another task

### Use of a Descriptor Table
* A segment **cannot be accessed** if its descriptor does not exist in either the **LDT** or **GDT**.
* A set of descriptors (a **descriptor table**) arranged in proper sequence describes the complete program.
* The descriptor defines the **location, length, and access rights** of the memory segment.
* The **selector** (located in the segment register, containing an `Index` and Table Indicator `TI`) selects one descriptor from either the **GDT** (via `GDTR`) or **LDT** (via `LDTR`).

---

### Navigation
* [[gdt vs ldt]]
* [[80286 pvam]]
