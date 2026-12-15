# 80286 Flag Register

![[80286 flag register.jpg]]

The **80286 Flag Register** retains all 9 active flags of the 8086 (`CF`, `PF`, `AF`, `ZF`, `SF`, `TF`, `IF`, `DF`, `OF`) and adds **system flags** (`IOPL` and `NT`) to reflect the current status of the machine in protected mode (bit 15 is undefined/reserved).

### System Flags
1. **`IOPL` — I/O Privilege Level Flag (2 bits, bits 13–12):**
   * Used in protected mode to hold the I/O privilege level from **`0` to `3`**.
   * **`0`** assigns the **highest** privilege level, whereas **`3`** assigns the **lowest** privilege level.
2. **`NT` — Nested Task Flag (bit 14):**
   * Used in protected mode.
   * Set (`1`) when one task invokes another task.

---

### Navigation
* [[80286 registers]]
* [[80286 msw]]
* [[8086 flag registers]]
