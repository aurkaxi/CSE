# 8086 Memory Read and Write Timing Diagrams

In **Minimum Mode** (`MN/MX' = 1`), every 8086 bus cycle (Memory Read or Memory Write) consists of at least **four clock cycles (T-states)**: **`T1`**, **`T2`**, **`T3`**, and **`T4`**. If the memory or I/O device is slow, one or more **Wait States (`Tw`)** are inserted between `T3` and `T4` (or `T2` and `T3` via `READY`).

---

### 1. Memory Read Operation (`M/IO' = 1`, `RD' = 0`)

![[8086 memory read timing.png]]

1. **`T1` State (Address & Latching):**
   * The 8086 places the 20-bit memory address on `AD0–AD15` and `A16/S3–A19/S6` (along with `BHE'/S7`).
   * **`ALE = 1`** is pulsed so external latches (`74LS373` / `8282`) capture the address on the falling edge of `ALE`.
   * **`M/IO' = 1`** indicates a memory operation, and **`DT/R' = 0`** sets data transceivers (`8286`) to **receive** data.
2. **`T2` State (Bus Tri-state & Read Strobe):**
   * Address is removed from `AD0–AD15`, and the multiplexed bus is **tri-stated** to change direction.
   * Status bits `S3–S7` appear on `A16/S3–A19/S6` and `BHE'/S7`.
   * **`RD' = 0`** goes active low to signal memory to place data onto the bus.
   * **`DEN' = 0`** enables the `8286` data transceivers.
3. **`T3` State (Data Transfer & `READY` Check):**
   * The addressed memory places valid data onto `D0–D15`, and the 8086 **samples/reads the data**.
   * **`READY`** is checked: if `READY = 0`, **Wait States (`Tw`)** are inserted until `READY = 1`.
4. **`T4` State (Cycle Completion):**
   * **`RD'`** returns high (`1`), **`DEN'`** goes high (`1`), and the memory/transceivers tri-state their bus drivers in preparation for the next bus cycle.

---

### 2. Memory Write Operation (`M/IO' = 1`, `WR' = 0`)

![[8086 memory write timing.png]]

1. **`T1` State (Address & Latching):**
   * The 8086 outputs the 20-bit memory address (`AD0–AD15`, `A16/S3–A19/S6`) and `BHE'/S7`.
   * **`ALE = 1`** latches the address into external `74LS373` / `8282` latches.
   * **`M/IO' = 1`** selects memory, and **`DT/R' = 1`** sets `8286` transceivers to **transmit** data from the processor.
2. **`T2` State (Data Output & Write Strobe):**
   * The 8086 places the **output data** to be written onto `AD0–AD15` (no tri-state gap is needed since the processor itself drives the data).
   * **`WR' = 0`** goes active low at the beginning of `T2`, and **`DEN' = 0`** enables the data transceivers.
   * `A0` and `BHE'` select the byte(s) or word in memory.
3. **`T3` State (Hold & `READY` Check):**
   * Data remains valid on the bus while memory latches/writes it.
   * If `READY = 0`, Wait States (`Tw`) are inserted for slower memory.
4. **`T4` State (Write Completion):**
   * **`WR'`** returns high (`1`)—memory completes the write on the trailing edge of `WR'`.
   * Data is held until the middle of `T4`, after which **`DEN'`** goes high (`1`) and bus signals deactivate.

---

### Navigation
* [[8086 bus demultiplexing]]
* [[8086 pin functions]]
* [[minimum mode vs maximum mode]]
