# CT FEC — Q8: Interface Two 4K × 8-Bit Memory Chips at `F000H` (`F0000H`)

**Question:** Interface two $4\text{K} \times 8\text{-bit}$ memory chips at address `F000H` of 8086 MP.

*(Note: Because the 8086 uses a 20-bit physical address bus $A_{19}\text{--}A_0$, `F000H` denotes the 20-bit starting physical address **`F0000H`**, i.e., segment `F000H`, offset `0000H`.)*

---

## 1. Memory Calculations

* **Number of Chips:** Two $4\text{K} \times 8\text{-bit}$ chips ($8\text{ KB}$ total).
  * Because 8086 has a 16-bit data bus ($D_{15}\text{--}D_0$), the two 8-bit chips are organized as a bank pair:
    * **Chip 1 — Lower / Even Bank (LB):** Connected to $D_7\text{--}D_0$, selected when $A_0 = 0$.
    * **Chip 2 — Higher / Odd Bank (HB):** Connected to $D_{15}\text{--}D_8$, selected when $\overline{BHE} = 0$.
* **Address Lines per Chip:**
  $$\text{Single chip size} = 4\text{ KB} = 4 \times 1024 = 4096 = 2^{12}\text{ bytes} \rightarrow \mathbf{12\text{ address lines}}$$
  * Since $A_0$ selects the Lower Bank, the chip's address pins $A_{11}\text{--}A_0$ connect to **$A_{12}\text{--}A_1$** of the 8086 address bus.
* **Address Range:**
  $$\text{Total size} = 8\text{ KB} = 2000\text{H bytes}$$
  $$\text{Ending Address} = \text{F0000H} + 1\text{FFFH} = \mathbf{\text{F1FFFH}}$$

---

## 2. Memory Map

| Memory Chip | Bank | $A_{19}\text{--}A_{16}$ | $A_{15}\text{--}A_{13}$ | $A_{12}\text{--}A_1$ | $A_0$ | Physical Address Range |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Chip 1 (4K × 8)** | **LB** ($D_7\text{--}D_0$) | `1111` | `000` | `0000 0000 0000` .. `1111 1111 1111` | `0` | `F0000H` – `F1FFEH` |
| **Chip 2 (4K × 8)** | **HB** ($D_{15}\text{--}D_8$) | `1111` | `000` | `0000 0000 0000` .. `1111 1111 1111` | `1` | `F0001H` – `F1FFFH` |

---

## 3. Address Decoding & Bank Selection Logic

The upper 7 address lines **$A_{19}\text{--}A_{13} = 1111\;000$** remain fixed across the entire `F0000H`–`F1FFFH` range and are decoded using a **3:8 decoder (IC 74138)**:

* **74138 Select Inputs:** $C = A_{15},\; B = A_{14},\; A = A_{13}$ (for `000`, output **$\overline{Y_0}$** goes LOW).
* **74138 Enable Pins:**
  * $G_1 = A_{19}$ (HIGH when $A_{19} = 1$)
  * $\overline{G_{2A}} = \overline{A_{18} \cdot A_{17} \cdot A_{16}}$ (via a 3-input NAND gate; LOW when $A_{18} = A_{17} = A_{16} = 1$)
  * $\overline{G_{2B}} = \text{GND}$ (always LOW)
* **Chip Select ($\overline{CS}$) & Bank Gating:**
  * **Chip 1 (LB):** $\overline{CS_1} = \overline{Y_0} + A_0$ (OR gate; active LOW when $\overline{Y_0} = 0$ and $A_0 = 0$)
  * **Chip 2 (HB):** $\overline{CS_2} = \overline{Y_0} + \overline{BHE}$ (OR gate; active LOW when $\overline{Y_0} = 0$ and $\overline{BHE} = 0$)
* **Control Signals:**
  * Connect **$\overline{OE}$** of both chips to **$\overline{MRDC}$** (Maximum Mode) or **$\overline{MEMR}$** (Minimum Mode).
  * If interfacing **RAM**, connect **$\overline{WE}$** of both chips to **$\overline{MWTC}$** (Maximum Mode) or **$\overline{MEMW}$** (Minimum Mode). *(If EPROM/ROM, omit $\overline{WE}$.)*

---

## 4. Interfacing Block Diagram

```mermaid
flowchart LR
    subgraph DEC["IC 74138 (3:8 Decoder)"]
        direction TB
        G1["G1 ← A₁₉"]
        G2A["G2A' ← NAND(A₁₈, A₁₇, A₁₆)"]
        G2B["G2B' ← GND"]
        SEL["C, B, A ← A₁₅, A₁₄, A₁₃"]
        Y0["Y0' (Active for F0000H–F1FFFH)"]
    end

    OR1["OR Gate (LB)"]
    OR2["OR Gate (HB)"]

    subgraph LB["Chip 1: 4K × 8 (Lower Bank)"]
        direction TB
        LB_A["A₁₁–A₀ ← A₁₂–A₁"]
        LB_D["D₇–D₀ ↔ D₇–D₀"]
        LB_CTRL["OE' ← MRDC', WE' ← MWTC' (if RAM)"]
        LB_CS["CS'"]
    end

    subgraph HB["Chip 2: 4K × 8 (Higher Bank)"]
        direction TB
        HB_A["A₁₁–A₀ ← A₁₂–A₁"]
        HB_D["D₇–D₀ ↔ D₁₅–D₈"]
        HB_CTRL["OE' ← MRDC', WE' ← MWTC' (if RAM)"]
        HB_CS["CS'"]
    end

    Y0 --> OR1
    A0["A₀"] --> OR1
    OR1 --> LB_CS

    Y0 --> OR2
    BHE["BHE'"] --> OR2
    OR2 --> HB_CS
```

---

### Navigation
* [[_ct fec]]
* [[8086 memory interfacing]]
* [[8086 memory banking]]
