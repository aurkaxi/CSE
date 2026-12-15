| **Left**          | **Pin** | **Pin** | **Right**        |
| ----------------- | ------- | ------- | ---------------- |
| P1.0              | 1       | 40      | Vcc              |
| P1.1              | 2       | 39      | P0.0 (AD0)       |
| P1.2              | 3       | 38      | P0.1 (AD1)       |
| P1.3              | 4       | 37      | P0.2 (AD2)       |
| P1.4              | 5       | 36      | P0.3 (AD3)       |
| P1.5              | 6       | 35      | P0.4 (AD4)       |
| P1.6              | 7       | 34      | P0.5 (AD5)       |
| P1.7              | 8       | 33      | P0.6 (AD6)       |
| RST               | 9       | 32      | P0.7 (AD7)       |
| P3.0 (RXD)        | 10      | 31      | $ol(EA$) / VPP   |
| P3.1 (TXD)        | 11      | 30      | ALE / $ol(PROG)$ |
| P3.2 ($ol(INT0)$) | 12      | 29      | $ol(PSEN̅)$      |
| P3.3 ($ol(INT1)$) | 13      | 28      | P2.7 (A15)       |
| P3.4 (T0)         | 14      | 27      | P2.6 (A14)       |
| P3.5 (T1)         | 15      | 26      | P2.5 (A13)       |
| P3.6 ($ol(WR)$)   | 16      | 25      | P2.4 (A12)       |
| P3.7 ($ol(RD)$)   | 17      | 24      | P2.3 (A11)       |
| XTAL2             | 18      | 23      | P2.2 (A10)       |
| XTAL1             | 19      | 22      | P2.1 (A9)        |
| GND               | 20      | 21      | P2.0 (A8)        |

![[8051 pin diagram functional.png]]

8051 has 40 pins. They mainly constitute the three buses (Address, Data, and Control), the I/O ports, power and clock supply, and reset.

---

### Pin Descriptions

* **Pins 1–8 (`P1.0 – P1.7` | Port 1):**
  * These are 8 pins of Port 1. Each of these pins can be configured as an input or an output.
  * We can perform a byte operation (8-bit) on the whole Port 1.
  * We can also access every bit of Port 1 individually by performing bit operations like set, clear, complement, etc. on `P1.0 … P1.7`.
  * **Port 1 has NO alternate function** — it is dedicated solely for I/O interfacing.

* **Pin 9 (`RST` | Reset):**
  * It is used to reset the 8051 microcontroller. A logic 1 (positive voltage) on this pin disables the microcontroller, clears the contents of most registers, and resets it. By applying logic 0, the program starts execution from the beginning.
  * On reset, `PC` becomes `0000H`. This address is called the **reset vector address**.
  * From here, 8051 executes the BIOS program (also called the Booting program or monitor program) to set up the system and make it ready for the end-user.

* **Pins 10–17 (`P3.0 – P3.7` | Port 3):**
  * These are 8 pins of Port 3. Similar to Port 1, each of these pins can serve as a general input or output, supporting both byte operations (8-bit) and individual bit operations (`P3.0 … P3.7`).
  * Additionally, all pins of Port 3 have alternate functions:
    * **`P3.0` (`RxD`) and `P3.1` (`TxD`) (Pins 10, 11):** Used to receive and transmit serial data (serial asynchronous input/output or serial synchronous output/clock). This forms the serial port of 8051.
    * **`P3.2` ($\overline{\text{INT0}}$) and `P3.3` ($\overline{\text{INT1}}$) (Pins 12, 13):** External hardware interrupt inputs of 8051. If they occur simultaneously, $\overline{\text{INT0}}$ is by default higher priority.
    * **`P3.4` (`T0`) and `P3.5` (`T1`) (Pins 14, 15):** External timer/counter clock inputs to Timer 0 and Timer 1.
    * **`P3.6` ($\overline{\text{WR}}$) and `P3.7` ($\overline{\text{RD}}$) (Pins 16, 17):** Write and Read control signals for External RAM (8051 can access up to 64 KB of External RAM from `0000H` to `FFFFH`).

* **Pins 18, 19 (`XTAL2`, `XTAL1`):**
  * These are connected to the crystal oscillator (oscillator input).
  * The typical operating frequency is **12 MHz**.
  * In serial communication-based applications, the operating frequency is chosen to be **11.0592 MHz** in order to derive the standard universal baud rates.

* **Pin 20 (`GND` / $V_{\text{SS}}$):**
  * Ground (0V power supply).

* **Pins 21–28 (`P2.0 – P2.7` | Port 2 / `A8 – A15`):**
  * These are 8 pins of Port 2. If there is no intention to use external memory, these pins are configured as general inputs/outputs supporting byte and bit operations (`P2.0 … P2.7`).
  * **Alternate Function:** In case external memory is used, Port 2 carries the higher-order address byte, i.e., address lines **`A8 – A15`**. (Even if a memory with capacity less than 64 KB is used and not all 8 port bits are needed for addressing, the remaining bits are not available as general I/O.)

* **Pin 29 ($\overline{\text{PSEN}}$ | Program Store Enable / Program Status Enable):**
  * Active-low output control signal used as the **READ signal for External ROM** (Program Memory).
  * If external ROM is used for storing the program, a logic 0 appears on $\overline{\text{PSEN}}$ every time the microcontroller reads a byte from external program memory.
  * Having separate control signals for External RAM ($\overline{\text{RD}}$, $\overline{\text{WR}}$) and External ROM ($\overline{\text{PSEN}}$) allows 8051 to access 64 KB of External RAM and 64 KB of External ROM (both in the `0000H` to `FFFFH` range), doubling the total external memory capacity to **128 KB**.

* **Pin 30 (`ALE` / $\overline{\text{PROG}}$ | Address Latch Enable):**
  * Used to enable the latching (demultiplexing) of the lower-order address and data lines (`AD0 – AD7`) using an external latch.
  * **`ALE = 1`:** The bus carries **Address (`A0 – A7`)**.
  * **`ALE = 0`:** The bus carries **Data (`D0 – D7`)**.
  * (Also serves as $\overline{\text{PROG}}$ during EPROM programming.)

* **Pin 31 ($\overline{\text{EA}}$ / $V_{\text{PP}}$ | External Access Enable):**
  * Active-low input signal that indicates the presence of external program memory and decides whether Internal ROM (`0000H … 0FFFH`) is used or discarded:
    * **`EA = 1`:** Locations `0000H … 0FFFH` are accessed from **Internal ROM**.
    * **`EA = 0`:** Internal ROM is discarded; locations `0000H … 0FFFH` are accessed from **External ROM**.
  * If the address is `1000H` or more, 8051 does not check $\overline{\text{EA}}$ as those locations can only be present in External ROM.

* **Pins 32–39 (`P0.7 – P0.0` | Port 0 / `AD7 – AD0`):**
  * These are 8 pins of Port 0. When external memory is not used, they act as general I/O supporting byte and bit operations (`P0.0 … P0.7`).
  * **Alternate Function:** Carries the **multiplexed address/data lines `AD0 – AD7`** (`A0 – A7` lower 8 bits of address and `D0 – D7` 8 bits of data). Address and data are not issued simultaneously—first address is given (`ALE = 1`), then data is transferred (`ALE = 0`). Using a common bus reduces the number of pins.

* **Pin 40 ($V_{\text{CC}}$):**
  * +5V power supply.
