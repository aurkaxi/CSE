8051 has a built-in, **high-speed, full-duplex**, software-programmable **Serial Port (UART)**.

* Data is received serially through **`RxD`** (`P3.0`) and transmitted through **`TxD`** (`P3.1`).
* **`SBUF` (Address `99H`):** Physically two independent registers sharing the same address `99H` — a write-only **Transmit Buffer** (PISO: parallel-in serial-out) and a read-only **Receive Buffer** (SIPO: serial-in parallel-out). Writing a byte to `SBUF` initiates transmission; reading `SBUF` reads received serial data.
* **`SCON`** SFR controls serial communication; **`SMOD`** in `PCON` controls the baud rate.
* **Crystal for Standard Baud Rates:** To produce standard UART baud rates (`9600`, `4800`, `2400`, `1200`), an **`11.0592 MHz`** crystal is used (Timer 1 Mode 2 reload counts: `9600` $\rightarrow$ `FDH`, `4800` $\rightarrow$ `FAH`, `2400` $\rightarrow$ `F4H`, `1200` $\rightarrow$ `E8H`).

---

### SCON — Serial Control (SFR, Address `98H`, Bit-Addressable `SCON.7`–`SCON.0`)

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Symbol** | **SM0** | **SM1** | **SM2** | **REN** | **TB8** | **RB8** | **TI** | **RI** |

* **SM0, SM1 (Serial Port Mode Bits):**

| SM0 | SM1 | Mode | Description | Baud Rate |
| :---: | :---: | :--- | :--- | :--- |
| 0 | 0 | **Mode 0** | Shift Register (8-bit, Half-Duplex) | Fixed: $f_{\text{osc}} / 12$ |
| 0 | 1 | **Mode 1** | 8-bit UART (10-bit frame, Full-Duplex) | Variable (Timer 1) |
| 1 | 0 | **Mode 2** | 9-bit UART (11-bit frame, Multiprocessor) | Fixed: $f_{\text{osc}} / 32$ or $f_{\text{osc}} / 64$ |
| 1 | 1 | **Mode 3** | 9-bit UART (11-bit frame, Multiprocessor) | Variable (Timer 1) |

* **SM2 (Multiprocessor Mode Enable):**
  * **Mode 2 / Mode 3:** If `SM2 = 1`, `RI` is set only when the received 9th data bit is `1`.
  * **Mode 1:** If `SM2 = 1`, `RI` is set only when a valid Stop bit (`1`) is received (anti-noise safeguard).
  * **Mode 0:** Kept `0` (not used).
* **REN (Receiver Enable):** `1` = enables receiver (prevents noise when disabled); `0` = disables receiver.
* **TB8 (Transmit Bit 8):** Holds the 9th programmable bit to be transmitted in Mode 2 and Mode 3 (unused in Modes 0 and 1).
* **RB8 (Receive Bit 8):** Receives the 9th programmable bit in Mode 2 and Mode 3, or the Stop bit in Mode 1 (unused in Mode 0).
* **TI (Transmit Interrupt Flag):** Set (`1`) when one complete character is transmitted. Must be explicitly cleared by software before transmitting the next byte.
* **RI (Receive Interrupt Flag):** Set (`1`) when one complete character is received. Must be explicitly cleared by software before receiving the next byte.
* **Serial Data Interrupt:** `TI` and `RI` are **OR'ed** together to generate the single serial interrupt (`0023H`).

### SMOD Bit (in `PCON` SFR, MSB `PCON.7`)
* **`SMOD = 1`:** Doubles the baud rate in Modes 1, 2, and 3.
* **`SMOD = 0`:** Uses normal baud rate.

---

### Data Transmission & Reception Steps
* **Transmission:** Write data to `SBUF` $\rightarrow$ transmitted via `TxD` $\rightarrow$ `TI` sets on completion $\rightarrow$ Serial Interrupt occurs $\rightarrow$ clear `TI` in ISR $\rightarrow$ write next byte to `SBUF`.
* **Reception:** Set `REN = 1` $\rightarrow$ data received via `RxD` into `SBUF` $\rightarrow$ `RI` sets on completion $\rightarrow$ Serial Interrupt occurs $\rightarrow$ read `SBUF` and clear `RI` in ISR.

---

### Serial Data Transfer Modes

#### a) Mode 0 (Shift Register — 8-bit Half-Duplex)

![[8051 serial mode 0.jpg]]

* No Start/Stop bits. Both transmission and reception occur on **`RxD`**; **`TxD`** outputs the shift clock.
* Used for high-speed data collection using discrete logic (not for inter-computer communication).
* **Baud Rate (Fixed):** $f_{\text{Baud}} = \frac{f_{\text{osc}}}{12}$.

#### b) Mode 1 (8-bit Standard UART — 10-bit Full-Duplex)

![[8051 serial mode 1.jpg]]

* **Frame (10 bits):** `1 Start bit (0)` + `8 Data bits (LSB first)` + `1 Stop bit (1)`.
* On reception, Start bit is discarded, 8 data bits go to `SBUF`, Stop bit goes to `RB8`.
* **Baud Rate (Variable, via Timer 1 overflow):**
  $$f_{\text{Baud}} = \frac{2^{\text{SMOD}}}{32} \times (\text{Timer 1 overflow frequency})$$
  * When `SMOD = 0`: $\frac{1}{32} \times (\text{Timer 1 overflow frequency})$.
  * When `SMOD = 1`: $\frac{1}{16} \times (\text{Timer 1 overflow frequency})$.

#### c) Mode 2 (9-bit UART — 11-bit Multiprocessor Mode)

![[8051 serial mode 2 3.jpg]]

* **Frame (11 bits):** `1 Start bit (0)` + `8 Data bits` + `9th Programmable Bit` + `1 Stop bit (1)`.
* During transmission, the 9th bit is copied from `TB8` of `SCON`. During reception, 8 data bits go to `SBUF`, the 9th bit goes to `RB8`, and Start/Stop bits are discarded.
* **Baud Rate (Fixed):**
  $$f_{\text{Baud}} = \frac{2^{\text{SMOD}}}{64} \times f_{\text{osc}}$$
  * When `SMOD = 0`: $f_{\text{osc}} / 64$.
  * When `SMOD = 1`: $f_{\text{osc}} / 32$.

#### d) Mode 3 (9-bit UART — 11-bit Multiprocessor Mode)
* Identical to **Mode 2** in frame format (11 bits), except the **baud rate is variable** (determined by Timer 1 overflow rate, same formula as Mode 1).
