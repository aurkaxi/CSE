### DMA Data Transfer Modes
* **Block transfer** also called **Burst Mode:** DMAC performs full data transfer and only then return the bus back to 8086.
* **Cycle Stealing** also called **Single Byte transfer:** Both 8086 and DMAC perform Single Cycles alternately.
* **Demand transfer:** Transfer stops whenever DREQ becomes low, and resumes when DREQ becomes high again (transfer happens only on demand).
* **Transparent Mode** also called **Hidden Mode:** Transfer done only when 8086 is idle.

### Modes of DMAC
1. **Single Mode –** In this only one channel is used, means only a single DMAC is connected to the bus system.

![[dma single mode.png]]

2. **Cascade Mode –** In this multiple channels are used, we can further cascade more number of DMACs.

![[dma cascade mode.png]]
