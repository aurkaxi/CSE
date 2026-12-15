### Sequence of DMA Transfer
1. $\mu\text{P}$ initializes the DMAC by giving the starting address and the number of bytes to be transferred.
2. An **I/O device requests** the **DMAC,** to perform DMA transfer, **through the DREQ line.**
3. The **DMAC** in turn sends a **request signal to** the **$\mu\text{P}$,** through the **HOLD line.**
4. The **$\mu\text{P}$ finishes the current machine cycle** and **releases** the **system bus** (gets disconnected from it). It also **acknowledges** receiving the HOLD signal through the **HLDA line.**
5. The **DMAC acquires control of the system bus.** The **DMAC sends** the **DACK signal** to the I/O peripheral and the **DMA transfer begins.**
6. After every byte is transferred, the Address Reg is incremented (or decremented) and the Count Reg is decremented.
7. This continues till the Count reaches zero (Terminal Count). Now the DMA transfer is completed.
8. **At the end** of the transfer, **the system bus is released by the DMAC** by making HOLD = 0. Thus **$\mu\text{P}$ takes control of the system bus** and continues its operation.

### Example: Floppy Drive to Memory Transfer
![[dma working.png]]

Suppose a floppy drive that is connected at input-output port wants to transfer data to memory, the following steps are performed:

* **Step-1:** First of all the floppy drive will send a DMA request (DREQ) to the DMAC, it means the floppy drive wants its DMA service.
* **Step-2:** Now the DMAC will send a HOLD signal to the CPU.
* **Step-3:** After accepting the DMA service request from the DMAC, the CPU will send hold acknowledgment (HLDA) to the DMAC, it means the microprocessor has released control of the address bus the data bus to DMAC and the microprocessor/computer is bypassed during DMA service.
* **Step-4:** Now the DMAC will send one acknowledgement (DACK) to the floppy drive which is connected at the input-output port. It means the DMAC tells the floppy drive be ready for its DMA service.
* **Step-5:** Now with the help of input-output read and memory write signal the data is transferred from the floppy drive to the memory.
