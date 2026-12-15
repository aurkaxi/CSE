8051 provides two power saving modes:
1. **Idle Mode**
2. **Power Down Mode**

To enter either mode, the corresponding bit is set in the **`PCON`** SFR.

### PCON — Power Control (SFR, Address `87H`, **Not** Bit-Addressable)

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Symbol** | **SMOD** | — | — | — | **GF1** | **GF0** | **PD** | **IDL** |

* **SMOD:** Doubles baud rate in Serial Port Modes 1, 2, and 3.
* **GF1, GF0:** General-purpose flag bits.
* **PD:** `1` $\rightarrow$ Enter **Power Down Mode**.
* **IDL:** `1` $\rightarrow$ Enter **Idle Mode**.

### Advantages of Power Saving Features
1. **Cost effective** as less power is consumed.
2. **Reduces heat** generated during operation, allowing more **compact circuit designs**.
3. Expensive **fans and blowers are not required**.
4. Less heat increases component **reliability** and assures **longer life**.

### Power Saving Logic

![[8051 power saving logic.png]]

---

### 1) Idle Mode
* **Activation:** Set `IDL = 1` in `PCON` using `ORL 87H, #01H` (since `PCON` is not bit-addressable).
* **Behavior:**
  * **Only the clock signal to the CPU is cut off**, putting the CPU to sleep (saving up to **80%** of power).
  * `ALE` and `$\overline{\text{PSEN}}$` signals are held **high**.
  * The **oscillator continues running**, so on-chip components (RAM, Timers, Serial Port, Interrupts, `PC`, `SP`, `PSW`, `A`) retain their values as long as $V_{\text{CC}}$ is maintained.
* **Termination:**
  1. **Interrupt:** A valid interrupt clears `IDL` to `0`, wakes the CPU, executes the ISR, and resumes the main program after the instruction that caused Idle Mode (**original program state is restored**).
  2. **Reset:** Manual reset active for only **2 clock cycles** terminates Idle Mode, resets all SFRs and registers (`PC = 0000H`, all ports = `FFH`), and restarts from `0000H` (**original state is not restored**).

---

### 2) Power Down Mode
* **Activation:** Set `PD = 1` in `PCON` using `ORL 87H, #02H`.
* **Behavior:**
  * The **entire chip is put to sleep** as the **oscillator is turned off** (external clock is also blocked).
  * `ALE` and `$\overline{\text{PSEN}}$` signals are held **low**.
  * On-chip **RAM and SFRs maintain their values**.
  * **Reduced Power Supply Mode:** $V_{\text{CC}}$ can be reduced to minimize power consumption ($V_{\text{CC}}$ must stay high until Power Down is entered and be restored before Power Down is terminated).
* **Termination:**
  * **Reset Only:** Manual reset is the **only** way to terminate Power Down Mode.
  * The reset signal must be active long enough for the oscillator to restart and stabilize.
  * All SFRs and internal registers reset (`PC = 0000H`, ports = `FFH`), so the **original program state is not restored** (though Internal RAM data is maintained if $V_{\text{CC}}$ was held high).
