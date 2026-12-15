| **Left** | **Pin** | **Pin** | **Right** |
| -------- | ------- | ------- | --------- |
| PA3      | 1       | 40      | PA4       |
| PA2      | 2       | 39      | PA5       |
| PA1      | 3       | 38      | PA6       |
| PA0      | 4       | 37      | PA7       |
| RD̅      | 5       | 36      | WR̅       |
| CS̅      | 6       | 35      | RESET     |
| GND      | 7       | 34      | D0        |
| A1       | 8       | 33      | D1        |
| A0       | 9       | 32      | D2        |
| PC7      | 10      | 31      | D3        |
| PC6      | 11      | 30      | D4        |
| PC5      | 12      | 29      | D5        |
| PC4      | 13      | 28      | D6        |
| PC0      | 14      | 27      | D7        |
| PC1      | 15      | 26      | Vcc       |
| PC2      | 16      | 25      | PB7       |
| PC3      | 17      | 24      | PB6       |
| PB0      | 18      | 23      | PB5       |
| PB1      | 19      | 22      | PB4       |
| PB2      | 20      | 21      | PB3       |

The **Intel 8255 / 8255A** Programmable Peripheral Interface (PPI) is a **40-pin DIP** IC (also later available in a 44-pin PLCC package) that operates on a **+5 V** regulated power supply and provides **24 programmable parallel I/O pins** along with an **8-bit tri-state bidirectional data bus**.

---

### Pin Configuration (40-Pin DIP)

| Pins | Signal | Description |
| :--- | :--- | :--- |
| **1–4, 37–40** | **$PA_0 – PA_7$** | **Port A (8-bit):** 8-bit programmable I/O lines. Works as buffered input or latched output depending on the control word. Supports Mode 0, Mode 1, and Mode 2. |
| **5** | **$\overline{\text{RD}}$ (Read)** | Active-low input signal. When low ($\overline{\text{RD}} = 0$, $\overline{\text{CS}} = 0$), the CPU reads data or status information from the selected 8255 port onto the data bus. |
| **6** | **$\overline{\text{CS}}$ (Chip Select)** | Active-low input signal. When $\overline{\text{CS}} = 0$, the 8255 is enabled for communication with the microprocessor. Connected to the decoded address lines. |
| **7** | **GND** | Ground reference connection for the IC. |
| **8** | **$A_1$** | Address input line (connected to microprocessor LSB address lines) used with $A_0$ to select Port A, Port B, Port C, or the Control Register. |
| **9** | **$A_0$** | Address input line used with $A_1$ to select Port A, Port B, Port C, or the Control Register. |
| **10–17** | **$PC_0 – PC_7$** | **Port C (8-bit):** Divided into **Port C Upper** ($PC_7–PC_4$, pins 10–13) and **Port C Lower** ($PC_3–PC_0$, pins 14–17). Used as simple I/O (Mode 0), two independent 4-bit ports, handshake/interrupt signals for Ports A & B (Modes 1 & 2), or individual Bit Set/Reset (BSR mode). |
| **18–25** | **$PB_0 – PB_7$** | **Port B (8-bit):** 8-bit programmable I/O lines with an 8-bit input latch and 8-bit buffered/latched output. Supports Mode 0 and Mode 1. |
| **26** | **$V_{CC}$** | +5 V power supply input pin. |
| **27–34** | **$D_0 – D_7$** | **Data Bus:** 8-bit tri-state bidirectional data lines connecting the 8255 to the microprocessor system data bus to transfer port data, control words, and status words. |
| **35** | **RESET** | Active-high input signal. Clears the control register and initializes all 24 port lines ($PA$, $PB$, $PC$) as **inputs** to prevent hardware damage or bus contention at startup/reset. |
| **36** | **$\overline{\text{WR}}$ (Write)** | Active-low input signal. When low ($\overline{\text{WR}} = 0$, $\overline{\text{CS}} = 0$), the CPU writes data or a control word from the data bus into the selected port or Control Word Register. |

---

### Port & Control Register Selection

Address lines **$A_1, A_0$** work with **$\overline{\text{CS}}$**, **$\overline{\text{RD}}$**, and **$\overline{\text{WR}}$** to select the internal register and operation direction:

| $\overline{\text{CS}}$ | $A_1$ | $A_0$ | $\overline{\text{RD}}$ | $\overline{\text{WR}}$ | Operation / Selection |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `0` | `0` | `0` | `0` | `1` | **Input (Read):** Port A $\rightarrow$ Data Bus |
| `0` | `0` | `1` | `0` | `1` | **Input (Read):** Port B $\rightarrow$ Data Bus |
| `0` | `1` | `0` | `0` | `1` | **Input (Read):** Port C $\rightarrow$ Data Bus |
| `0` | `0` | `0` | `1` | `0` | **Output (Write):** Data Bus $\rightarrow$ Port A |
| `0` | `0` | `1` | `1` | `0` | **Output (Write):** Data Bus $\rightarrow$ Port B |
| `0` | `1` | `0` | `1` | `0` | **Output (Write):** Data Bus $\rightarrow$ Port C |
| `0` | `1` | `1` | `1` | `0` | **Output (Write):** Data Bus $\rightarrow$ Control Word Register |
| `1` | `X` | `X` | `X` | `X` | Chip not selected (Data Bus tri-stated) |

---

### Navigation
* [[8255 block diagram]]
