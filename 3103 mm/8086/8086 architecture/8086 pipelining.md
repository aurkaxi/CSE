# 8086 Pipelining (BIU & EU)

**Pipelining** is the process of **fetching the next instruction while executing the current instruction**.

Even though the 8086 microprocessor has **no separate "pipeline unit,"** it achieves **2-stage pipelining** by dividing its internal architecture into two independent functional units that operate in parallel:
1. **Bus Interface Unit (BIU)** (Fetch stage)
2. **Execution Unit (EU)** (Decode & Execute stage)

---

## How BIU and EU Work Together to Achieve Pipelining

1. **Parallel Operation:**
   * The **BIU** handles all external bus operations (generating 20-bit physical addresses, fetching instructions from memory, and transferring data with memory/I/O) in synchronization with **bus cycles**.
   * The **EU** has no direct connection to the system bus; it focuses solely on fetching instructions from the BIU's queue, decoding them, and executing them in synchronization with **T-states** (clock cycles).
2. **6-Byte Pre-Fetch Queue (FIFO RAM):**
   * While the **EU** is decoding and executing the current instruction, the **BIU** pre-fetches up to **6 instruction bytes** ahead from the Code Segment (`CS × 10H + IP`) and stores them in a **6-byte FIFO instruction queue**.
   * Whenever the **EU** finishes executing an instruction, it immediately reads the next instruction byte(s) directly from the queue instead of waiting for a slow external memory fetch.
3. **Queue Refill Mechanism:**
   * The 6-byte queue is refilled by the **BIU** whenever **at least 2 bytes are empty**, because the 8086 has a **16-bit data bus** (2 bytes per bus cycle).
4. **Speedup Over Non-Pipelined CPUs:**
   * In a non-pipelined processor (e.g., 8085), fetching and executing happen sequentially (`F1 → E1 → F2 → E2`).
   * In 8086, fetching and executing overlap (`F2, F3, F4...` happen in the BIU while `E1, E2, E3...` happen in the EU), reducing idle time and increasing efficiency.

---

## When Pipelining Fails (Branching)

* Pipelining fails when a **branch instruction** (e.g., `JMP`, `CALL`, `RET`, conditional jump) occurs, because the pre-fetched instructions sitting in the queue are from sequential addresses and are no longer valid.
* As soon as the 8086 detects a branch, it **clears/discards the entire 6-byte queue**, updates `IP` (and `CS` if far), fetches the next 6 bytes from the new target address, and pipelining resumes.

---

### Navigation
* [[8086 arch]]
* [[biu components]]
* [[biu functions]]
* [[eu functions]]
