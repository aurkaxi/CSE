# 8086 Memory Interfacing

Interfacing memory to the 8086 microprocessor involves connecting RAM and EPROM/ROM chips to the 20-bit address bus ($A_{19}\text{--}A_0$), the 16-bit data bus ($D_{15}\text{--}D_0$), and the memory control signals while respecting 8086 **Even (Lower) and Odd (Higher) memory banking**.

---

## General Design Steps

1. **Calculate Number of Chips Required:**
   $$\text{Number of chips} = \frac{\text{Required memory size}}{\text{Available single-chip size}}$$
   * Because 8086 has a 16-bit data bus, byte-organized (8-bit) memory chips are arranged in **pairs**: one for the **Lower/Even Bank ($D_7\text{--}D_0$)** and one for the **Higher/Odd Bank ($D_{15}\text{--}D_8$)**.
2. **Determine Address Lines per Chip:**
   * A chip of size $2^n \text{ bytes}$ requires $n$ address lines.
   * Because $A_0$ is used to select the Lower Bank (and $\overline{BHE}$ selects the Higher Bank), the chip's address pins connect to **$A_1\text{--}A_n$** of the 8086 address bus.
3. **Assign the Memory Map (Address Range):**
   * **RAM** typically starts from the lowest address (`00000H`, where the Interrupt Vector Table resides).
   * **EPROM** typically ends at the highest address (`FFFFFH`, where the reset vector `FFFF0H` resides), so its starting address is:
     $$\text{Starting Address} = \text{FFFFFH} - (\text{Total EPROM size} - 1)$$
4. **Bank & Chip Select ($\overline{CS}$) Logic:**
   * **Lower Bank (LB) chips ($D_7\text{--}D_0$):** $\overline{CS} = \text{Decoder Output} + A_0$ (active when decoder output $= 0$ and $A_0 = 0$).
   * **Higher Bank (HB) chips ($D_{15}\text{--}D_8$):** $\overline{CS} = \text{Decoder Output} + \overline{BHE}$ (active when decoder output $= 0$ and $\overline{BHE} = 0$).
   * Remaining upper address lines are decoded using a **3:8 decoder (IC 74138)** and logic gates.
5. **Connect Control Signals:**
   * **RAM:** $\overline{OE} \leftarrow \overline{MRDC}$ (or $\overline{MEMR}$), $\overline{WE} \leftarrow \overline{MWTC}$ (or $\overline{MEMW}$).
   * **EPROM:** $\overline{OE} \leftarrow \overline{MRDC}$ (or $\overline{MEMR}$); read-only, so no $\overline{WE}$ connection.

---

## Worked Example: 32 KB EPROM + 128 KB RAM (`8086_mem_designing.pdf`)

**Problem:** Interface **32 KB EPROM** (using 16 KB chips) and **128 KB RAM** (using 32 KB chips) with an 8086 Maximum Mode system.

### 1. Memory Calculations
* **EPROM:**
  * Required $= 32\text{ KB}$, Available $= 16\text{ KB} \rightarrow \mathbf{2\text{ chips}}$ (1 LB, 1 HB).
  * Starting address $= \text{FFFFFH} - 7\text{FFFH} = \mathbf{\text{F8000H}}$ (Range: `F8000H`–`FFFFFH`).
  * Single chip size $= 16\text{ KB} = 2^4 \times 2^{10} = 2^{14} \rightarrow \mathbf{14\text{ address lines}}$ ($A_{14}\text{--}A_1$ connected to chip $A_{13}\text{--}A_0$).
* **RAM:**
  * Required $= 128\text{ KB}$, Available $= 32\text{ KB} \rightarrow \mathbf{4\text{ chips}}$ (2 pairs: LB + HB).
  * Starting address $= \mathbf{\text{00000H}}$ (Range: `00000H`–`1FFFFH`).
  * Single chip size $= 32\text{ KB} = 2^5 \times 2^{10} = 2^{15} \rightarrow \mathbf{15\text{ address lines}}$ ($A_{15}\text{--}A_1$ connected to chip $A_{14}\text{--}A_0$).

### 2. Memory Map

| Memory Chip | $A_{19}\text{--}A_{16}$ | $A_{15}$ | $A_{14}\text{--}A_1$ | $A_0$ | Address Range |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **RAM 1 (LB)** | `0000` | `0`..`1` | `0..0` .. `1..1` | `0` | `00000H` – `0FFFEH` |
| **RAM 2 (HB)** | `0000` | `0`..`1` | `0..0` .. `1..1` | `1` | `00001H` – `0FFFFH` |
| **RAM 3 (LB)** | `0001` | `0`..`1` | `0..0` .. `1..1` | `0` | `10000H` – `1FFFEH` |
| **RAM 4 (HB)** | `0001` | `0`..`1` | `0..0` .. `1..1` | `1` | `10001H` – `1FFFFH` |
| **EPROM 1 (LB)** | `1111` | `1` | `0..0` .. `1..1` | `0` | `F8000H` – `FFFFEH` |
| **EPROM 2 (HB)** | `1111` | `1` | `0..0` .. `1..1` | `1` | `F8001H` – `FFFFFH` |

### 3. Address Decoding (IC 74138)
* **Inputs to 74138:** $C = A_{18},\; B = A_{17},\; A = A_{16}$, with $G_1 = V_{CC}$ and $\overline{G_{2A}} = \overline{G_{2B}} = \text{GND}$.
* **Chip Select Decoding:**
  * **RAM 1 & RAM 2:** $\overline{Y_0}$ ORed with $A_{19}$ (active when $A_{19}\text{--}A_{16} = 0000$).
  * **RAM 3 & RAM 4:** $\overline{Y_1}$ ORed with $A_{19}$ (active when $A_{19}\text{--}A_{16} = 0001$).
  * **EPROM 1 & EPROM 2:** $\overline{Y_7}$ ORed with $\overline{A_{19} \cdot A_{15}}$ (active when $A_{19}\text{--}A_{15} = 11111$).
* **Bank Selection:** Each LB chip's $\overline{CS}$ is gated with $A_0$ (via OR gate) and connected to $D_7\text{--}D_0$; each HB chip's $\overline{CS}$ is gated with $\overline{BHE}$ (via OR gate) and connected to $D_{15}\text{--}D_8$.

---

### Navigation
* [[8086 memory banking]]
* [[8086 memory banking read write]]
