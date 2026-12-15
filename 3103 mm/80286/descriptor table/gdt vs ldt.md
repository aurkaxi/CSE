# GDT vs. LDT

Each descriptor in both tables is **8 bytes** long and shares the same entry structure, but the **Global Descriptor Table (GDT)** and **Local Descriptor Table (LDT)** serve different roles:

| Feature | Global Descriptor Table (GDT) | Local Descriptor Table (LDT) |
| :--- | :--- | :--- |
| **Scope** | Contains descriptors for **global** segments available to all programs (system descriptor) | Contains **application-specific** descriptors (application descriptor) |
| **Primary User** | Used most heavily by the **operating system** | Used by individual **applications / tasks** |
| **Base Address Register** | Stored in **`GDTR`** | Stored in **`LDTR`** |
| **Number of Copies** | Only **one** copy in the system | Can have **many** copies |
| **Runtime Behavior** | Usually does **not** change during execution | Often **changes** when a task switches |
| **Privilege & Storage** | Stores system/privileged segments; also holds the **entry of each LDT** | Cannot store certain privileged types of memory segments |

---

### Navigation
* [[descriptor table]]
* [[80286 pvam]]
