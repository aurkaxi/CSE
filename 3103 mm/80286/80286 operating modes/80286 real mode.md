# 80286 Real Mode

![[80286 real mode addressing.jpg]]

In **Real Address Mode**, the 80286 acts as a fast 8086:
* The **Address Unit (AU)** computes a **20-bit physical address** using segment base and offset (`Segment × 10H + Offset`).
* Maximum physical address space allowed is **1 MB**, divided into **16 segments** of **64 KB** each.
* When the 80286 is **reset**, it always starts execution in Real Mode (`MSW PE = 0`).

### Tasks Carried Out in Real Mode
1. Initializes `IP` and other registers of the 80286.
2. Initializes peripherals.
3. Enables interrupts.
4. Sets up the descriptor table.
5. Prepares the system for entering **Protected Virtual Address Mode (PVAM)**.

### Reserved Memory Areas
![[80286 real mode reserved areas.jpg]]

| Area | Address Range |
| :--- | :--- |
| **IVT (1 KB)** | `00000H` – `003FFH` |
| **System Initialization** | `FFFF0H` – `FFFFFH` |

---

### Navigation
* [[80286 operating modes]]
* [[80286 pvam]]
* [[80286 real mode vs pvam]]
