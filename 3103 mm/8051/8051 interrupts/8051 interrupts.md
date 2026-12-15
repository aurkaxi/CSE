An **interrupt** is an internal or external event that notifies the microcontroller that a device needs service. Upon receiving an interrupt, 8051 suspends the main program and executes an **Interrupt Service Routine (ISR)**.

8051 supports **5 vectored interrupts**, controlled mainly by **`IE`**, **`IP`**, and bits of **`TCON`** and **`SCON`**:
1. **2 External Hardware Interrupts:** `$\overline{\text{INT0}}$` (`P3.2`) and `$\overline{\text{INT1}}$` (`P3.3`)
2. **2 Internal Timer Overflow Interrupts:** Timer 0 (`TF0`) and Timer 1 (`TF1`)
3. **1 Serial Port Interrupt:** Common for `RI` or `TI`

---

### Vector Addresses & Default Priorities

| Interrupt | Default Priority | Vector Address | Flag & Clearing |
| :--- | :---: | :---: | :--- |
| **`INT0` (External 0)** | 1 (Highest) | `0003H` | `IE0` in `TCON` (auto-cleared on ISR if edge-triggered) |
| **`TF0` (Timer 0)** | 2 | `000BH` | `TF0` in `TCON` (auto-cleared on ISR) |
| **`INT1` (External 1)** | 3 | `0013H` | `IE1` in `TCON` (auto-cleared on ISR if edge-triggered) |
| **`TF1` (Timer 1)** | 4 | `001BH` | `TF1` in `TCON` (auto-cleared on ISR) |
| **Serial (`RI` or `TI`)** | 5 (Lowest) | `0023H` | `RI`/`TI` in `SCON` (**must be cleared explicitly** in software) |

---

### Interrupt Sources & Activation

![[8051 int0 int1 activation.png]]

* **External Interrupts (`$\overline{\text{INT0}}$`, `$\overline{\text{INT1}}$`):** Controlled by `IT0` and `IT1` in `TCON` (`1` = negative-edge triggered, `0` = low-level triggered). Triggering sets `IE0` or `IE1` in `TCON`.
* **Timer Overflow Interrupts (`TF0`, `TF1`):** Set in `TCON` when the respective timer rolls over; cleared automatically when the ISR executes.
* **Serial Port Interrupt (`RI` or `TI`):** `RI` and `TI` in `SCON` are OR'ed together to invoke `0023H`. The program must explicitly clear `RI`/`TI` to allow further serial interrupts.

![[8051 serial interrupt.png]]

---

### 1. IE — Interrupt Enable (SFR, Address `A8H`, Bit-Addressable `IE.7`–`IE.0`)

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Symbol** | **EA** | — | *(ET2)* | **ES** | **ET1** | **EX1** | **ET0** | **EX0** |

* **EA (Enable All):** `1` = permits individual interrupts to be enabled; `0` = disables all interrupts globally.
* **ES:** Enable (`1`) / Disable (`0`) Serial Port Interrupt.
* **ET1:** Enable (`1`) / Disable (`0`) Timer 1 Overflow Interrupt.
* **EX1:** Enable (`1`) / Disable (`0`) External Interrupt 1.
* **ET0:** Enable (`1`) / Disable (`0`) Timer 0 Overflow Interrupt.
* **EX0:** Enable (`1`) / Disable (`0`) External Interrupt 0.

---

### 2. IP — Interrupt Priority (SFR, Address `B8H`, Bit-Addressable `IP.7`–`IP.0`)

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Symbol** | — | — | *(PT2)* | **PS** | **PT1** | **PX1** | **PT0** | **PX0** |

* 8051 has **two priority levels**: `1` = **HIGH** priority, `0` = **LOW** priority.
* A high-priority interrupt can interrupt a low-priority ISR (the low-priority ISR resumes after the high-priority ISR finishes).
* If two interrupts of the same priority occur simultaneously, they are served in the default ranking: `IE0` $\rightarrow$ `TF0` $\rightarrow$ `IE1` $\rightarrow$ `TF1` $\rightarrow$ `RI/TI`.

---

### Execution & Returning Sequence of an Interrupt

#### Interrupt Sequence
1. Finishes the current instruction and **pushes the Program Counter (`PC`)** (address of the next instruction) onto the **Stack**.
2. Saves the current interrupt status internally and **disables further interrupts** (makes `EA = 0` in `IE`, or blocks same/lower priority).
3. Shifts program control to the **Vector Address** of the ISR and **begins executing the ISR**.

#### Returning Sequence
1. **`RETI`** instruction denotes the end of the ISR.
2. **Pops** the top two bytes from the Stack back into **`PC`**.
3. **Re-enables interrupts** (restores interrupt status / sets `EA = 1` in `IE`) and resumes the main program.
