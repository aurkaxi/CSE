# 80286 Architecture

![[80286 architecture.png]]

The **80286** architecture is organized into a pipeline containing **4 separate processing units** operating in parallel:

1. **Bus Unit (BU)**
2. **Instruction Unit (IU)**
3. **Execution Unit (EU)**
4. **Address Unit (AU)**

---

### 1. Bus Unit (BU)
Contains address latches and drivers, data transceivers, bus control circuitry, instruction pre-fetcher, processor extension interface, and a **6-byte prefetch queue**.

* Performs all memory and I/O read and write operations.
* Pre-fetches instruction bytes whenever the bus is idle and places them into the **6-byte prefetch queue**.
* Controls data transfer to and from processor extension devices such as the **80287** math coprocessor.

---

### 2. Instruction Unit (IU)
Contains the **instruction decoder** and a **3 decoded instruction queue**.

* Fully decodes up to **3 prefetched instructions** and holds them in a queue so the EU can access them immediately.
* Speeds up processing through instruction pipelining.

---

### 3. Execution Unit (EU)
Includes the **ALU**, **Control Unit**, general-purpose, index, and pointer **registers**, **Flag Register**, and the 16-bit **Machine Status Word (MSW)**.

* Sequentially executes the decoded instructions received from the Instruction Unit.
* Stores ALU results in the register bank or sends them out over the data bus.

---

### 4. Address Unit (AU)
Consists of **segment registers** (segment bases and sizes), an **offset adder**, a **segment limit checker**, and a **physical address adder**.

* Computes the physical address sent to memory or I/O by the Bus Unit:
  * **Real Address Mode:** Computes a 20-bit address from segment base (`CS`, `DS`, `ES`, `SS`) and offset (`IP`, `BP`, `SI`, `DI`, `SP`) like the 8086 (max **1 MB**).
  * **Protected Virtual Address Mode (PVAM):** Acts as an **MMU** using all **24 address lines** to access up to **16 MB** of physical memory, and up to **1 GB** of virtual memory using the descriptor table scheme.

---

### Navigation
* [[80286]]
* [[80286 registers]]
* [[80286 operating modes]]
