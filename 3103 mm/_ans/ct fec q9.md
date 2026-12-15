# CT FEC — Q9: 8086 I/O Port Design Using Buffer and Latch (8 Switches & 8 LEDs)

**Question:** Design an input/output port using a buffer and latch, and interface 8 switches to read data and send it to an output port to display on 8 LEDs.

---

## 1. Design Overview & Why Buffer / Latch Are Needed

In an **8086 isolated I/O** system (`M/IO' = 0`), peripherals share the multiplexed address/data bus (`AD0–AD15`), so discrete I/O ports require:
1. **Tri-State Octal Buffer (`74LS244` / `74F244`) for the Input Port (8 Switches):**
   * Input switches cannot be connected directly to the shared data bus because they would corrupt data during other bus cycles.
   * The tri-state buffer isolates the switches from `D0–D7` (high-impedance state) and drives switch logic levels onto `D0–D7` **only** when the input port is selected during an I/O read (`RD' = 0`).
2. **Octal Latch (`74F374` / `74LS373`) for the Output Port (8 LEDs):**
   * During an `OUT` bus cycle, valid data remains on the 8086 data bus for only a brief interval.
   * The octal latch captures `D0–D7` during the I/O write pulse (`WR'`) and **holds** the data on `O0–O7` to drive the 8 LEDs until the next `OUT` instruction.

---

## 2. Hardware Architecture (4 Stages)

### Stage 1: Bus Demultiplexing & Buffering (Minimum Mode, `MN/MX' = Vcc`)
* **Address Latch (`74F373` × 2):** Latches `AD0–AD15` into `A0L–A15L` when `ALE = 1` (`OE'` tied to `GND`).
* **Data Transceiver (`74F245`):** Bidirectional buffer between `AD0–AD7` and `D0–D7`, enabled by `DEN' = 0`, with direction controlled by `DT/R'` (`0` for `IN` read, `1` for `OUT` write).

### Stage 2: I/O Address Decoding (`74F138` 3:8 Decoder)
* **Enable Inputs (`G2B' = 0`, `G2A' = 0`, `G1 = 1`):**
  * `G1` $\leftarrow$ `AND(A4L–A15L)` (active HIGH when `A15L–A4L = 1111 1111 1111`, i.e. `FFF_H`)
  * `G2A'` $\leftarrow$ `M/IO'` (`0` during an I/O bus cycle)
  * `G2B'` $\leftarrow$ `A0L` (`0` for even-addressed byte port on `D0–D7`)
* **Select Inputs (`C, B, A`):** Connected to `A3L, A2L, A1L`.
* **Assigned Port Addresses:**
  * **Output Port (`P0'`, 8 LEDs):** `C B A = 000` $\rightarrow$ `1111 1111 1111 0000` = **`FFF0H`**
  * **Input Port (`P7'`, 8 Switches):** `C B A = 111` $\rightarrow$ `1111 1111 1111 1110` = **`FFFEH`**

### Stage 3: Input Port (`74F244` Buffer + 8 Switches at `FFFEH`)
* **Enable Logic:** `G'` of `74F244` = `OR(P7', RD')`.
  * When `IN AL, DX` (`DX = FFFEH`) executes, `P7' = 0` and `RD' = 0`, so `G' = 0` and the buffer passes `I0–I7` onto `D0–D7`.
* **Switch Interfacing:** 8 switches are connected to `I0–I7` with pull-up resistors to `Vcc` and the other side of each switch to `GND` (open switch = `1`, closed switch = `0`).

### Stage 4: Output Port (`74F374` Latch + 8 LEDs at `FFF0H`)
* **Latch Control (`74F374`):** `CLK` = `OR(P0', WR')`, and `OE'` = `GND`.
  * When `OUT DX, AL` (`DX = FFF0H`) executes, `P0' = 0` and `WR'` goes LOW, then rises back to `1` at the end of the write pulse—latching `D0–D7` onto `O0–O7`.
  * *(Note: If using a transparent `74LS373` latch instead of an edge-triggered `74F374`, connect `LE = NOR(P0', WR')` with `OE' = GND` so it is transparent while `P0' = 0, WR' = 0` and latches on the rising edge of `WR'`.)*
* **LED Interfacing:** 8 LEDs are connected to `O0–O7` through current-limiting resistors to `Vcc` (active-LOW: `0` turns an LED ON, `1` turns it OFF).

---

## 3. Interfacing Block Diagram

```mermaid
flowchart LR
    subgraph CPU["8086 MPU (Min Mode)"]
        direction TB
        AD["AD₀–AD₁₅"]
        CTRL["ALE, M/IO', RD', WR', DT/R', DEN'"]
    end

    subgraph DEMUX["Demultiplexing"]
        direction TB
        ALATCH["74F373 (×2) Address Latch<br/>CLK ← ALE, OE' ← GND"]
        TRANS["74F245 Data Transceiver<br/>DIR ← DT/R', G' ← DEN'"]
    end

    subgraph DEC["74F138 I/O Address Decoder"]
        direction TB
        DEC_EN["G1 ← AND(A₄L–A₁₅L)<br/>G2A' ← M/IO'<br/>G2B' ← A₀L"]
        DEC_SEL["C, B, A ← A₃L, A₂L, A₁L"]
        P0["P0' (FFF0H)"]
        P7["P7' (FFFEH)"]
    end

    OR_OUT["OR Gate<br/>(P0' + WR')"]
    OR_IN["OR Gate<br/>(P7' + RD')"]

    subgraph OUTPORT["Output Port (FFF0H)"]
        direction TB
        LATCH["74F374 Octal Latch<br/>OE' ← GND"]
        LEDS["8 LEDs (via R to Vcc)"]
        LATCH -->|"O₀–O₇"| LEDS
    end

    subgraph INPORT["Input Port (FFFEH)"]
        direction TB
        SW["8 Switches (Pull-up to Vcc, to GND)"]
        BUF["74F244 Octal Buffer"]
        SW -->|"I₀–I₇"| BUF
    end

    AD --> ALATCH
    AD <--> TRANS
    ALATCH -->|"A₀L–A₁₅L"| DEC
    TRANS <-->|"D₀–D₇"| LATCH
    TRANS <-->|"D₀–D₇"| BUF

    P0 --> OR_OUT
    OR_OUT -->|"CLK"| LATCH

    P7 --> OR_IN
    OR_IN -->|"G'"| BUF
```

---

## 4. 8086 Assembly Program

The following program continuously reads the 8 switches from input port `FFFEH` into `AL` and outputs the byte to the 8 LEDs at output port `FFF0H`:

```asm
CODE SEGMENT
    ASSUME CS:CODE
START:
    MOV DX, 0FFFEH      ; Load input port address (8 switches)
    IN  AL, DX          ; Read 8-bit switch data into AL via 74F244 buffer

    MOV DX, 0FFF0H      ; Load output port address (8 LEDs)
    OUT DX, AL          ; Latch AL onto 8 LEDs via 74F374 latch

    JMP START           ; Repeat continuously to reflect switch changes
CODE ENDS
END START
```

---

### Navigation
* [[_ct fec]]
