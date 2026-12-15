The 40 pins of the 8086 microprocessor are grouped by function into power/clock/reset, address/data/status buses, common control/interrupt signals, and mode-dependent pins (Minimum mode vs. Maximum mode). 
1. Power, Ground, Clock, and Reset
	1. **VCC (Pin 40):** +5V DC power supply.
	2. **VSS (Pins 1 and 20):** Ground connections.
	3. **CLK (Pin 19):** Clock input (typically 5, 8, or 10 MHz) that sets basic processor timing.
	4. **RESET (Pin 21):** Resets the processor and clears/initializes internal registers and state. 
2. Address, Data, and Status Buses
	1. **AD0–AD15:** 16-bit time-multiplexed low-order address bus (A0–A15) and data bus (D0–D15).
	2. **A16/S3–A19/S6:** High-order address lines (for up to 1 MB memory addressing) multiplexed with status bits S3–S6.
	3. **BHE'/S7 (Pin 34):** Bus High Enable (active low to enable data transfer on upper data bus D8–D15) multiplexed with status bit S7. 
3. Common Control and Interrupt Signals
	1. **RD' (Pin 32):** Active-low read strobe for memory or I/O read operations.
	2. **READY (Pin 22):** Indicates that memory or I/O devices are ready to complete a data transfer (inserts wait states if low).
	3. **TEST' (Pin 23):** Input used with the `WAIT` instruction to check external coprocessor status (such as the 8087).
	4. **INTR (Pin 18):** Maskable hardware interrupt request input.
	5. **NMI (Pin 17):** Non-maskable, edge-triggered hardware interrupt input.
	6. **MN/MX' (Pin 33):** Mode select pin—high (+5V) selects Minimum mode; low (GND) selects Maximum mode.
4. Mode-Dependent Pins
	1. **Minimum Mode (MN/MX' = 1, single-processor system):** 8086 generates bus control signals directly.
	    1. **M/IO':** Distinguishes between memory and I/O bus cycles.
	    2. **WR':** Active-low write strobe for memory or I/O writes.
	    3. **INTA':** Interrupt acknowledge output in response to INTR.
	    4. **ALE:** Address Latch Enable signal to latch address bits from multiplexed lines.
	    5. **DT/R':** Data Transmit/Receive direction control for transceivers.
	    6. **DEN':** Data Enable signal for external data bus transceivers.
	    7. **HOLD and HLDA:** Bus request input (HOLD) and bus acknowledge output (HLDA) for DMA or another bus master.
	2. **Maximum Mode (MN/MX' = 0, multiprocessor/coprocessor system):** Uses an external bus controller (such as the 8288).
	    1. **S2', S1', S0':** Bus cycle status outputs fed to the external bus controller.
	    2. **QS1 and QS0:** Instruction queue status outputs showing queue activity.
	    3. **RQ'/GT0' and RQ'/GT1':** Bidirectional request/grant lines for master bus arbitration.
	    4. **LOCK':** Prevents other bus masters from gaining control of the system bus during the active cycle. 
