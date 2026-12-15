# Importance of Memory Segmentation in 8086

## Need for Segmentation
* Memory is huge collection of bytes. In order to organize these bytes in an efficient manner Segmentation is used.
* 8086 has a **20-bit address bus,** hence it can access $2^{20}$ Bytes i.e. **1MB** memory.
* But this also means that **Physical address** will now be **20 bit.**
* It is **not possible** to work with a **20 bit address** as it is **not** a **byte compatible** number. (20 bits is two and a half bytes).
* To avoid working with this incompatible number, we **create a virtual model** of the memory.
* Since both, Segment Address and Offset Address are **16 bits each,** they both are **compatible numbers** and can be easily used by the programmer.
* Moreover, **Segment Address is given only in the beginning** of the program, to initialize the segment. Thereafter, we **only give offset address.**
* **Hence we can access 1 MB memory using only a 16 bit offset address for most part of the program. This is the advantage of segmentation.**
* Moreover, dividing Code, stack and Data into different segments, makes the memory **more organized and prevents accidental overwrites** between them.

---

## Advantages of Segmentation
1. It permits the programmer to access 1MB **using only 16-bit address.**
2. It **divides** the **memory logically** to store Instructions, Data and Stack separately.

---

## Disadvantage of Segmentation
1. Although the total memory is $16 \times 64\text{ KB}$, **at a time only $4 \times 64\text{ KB}$ memory can be accessed.**
