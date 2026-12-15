* **Compatibility & Adoption:** It was the first Intel processor that could run all the software written for its predecessor. It was widely used in IBM PC compatible computers such as IBM PC/AT during the mid 1984 to early 1990s.
* **Clock Speed & Performance:**
  * Initially, 80286 was released with 6 MHz and 8 MHz; it was subsequently scaled up to 12.5 MHz.
  * The 80286 had an average speed of about 0.21 instructions per clock. The 6 MHz model usually operated at 0.9 MIPS, the 10 MHz model at 1.5 MIPS, and the 12 MHz model at 1.8 MIPS.
  * The 80286's performance is more than twice that of its predecessors, i.e., Intel 8086 and Intel 8088 per clock cycle.
  * The 80286 with 8 MHz clock provides up to 6 times higher performance than the 5 MHz 8086.
  * Clock speed is higher and hence some instructions are executed in as little as 250ns.
* **Bus & Memory:**
  * **Data bus width:** 16-bit.
  * **Addressed Memory size:** 16 MB (24-bit address bus).
  * 80286 does not have multiplexed address/data bus lines.
* **Protected Mode & MMU:**
  * The 80286 is the first advanced x86 microprocessor with on-chip memory management and protection abilities.
  * The protected mode enabled up to 16 MB of memory to be addressed by the on-chip linear memory management unit (MMU) with **1 GB** logical address space.
  * The memory management unit is able to provide some degree of protection from applications writing outside their allocated memory zones.
  * Usually, the 80286 processor is booted in real mode, and thereafter it works in protected mode by software command. But it is not possible to switch the 80286 from protected mode to real mode. To shift from protected mode to real mode, 80286 microprocessors must be reset.
* **External Clock Generator (82284):**
  * There is no on-chip clock generator circuit in 80286. Therefore, an external **82284** chip is required to generate the external clock.
  * The 80286 has a single `CLK` pin for single-phase clock input. Usually, the external clock is divided by 2 internally to generate the internal clock.
  * The 82284 provides the 80286 `RESET` and `READY` signals.

---

### Navigation
* [[80286]]
* [[80286 architecture]]
* [[80286 operating modes]]
* [[80186 vs 80286]]
* [[80286 vs 80386 vs 80486]]
