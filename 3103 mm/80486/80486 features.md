# 80486 Features

### Bus, Memory & Cache
* **Data Bus Width:** 32-bit
* **Address Bus:** 32-bit (Memory Size: 4 GB + 8 KB/16 KB cache)
* **On-Chip Cache:** **8 KB** unified level 1 cache for code and data has been added to the CPU. In advanced versions of the 80486 processor, the size of level 1 cache has been increased to **16 KB**.
* **Burst Memory Transfers:** Operates at much faster bus transfers and supports **burst memory reads and writes** to implement fast cache fills.
* **Parity Checking:** Consists of a **parity generator/checker unit** in order to implement parity detection and generation for memory reads and writes.

### Integrated Floating-Point Unit (FPU)
* One of the most obvious features included in 80486 is a **built-in math coprocessor (on-chip FPU)**.
* This coprocessor is essentially the same as the **80387** processor used with an 80386, but being integrated on the chip eliminates the delay in communications between the CPU and FPU, allowing math instructions to execute within very few CPU cycles—about **three times as fast** as an 80386/387 combination.

### Pipelining & Execution Speed
* Retains all complex instruction sets of 80386, and more pipelining has been introduced to improve performance in speed.
* **Five-Stage Pipeline:** For fast execution of complex instructions, the 80486 has a **five-stage pipeline**. **Two** out of the five stages are used for **decoding** the complex instructions and the other **three** stages are used for **execution**.
* **1-Cycle Execution:** Execution time of instructions is significantly reduced. Load, store, and arithmetic instructions are executed in just **one cycle** when data already exists in the cache. The 80486 architecture has been upgraded such that **half of its instructions** are executed in **1 clock cycle** instead of two clock cycles.

### Clocking, Power Management & Testing
* **Clock-Doubling & Clock-Tripling:** Incorporated in faster versions of Intel 80486 CPU. These advanced i486 processors can operate in existing motherboards with **20–33 MHz** bus frequency, while running internally at **two or three times** the bus frequency.
* **Power Management & SMM:** Power management and **System Management Mode (SMM)** of 80486 became a standard feature of the processor.
* **BIST (Built-In Self-Test):** Tests the microprocessor.

### Package & Operating Frequencies
* Packaged in a **168-pin Grid Array (PGA)** package (instead of the 132-pin PGA used for the 80386).
* Operates at **25 MHz, 33 MHz, 50 MHz, 60 MHz, 66 MHz, or 100 MHz** (DX-4).

### Summary of New Features Over 80386
1. **BIST** (built-in self-test) that tests the microprocessor
2. **8 KB Code and data cache**
3. **On-chip FPU** (Floating Point Unit)

---

### Navigation
* [[80486]]
* [[80386 features]]
* [[pentium features]]
