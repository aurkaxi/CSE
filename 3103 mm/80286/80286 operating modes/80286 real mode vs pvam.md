# 80286 Real Mode vs. Protected Virtual Address Mode (PVAM)

| Feature | Real Address Mode | Protected Virtual Address Mode (PVAM) |
| :--- | :--- | :--- |
| **Physical Memory** | Can address only **1 MB** of system memory and acts as a fast 8086 | Can address up to **16 MB** of physical system memory (and **1 GB** virtual) |
| **Virtual Memory** | Does **not** support virtual memory | **Supports** virtual memory |
| **Protection & Multitasking** | No support for memory protection, multitasking, or code privilege levels | Supports memory protection, multitasking, and code privilege levels |
| **Entry / Mode Control** | Default mode after reset (`MSW PE = 0`) | Switched into by setting `MSW PE = 1` (requires hardware reset to return to Real Mode) |

---

### Navigation
* [[80286 operating modes]]
* [[80286 real mode]]
* [[80286 pvam]]
