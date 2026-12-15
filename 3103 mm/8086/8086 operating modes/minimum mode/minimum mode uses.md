# Uses of Minimum Mode in 8086

- **Uniprocessor (Single-Processor) Systems:** Used when the 8086 is the **only** microprocessor in the system ($MN/\overline{MX} = 1$, connected to $V_{CC}$).
- **Direct Bus Control Without an External Bus Controller:** Used in simpler hardware designs where the 8086 generates all bus control signals directly ($M/\overline{IO}$, $\overline{RD}$, $\overline{WR}$, `ALE`, $\overline{DEN}$, $DT/\overline{R}$, $\overline{INTA}$) and only needs a 3:8 decoder (such as IC 74138) to produce $\overline{MEMR}$, $\overline{MEMW}$, $\overline{IOR}$, and $\overline{IOW}$.
- **Simpler, Lower-Hardware Systems:** Ideal when multiprocessing or math/I/O coprocessors (such as 8087 or 8089) are not required, keeping the circuit simpler than Maximum Mode.
- **DMA (Direct Memory Access) Transfers in Single-Processor Systems:** Supports DMA controllers (such as 8237/8257) requesting the system bus via the `HOLD` and `HLDA` signals.

---

### Navigation
* [[minimum mode]]
* [[minimum mode pins]]
* [[minimum mode config]]
* [[minimum mode vs maximum mode]]
