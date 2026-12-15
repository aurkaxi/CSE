# 8086 Bus De-Multiplexing (`ALE`)

The **8086** microprocessor uses **time-multiplexing** on its pins to reduce pin count and fit into a 40-pin DIP package:
* **`AD0–AD15`:** Carry lower 16-bit address lines (`A0–A15`) during **`T1`**, and 16-bit data (`D0–D15`) during **`T2–T4`**.
* **`A16/S3–A19/S6` and `BHE'/S7`:** Carry upper address lines (`A16–A19`) and `BHE'` during **`T1`**, and status signals (`S3–S7`) during **`T2–T4`**.

Because memory and I/O devices require a **stable, valid address throughout the entire read or write bus cycle**, the multiplexed address/data and address/status lines must be **de-multiplexed** externally before interfacing with memory or I/O.

![[8086 bus demultiplexing.png]]

---

### De-Multiplexing Process Using `ALE`

1. **Address Output & `ALE = 1` (During `T1`):**
   * During the first clock state (**`T1`**), the 8086 places the 20-bit address (`A0–A19`) and `BHE'` onto the multiplexed pins (`AD0–AD15`, `A16/S3–A19/S6`, `BHE'/S7`).
   * Simultaneously, the 8086 drives **`ALE` (Address Latch Enable) = `1`**.
   * **`ALE`** is connected to the Latch Enable (`G` / `STB`) pin of **three 8-bit transparent latches (`74LS373` or `8282`)** whose Output Enable (`OC'` / `OE'`) pins are grounded. While `ALE = 1`, the latch outputs follow the address inputs.
2. **Address Latching (`ALE` Falling Edge `1 → 0`):**
   * At the end of **`T1`**, **`ALE` transitions from `1` to `0`**.
   * On this negative edge, the three `74LS373` / `8282` latches **capture and hold** the 20-bit address (`A0–A19`) and `BHE'` on their outputs for the remainder of the bus cycle (`T2–T4`):
     * **Latch 1:** `AD0–AD7` → `A0–A7` (8 bits)
     * **Latch 2:** `AD8–AD15` → `A8–A15` (8 bits)
     * **Latch 3:** `A16/S3–A19/S6` and `BHE'/S7` → `A16–A19` and `BHE'` (5 bits, partially used)
3. **Data Transfer (`T2–T4`):**
   * Once the address is safely latched, the 8086 frees `AD0–AD15` to act as the **16-bit bidirectional data bus (`D0–D15`)** during `T2`, `T3`, and `T4`.
   * In buffered systems, **two 8-bit bidirectional transceivers (`74LS245` / `8286`)** separate the data bus, enabled by **`DEN'` = `0`** with direction controlled by **`DT/R'`** (`1` = transmit/write, `0` = receive/read).

---

### Navigation
* [[8086 pin functions]]
* [[8086 pinout]]
* [[8086 memory read write timing]]
