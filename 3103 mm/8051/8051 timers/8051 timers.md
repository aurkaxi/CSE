8051 has **two 16-bit Up Counters**, **T1** and **T0**, which can be programmed independently.

* **Timer:** If the counter counts **internal clock** pulses ($f_{\text{osc}} / 12$, i.e., once every machine cycle), it acts as a **Timer** (used to produce hardware delays).
* **Counter:** If it counts **external clock** pulses (negative transitions on pins `T1` or `T0`), it acts as a **Counter** (used for counting external events).
* Each 16-bit counter is divided into two 8-bit SFRs: **`TH1`–`TL1`** (Timer 1) and **`TH0`–`TL0`** (Timer 0).
* Timer action is controlled mainly by the **`TMOD`** and **`TCON`** SFRs.

### Timer Counter Logic

![[8051 timer counter logic.jpg]]

* Based on the **`C/$\overline{\text{T}}$`** bit, the stage acts as a Timer ($f_{\text{osc}}/12$) or a Counter (`T1`/`T0` pin).
* The timer runs only if **`TRx`** (`TR1` or `TR0`) is set (`1`).
* If **`Gate = 1`** in `TMOD`, the corresponding **`$\overline{\text{INTx}}$`** (`$\overline{\text{INT1}}$` or `$\overline{\text{INT0}}$`) pin must also be **high (`1`)** for the timer to count.

### Count Value & Overflow Interrupts
* A count value is loaded into the Count Register:
  $$\text{Initial Count} = \text{Max Count} - \text{Desired Count} + 1$$
* On each clock pulse, the counter increments. When it rolls over from **all `1`s to all `0`s**, it **overflows** and sets the Timer Overflow Flag **`TFx`** (`TF1` or `TF0`).
* If the timer interrupt is enabled, a Timer Interrupt occurs on overflow (`000BH` for Timer 0, `001BH` for Timer 1).

---

### 1. TMOD — Timer Mode Control (SFR, Address `89H`, Not Bit-Addressable)

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Symbol** | **Gate** | **$C/\overline{T}$** | **M1** | **M0** | **Gate** | **$C/\overline{T}$** | **M1** | **M0** |
| **Timer** | ← Timer 1 → | | | | ← Timer 0 → | | | |

* **Gate (Gate Enable Control Bit):**
  * `1`: Timer is controlled by hardware (`$\overline{\text{INTx}}$` pin must be high along with `TRx = 1`).
  * `0`: Counting is controlled by `TRx` only, independent of `$\overline{\text{INTx}}$`.
* **$C/\overline{T}$ (Counter/Timer Select):**
  * `1`: Acts as **Counter** (counts external pulses on `T1` or `T0` pin).
  * `0`: Acts as **Timer** (counts internal clock $f_{\text{osc}}/12$).
* **M1, M0 (Mode Selection Bits):**

| M1 | M0 | Mode | Description |
| :---: | :---: | :---: | :--- |
| 0 | 0 | **Mode 0** | 13-bit Timer/Counter |
| 0 | 1 | **Mode 1** | 16-bit Timer/Counter |
| 1 | 0 | **Mode 2** | 8-bit Timer/Counter with Auto-Reload |
| 1 | 1 | **Mode 3** | Split Timer 0 into two 8-bit counters (or stop Timer 1) |

---

### 2. TCON — Timer Control (SFR, Address `88H`, Bit-Addressable `TCON.7`–`TCON.0`)

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Symbol** | **TF1** | **TR1** | **TF0** | **TR0** | **IE1** | **IT1** | **IE0** | **IT0** |

* **TF1 / TF0 (Timer Overflow Flag):** Set (`1`) by hardware when Timer 1 / Timer 0 overflows. Cleared (`0`) by hardware when the processor vectors to the ISR (`001BH` / `000BH`).
* **TR1 / TR0 (Timer Run Control Bit):** Set (`1`) by software to start counting; cleared (`0`) to halt the timer.
* **IE1 / IE0 (External Interrupt Edge Flag):** Set (`1`) by hardware when an external interrupt edge is detected at `$\overline{\text{INT1}}$` / `$\overline{\text{INT0}}$`. Cleared when the ISR is executed (`0013H` / `0003H`).
* **IT1 / IT0 (External Interrupt Type Control Bit):** Set (`1`) for falling-edge triggered external interrupt; cleared (`0`) for low-level triggered external interrupt.

### Navigation
* [[8051 timer modes]]
