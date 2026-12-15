# Uses of Maximum Mode in 8086

- **Multiprocessor and Coprocessor Systems:** Used when the 8086 operates alongside other processors ($MN/\overline{MX} = 0$, connected to GND), such as:
  - **8087 Numeric Data Processor (NDP / Math Coprocessor)** for floating-point arithmetic, trigonometry, logarithms, and square roots.
  - **8089 I/O Processor.**
  - Multiple 8086 processors sharing the system bus.
- **Bus Control via External 8288 Bus Controller:** Used when an external **8288 Bus Controller** decodes status lines $\overline{S_2}, \overline{S_1}, \overline{S_0}$ to generate control signals ($\overline{MRDC}$, $\overline{MWTC}$, $\overline{AMWTC}$, $\overline{IORC}$, $\overline{IOWC}$, $\overline{AIOWC}$, $\overline{INTA}$) as well as `ALE`, `DEN`, and $DT/\overline{R}$.
- **Multi-Master Bus Arbitration & Bus Locking:** Supports other local bus masters requesting and taking control of the shared system bus via $\overline{RQ}/\overline{GT_0}$ and $\overline{RQ}/\overline{GT_1}$ (with $\overline{RQ_0}/\overline{GT_0}$ having higher priority), and prevents bus handoff during critical instructions via $\overline{LOCK}$.
- **Instruction Queue Synchronization with Coprocessors:** Exposes queue status lines `QS1` and `QS0` so an external 8087 coprocessor can track the 8086 internal instruction queue and synchronize on `ESC` instructions.
- **Reducing Wait States for Slower Devices:** Provides advanced write signals ($\overline{AMWTC}$ and $\overline{AIOWC}$) activated one T-state in advance, giving slower devices more time to accept data and reducing wait states.

---

### Navigation
* [[maximum mode]]
* [[maximum mode pins]]
* [[maximum mode config]]
* [[minimum mode vs maximum mode]]
