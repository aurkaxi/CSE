DMA Transfer is a **hardware controlled I/O** Transfer technique.

It is mainly used for **high-speed data transfer between I/O and Memory** where the speed of the peripheral is generally faster than the $\mu\text{P}$.

In Program Controlled I/O, Status or interrupt driven I/O the speed of transfer is **slow** mainly **because instructions** need to be **decoded** and **then executed** for the transfer.

**DMA transfer** is **software independent** and **hence much faster.**

A device known as the DMA Controller (DMAC) is responsible for the DMA transfer.

![[dma.jpg]]

### Signals
* **HOLD** – hold signal
* **HLDA** – hold acknowledgment
* **DREQ** – DMA request
* **DACK** – DMA acknowledgment

### Minimum Requirements of Each Channel
The DMA Controller (DMAC) does DMA transfer through its channels.

The minimum requirements of each channel are:
1. **Address Register** (to store the starting address for the transfer).
2. **Count Register** (to store the number of bytes to be transferred).
3. **A DREQ signal** from the IO device.
4. **A DACK signal** to the IO device.
