- **$DT/\overline{R}$ (Data Transmit/Receive):** $DT/\overline{R}$ is an output signal. It is used to control direction of data flow through transceiver.
- **$\overline{DEN}$ (Data Enable):** It is provided as an output enable for the 8286/8287 in a minimum mode system which uses the transceiver.
- **ALE (Address Latch Enable):** It is an output signal and can be used to demultiplex the $AD_0 - AD_{15}$ into $A_0 - A_{15}$ and $D_0 - D_{15}$. 
```mermaid
flowchart LR
subgraph MP["8086"]
	direction TB
	AD["AD₀ - AD₁₅"]
	AS["A₁₆/S₃ - A₁₉/S₆"]
	ALE["ALE"]
end

COMB((" "))
TAP1((" "))
TAP2((" "))

LATCH["8282 / 8283"]

ADDR["A₀ - A₁₉"]
DATA["D₀ - D₁₅"]
STAT["S₃ - S₆"]

AD --- COMB
AS --- COMB
COMB -- "/ 20 lines" --- TAP1
TAP1 --> LATCH
ALE --> LATCH

LATCH -- "/" --> ADDR
TAP1 --- TAP2
TAP2 -- "/" --> DATA
TAP2 -- "/" --> STAT

style COMB width:1px,height:1px
style TAP1 width:1px,height:1px
style TAP2 width:1px,height:1px
```
- **$M/\overline{IO}$:** It is an output signal and can be used to distinguish a memory access ($M/\overline{IO} = \text{HIGH}$) from an I/O access ($M/\overline{IO} = \text{LOW}$).
- **$\overline{WR}$:** This signal indicates that the processor is performing a write memory or write I/O operation, depending on the $M/\overline{IO}$ signal, when $\overline{WR}$ is LOW.
- **$\overline{INTA}$:** It is used to acknowledge an interrupt.
- **HOLD:** It is used for DMA.
- **HLDA:** This signal acknowledges the HOLD request.

--- 
### Navigation 
* [[minimum mode]] 
* [[minimum mode config]]