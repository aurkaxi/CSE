# CT FEC — Q10: 8255 PPI Interfacing for 8 Keys & 7-Segment Display (Base Address `ABC0H`)

**Question:** Design and interface I/O ports using 8255 PPI to read 8 keys and send the data at 7-segment display. (Assume port address start at `ABC0H`.)

---

## 1. Port Assignment & Control Word (Mode 0)

Since 8 keys and a 7-segment display do not require handshaking, the 8255 PPI is operated in **Mode 0 (Simple I/O)**:
* **Port A (`PA0–PA7`):** Configured as **Input** to read the **8 keys** (connected with pull-up resistors to `+5V` and grounded when pressed, so a pressed key reads `0`).
* **Port B (`PB0–PB7`):** Configured as **Output** to drive a **Common-Anode 7-Segment Display** (`a–g, dp` via current-limiting resistors, where logic `0` turns a segment ON).
* **Port C (`PC0–PC7`):** Unused (configured as Output `0`).

### Control Word Calculation
| Bit | $D_7$ | $D_6$ | $D_5$ | $D_4$ | $D_3$ | $D_2$ | $D_1$ | $D_0$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Function** | I/O Mode | Port A Mode (`00` = Mode 0) | Port A Mode | Port A (`1` = Input) | Port C Upper (`0` = Output) | Port B Mode (`0` = Mode 0) | Port B (`0` = Output) | Port C Lower (`0` = Output) |
| **Value** | `1` | `0` | `0` | `1` | `0` | `0` | `0` | `0` |

$$\text{Control Word} = 1001\;0000_2 = \mathbf{90\text{H}}$$

---

## 2. Port Address Decoding (Starting at `ABC0H`)

To interface the 8-bit 8255 (`D0–D7`) with the 8086 **Lower Data Bus (`D0–D7`)**, **$A_0 = 0$** is used to enable the lower bank, and 8086 address lines **$A_2, A_1$** connect to the 8255's internal select pins **$A_1, A_0$**, giving **even-aligned port addresses** starting at `ABC0H`:

| $A_{15}\text{–}A_{12}$ (`A`) | $A_{11}\text{–}A_8$ (`B`) | $A_7\text{–}A_4$ (`C`) | $A_3$ | $A_2$ (`8255 A1`) | $A_1$ (`8255 A0`) | $A_0$ | Port Selected | Hex Address |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| `1010` | `1011` | `1100` | `0` | `0` | `0` | `0` | **Port A** (8 Keys Input) | **`ABC0H`** |
| `1010` | `1011` | `1100` | `0` | `0` | `1` | `0` | **Port B** (7-Segment Output) | **`ABC2H`** |
| `1010` | `1011` | `1100` | `0` | `1` | `0` | `0` | **Port C** (Unused) | **`ABC4H`** |
| `1010` | `1011` | `1100` | `0` | `1` | `1` | `0` | **Control Register** | **`ABC6H`** |

* **Chip Select ($\overline{\text{CS}}$) Logic:** Active LOW when $\text{M/}\overline{\text{IO}} = 0$ (Isolated I/O), $A_0 = 0$, and $A_{15}\text{–}A_3 = \text{1010 1011 1100 0}_2$:
  $$\overline{\text{CS}} = \overline{A_{15} \cdot \overline{A_{14}} \cdot A_{13} \cdot \overline{A_{12}} \cdot A_{11} \cdot \overline{A_{10}} \cdot A_9 \cdot A_8 \cdot A_7 \cdot A_6 \cdot \overline{A_5} \cdot \overline{A_4} \cdot \overline{A_3} \cdot \overline{A_0} \cdot \overline{\text{M/}\overline{\text{IO}}}}$$
* *(Note: If 8255 $A_1, A_0$ are connected directly to $A_1, A_0$ instead of $A_2, A_1$, the consecutive addresses are `ABC0H` [Port A], `ABC1H` [Port B], `ABC2H` [Port C], and `ABC3H` [Control Register].)*

---

## 3. Interfacing Block Diagram

```mermaid
flowchart LR
    subgraph CPU["8086 Microprocessor"]
        direction TB
        BUS["D₇–D₀ (Lower Data Bus)"]
        ADDR["A₁₅–A₃, A₀, M/IO'"]
        SEL["A₂, A₁"]
        CTRL["RD' (IOR'), WR' (IOW'), RESET"]
    end

    DEC["Address Decoder\n(NAND + Inverters\nfor ABC0H–ABC6H)"]

    subgraph PPI["8255 PPI"]
        direction TB
        D["D₇–D₀"]
        CS["CS'"]
        A10["A₁, A₀"]
        RW["RD', WR', RESET"]
        PA["Port A (PA₀–PA₇)\nInput"]
        PB["Port B (PB₀–PB₇)\nOutput"]
    end

    KEYS["8 Keys (K₀–K₇)\n(+5V Pull-up Resistors\n& Switches to GND)"]
    SEG["Common-Anode\n7-Segment Display\n(via Current-Limiting\nResistors)"]

    BUS <--> D
    ADDR --> DEC --> CS
    SEL --> A10
    CTRL --> RW
    KEYS --> PA
    PB --> SEG
```

### Hardware Connections
* **Data Bus:** `8086 D0–D7` $\leftrightarrow$ `8255 D0–D7`
* **Control Signals:** `8086 RD'` (or `IOR'`) $\rightarrow$ `8255 RD'`; `8086 WR'` (or `IOW'`) $\rightarrow$ `8255 WR'`; `8086 RESET` $\rightarrow$ `8255 RESET`
* **Input Keys (`PA0–PA7`):** Each pin is pulled up to `+5V` via a resistor (e.g., `4.7 kΩ`) and connected through a push-button key to `GND` (open = `1`, pressed = `0`).
* **7-Segment Display (`PB0–PB7`):** `PB0–PB6` connect to segments `a–g` (and `PB7` to `dp`) through current-limiting resistors; the common anode connects to `+5V`.

---

## 4. 8086 Assembly Language Program

This program initializes the 8255 in Mode 0, waits for a key press on Port A (`ABC0H`), identifies the key index (`0–7`), looks up its common-anode 7-segment pattern, and outputs it to Port B (`ABC2H`).

```asm
PORTA   EQU 0ABC0H      ; Port A address (8 keys input)
PORTB   EQU 0ABC2H      ; Port B address (7-segment output)
CWR     EQU 0ABC6H      ; Control Word Register address

DATA SEGMENT
    ; Common-Anode 7-segment codes for digits 0–7 (dp g f e d c b a, active LOW)
    FONT DB 0C0H        ; 0 -> 1100 0000B
         DB 0F9H        ; 1 -> 1111 1001B
         DB 0A4H        ; 2 -> 1010 0100B
         DB 0B0H        ; 3 -> 1011 0000B
         DB 099H        ; 4 -> 1001 1001B
         DB 092H        ; 5 -> 1001 0010B
         DB 082H        ; 6 -> 1000 0010B
         DB 0F8H        ; 7 -> 1111 1000B
DATA ENDS

CODE SEGMENT
    ASSUME CS:CODE, DS:DATA

START:
    MOV AX, DATA
    MOV DS, AX

    ; 1. Initialize 8255: Port A = Input, Port B = Output, Mode 0
    MOV DX, CWR
    MOV AL, 90H
    OUT DX, AL

READ_KEY:
    ; 2. Read 8 keys from Port A
    MOV DX, PORTA
    IN AL, DX
    CMP AL, 0FFH        ; All keys open (all 1s)?
    JE READ_KEY         ; If no key pressed, keep polling

    ; 3. Convert active-LOW key position to key number (0–7)
    NOT AL              ; Pressed key bit becomes 1
    MOV AH, 00H         ; AH will hold key index (0–7)
NEXT_BIT:
    ROR AL, 1           ; Shift LSB into Carry Flag
    JC DISPLAY          ; If CF = 1, key index found in AH
    INC AH
    JMP NEXT_BIT

DISPLAY:
    ; 4. Look up 7-segment code and send to Port B
    MOV BX, OFFSET FONT
    MOV AL, AH
    XLAT                ; AL = FONT[AL]
    MOV DX, PORTB
    OUT DX, AL
    JMP READ_KEY        ; Repeat continuously

CODE ENDS
END START
```

---

### Navigation
* [[_ct fec]]
* [[8255 interfacing]]
* [[8255 control register]]
* [[8255 mode 0]]
* [[seven segment led interfacing]]
