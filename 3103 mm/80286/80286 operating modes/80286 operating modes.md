# 80286 Operating Modes

The **80286** microprocessor operates in two distinct modes:

1. **[[80286 real mode|Real Address Mode]]:**
   * Default mode on reset (`MSW PE = 0`).
   * Compatible with existing 8086/8088 software; addresses up to **1 MB** of physical memory.
2. **[[80286 pvam|Protected Virtual Address Mode (PVAM)]]:**
   * Entered by setting `MSW PE = 1`.
   * Enables the on-chip MMU, memory protection, multitasking, privilege levels, **16 MB** of physical memory, and up to **1 GB** of virtual memory.

---

### Navigation
* [[80286 real mode]]
* [[80286 pvam]]
* [[80286 real mode vs pvam]]
