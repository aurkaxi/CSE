The BSR Mode is used **ONLY for Port C.**
* In this Mode the **individual bits** of Port C ($PC_0–PC_7$) can be **set or reset** depending on $D_0$ of the control word.
* This is very useful as it provides **8 individually controllable lines** which can be used while interfacing with devices like an **A to D Converter** or a 7-segment display etc.
* The individual bit is **selected** and Set/reset through the **control word** using bit select flags $D_3, D_2$ and $D_1$ of the CWR (Control Word Register).
* BSR Control Word affects one bit at a time.
* Since the $D_7$ bit of the Control Word is 0, the BSR operation **will not affect the I/O operations** (or I/O mode) of 8255 (port A and B).

![[8255 bsr mode.jpg]]

### BSR Mode Control Word Format
* **$D_7$ (`0`):** BSR Mode
* **$D_6, D_5, D_4$ (`X X X`):** Not used, Generally Set = `0`
* **$D_3, D_2, D_1$ (Bit Select):**
  * `000` = $PC_0$
  * `001` = $PC_1$
  * `010` = $PC_2$
  * `011` = $PC_3$
  * `100` = $PC_4$
  * `101` = $PC_5$
  * `110` = $PC_6$
  * `111` = $PC_7$
* **$D_0$ (`S/R`):** `1 = Set`, `0 = Reset`

### Generating a Square Wave / Blinking an LED
Using BSR Command, we can make any line of port C alternate between 1 and 0 (Set and Reset) with a delay after each. Connect this output to a CRO and we get a square wave. By manipulating delay we can also produce Rectangular wave. *(The same approach is used to blink an LED.)*
