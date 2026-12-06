Given **N = 4**, the sender transmits four packets: `pkt0`, `pkt1`, `pkt2`, and `pkt3`. Since `pkt2` is lost, the two protocols handle retransmission differently.

### **1. Go-Back-N (GBN)**

- Receiver successfully receives `pkt0` and `pkt1` and sends cumulative ACKs.
    
- `pkt2` is lost.
    
- Receiver receives `pkt3` out of order and discards it.
    
- Receiver keeps sending a duplicate cumulative ACK indicating that `pkt2` is expected.
    
- After timeout, the sender retransmits **both** `pkt2` **and** `pkt3`.
    

Retransmission: pkt2, pkt3

### **2. Selective Repeat (SR)**

- Receiver successfully receives `pkt0` and `pkt1` and acknowledges them individually.
    
- `pkt2` is lost.
    
- Receiver receives `pkt3` and buffers it instead of discarding it. It sends an ACK for `pkt3`.
    
- After timeout (or receiving a NACK), the sender retransmits **only** `pkt2`.
    
- Receiver accepts `pkt2`, delivers it along with the buffered `pkt3`, and acknowledges `pkt2`.
    

Retransmission: pkt2 only

### **Comparison**

|Feature|Go-Back-N|Selective Repeat|
|---|---|---|
|Lost packet|`pkt2`|`pkt2`|
|Handling of `pkt3`|Discarded|Buffered|
|Acknowledgment|Cumulative ACK|Individual ACK|
|Retransmission|`pkt2`, `pkt3`|Only `pkt2`|
|Efficiency|Less efficient|More efficient|

**Key Difference:** Go-Back-N retransmits the lost packet and all subsequent unacknowledged packets, whereas Selective Repeat retransmits only the lost packet.