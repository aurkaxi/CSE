The 8051 timers can operate in four modes selected by **`M1, M0`** in `TMOD`. Modes 0, 1, and 2 are identical for both Timer 0 and Timer 1; Mode 3 is different.

---

### a) Timer Mode 0 (13-bit Timer/Counter)

![[8051 timer mode 0.jpg]]

* **`THx`** is used as an **8-bit counter** and **`TLx`** is used as a **5-bit prescaler** (lower 5 bits of `TLx`), giving **13 bits** for counting.
* On each count, `TLx` increments. Each time `TLx` rolls over, `THx` increments (input frequency is divided by $2^5 = 32$).
* The overflow flag **`TFx`** is set when `THx` overflows (rolls from `FFH` to `00H`).
* **Max Count:** $2^{13} = 8192$ (`1FFFH`).
* **Max Delay:** $8192 \times \frac{12}{f_{\text{osc}}}$.

---

### b) Timer Mode 1 (16-bit Timer/Counter)

![[8051 timer mode 1.jpg]]

* All **16 bits** of the counter (`8` bits of `THx` and `8` bits of `TLx`) are used for counting.
* On each count, the 16-bit timer increments.
* The overflow flag **`TFx`** is set when the timer rolls over from **`FFFFH` to `0000H`**.
* **Max Count:** $2^{16} = 65536$ (`FFFFH`).
* **Max Delay:** $65536 \times \frac{12}{f_{\text{osc}}}$.

---

### c) Timer Mode 2 (8-bit Auto-Reload)

![[8051 timer mode 2.jpg]]

* **`TLx`** is used as an **8-bit counter**.
* **`THx`** holds the **count value to be reloaded** (loaded via software).
* On each count, `TLx` increments. When `TLx` rolls over from **`FFH` to `00H`**:
  1. Timer overflow flag **`TFx`** is set (generating a timer interrupt if enabled).
  2. The value of **`THx`** is automatically copied (**auto-reloaded**) into `TLx`, and the process repeats continuously.
* Used to generate a desired frequency continuously (and to generate baud rates for the serial port).
* **Max Count:** $2^{8} = 256$ (`FFH`).
* **Max Delay:** $256 \times \frac{12}{f_{\text{osc}}}$.

---

### d) Timer Mode 3 (Split Timer 0 into Two 8-bit Timers)

![[8051 timer mode 3.jpg]]

* When **Timer 0** is put into Mode 3, it acts as **two separate 8-bit timers**, **`TL0`** and **`TH0`**:
  * **`TL0`** uses Timer 0's control bits (`C/$\overline{\text{T}}$`, `Gate`, `TR0`, `TF0`, `$\overline{\text{INT0}}$`) and can work as a **Timer or Counter**.
  * **`TH0`** is locked into a **Timer-only** function (counts $f_{\text{osc}}/12$) and takes over Timer 1's control bits (**`TR1`** and **`TF1`**), controlling the Timer 1 interrupt.
* If **Timer 1** is put into Mode 3, it simply **holds its count** (same effect as setting `TR1 = 0`).
* While Timer 0 is in Mode 3, Timer 1 can still be used in Mode 0, Mode 1, or Mode 2 (e.g., as a baud rate generator), but it will not generate an interrupt.
