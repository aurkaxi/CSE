![[8086 8237 interfacing.jpg]]

* DMA means transferring data directly between memory and I/O.
* DMA transfers are very fast as compared to microprocessor based transfers due to two reasons.
  1. They are hardware based so no time is wasted in fetching and decoding instructions.
  2. Transfers are directly between memory and I/O without data going via the microprocessor.
* To perform a DMA transfer we need a DMA Controller like 8237 / 8257.
* It is capable of taking control of the buses from the microprocessor.
* The process is performed as follows:
  1. By default, Microprocessor is the bus master.
  2. To start a DMA based transfer, microprocessor programs two registers inside the DMAC called CAR and CWCR giving the starting address and the number of bytes to be transferred.
  3. DMAC now ensures that the I/O device is ready for the transfer by checking the $DREQ$ signal.
  4. If $DREQ = 1$, then DMAC gives $HOLD$ signal to the Microprocessor requesting control of the system buses.
  5. Microprocessor releases control of the bus after finishing current machine cycle.
  6. Microprocessor gives $HLDA$ informing DMAC that it is now the bus master.
  7. DMAC issues $DACK$ to I/O device indicating that the transfer is about to begin.
  8. Now DMAC transfers one byte in one cycle.
  9. After every byte is transferred the Address register and Count register are decremented by 1.
  10. This repeats till Count reaches “0” also called Terminal Count.
  11. Now the transfer is complete.
  12. DMAC returns the system bus to Microprocessor by making $HOLD = 0$.
  13. Microprocessor once again becomes bus master.
  14. When microprocessor is the bus master, microprocessor controls the buses. Hence the upper latches and decoder are enabled. That’s why by default, in DMAC, $AEN$ is 0 indicating that microprocessor is the bus master.
  15. When DMAC becomes bus master, $AEN$ becomes 1. Now microprocessor’s latch and decoder are disabled. Instead DMAC will issue address and control signals.
  16. DMAC gives 16-bit address.
  17. $A_0–A_7$ are not multiplexed so they are directly connected to address bus.
  18. $A_8–A_{15}$ and $D_0–D_7$ are multiplexed as $DB_0–DB_7$. They are given to the lower latch.
  19. The $ADSTB$ (Address Strobe, same as $ALE$), helps the latch to capture address that’s $A_8–A_{15}$. This connects to the address bus.
  20. The part not captured by the latch, carries data $D_0–D_7$. This is connected to the data bus.
  21. $A_0–A_3$ are bidirectional as they are used by the microprocessor for internal selection while giving commands.
  22. Similarly, $\overline{\text{IOR}}$ and $\overline{\text{IOW}}$ are bidirectional as DMAC is an I/O device so it also receives $\overline{\text{IOR}}$ and $\overline{\text{IOW}}$ from the microprocessor, apart from itself generating the four control signals $\overline{\text{MEMR}}$, $\overline{\text{MEMW}}$, $\overline{\text{IOR}}$ and $\overline{\text{IOW}}$.
  23. It is important to note that DMAC can only produce a 16-bit address whereas the actual address is 20-bit. Hence the upper 4 bits of the address, $A_{16}–A_{19}$, have to be still produced by the microprocessor. They are stored in the topmost latch, which is not disabled when $AEN$ becomes 1.

### I/O Map of DMAC 8237 / 8257

| I/O Map DMAC 8237 / 8257 | $A_7$ | $A_6$ | $A_5$ | $A_4$ | $A_3$ | $A_2$ | $A_1$ | $A_0$ | I/O Address |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 16 Internal addresses of DMAC (Start) | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | `80H` |
| 16 Internal addresses of DMAC (End) | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 0 | `9EH` |

### List of 16 Internal Addresses of DMAC

| Operation | $A_3$ | $A_2$ | $A_1$ | $A_0$ | $\overline{\text{IOR}}$ | $\overline{\text{IOW}}$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Read Status Register | 1 | 0 | 0 | 0 | 0 | 1 |
| Write Command Register | 1 | 0 | 0 | 0 | 1 | 0 |
| Read Request Register | 1 | 0 | 0 | 1 | 0 | 1 |
| Write Request Register | 1 | 0 | 0 | 1 | 1 | 0 |
| Read Command Register | 1 | 0 | 1 | 0 | 0 | 1 |
| Write Single Mask Bit | 1 | 0 | 1 | 0 | 1 | 0 |
| Read Mode Register | 1 | 0 | 1 | 1 | 0 | 1 |
| Write Mode Register | 1 | 0 | 1 | 1 | 1 | 0 |
| Set First/Last F/F | 1 | 1 | 0 | 0 | 0 | 1 |
| Clear First/Last F/F | 1 | 1 | 0 | 0 | 1 | 0 |
| Read Temporary Register | 1 | 1 | 0 | 1 | 0 | 1 |
| Master Clear | 1 | 1 | 0 | 1 | 1 | 0 |
| Clear Mode Reg. Counter | 1 | 1 | 1 | 0 | 0 | 1 |
| Clear Mask Register | 1 | 1 | 1 | 0 | 1 | 0 |
| Read All Mask Bits | 1 | 1 | 1 | 1 | 0 | 1 |
| Write All Mask Bits | 1 | 1 | 1 | 1 | 1 | 0 |
