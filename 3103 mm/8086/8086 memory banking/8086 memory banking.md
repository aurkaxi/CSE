# 8086 Memory Banking

## Why Memory Banking is Needed
* As 8086 has a **16-bit data bus**, it should be able to access **16-bit data in one cycle**.
* To do so, it needs to read from **2 memory locations**, because one memory location carries only **1 byte** (8 bits), and 16-bit data is stored in two consecutive memory locations.
* However, if both consecutive memory locations are in the same memory chip, they cannot be accessed at the same time because the address bus of a single chip cannot carry two addresses simultaneously.
* Therefore, the **1 MB** memory of 8086 is divided into **two banks**, where each bank provides **8 bits** (1 byte). *(Note: 8085 had an 8-bit data bus, so it did not require memory banking.)*
* The division is done such that any two consecutive memory locations lie in two different chips (alternate locations in each chip).

---

## Even Bank vs. Odd Bank
The **1 MB** address space is split into two **512 KB** banks:

| Feature | Even Bank (Lower Bank) | Odd Bank (Higher Bank) |
| :--- | :--- | :--- |
| **Other Name** | Lower Bank | Higher Bank |
| **Size** | 512 KB | 512 KB |
| **Address Range** | Even addresses: `00000H`, `00002H`, `00004H`, ..., `FFFFEH` | Odd addresses: `00001H`, `00003H`, `00005H`, ..., `FFFFFH` |
| **Role in 16-bit Operation** | Provides the **lower byte** | Provides the **higher byte** |
| **Selection Signal** | Selected when **$A_0 = 0$** | Selected when **$\overline{BHE} = 0$** |

---

### Navigation
* [[8086 memory banking read write]]
