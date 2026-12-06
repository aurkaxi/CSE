For $m = 2$, sequence numbers are $0, 1, 2, 3$ ($2^2 = 4$ total values). Exceeding the window limits causes sequence number ambiguity between old and new frames.

### Go-Back-N: Max Window $= 2^m - 1 = 3$

- **Why $4$ fails:**
    
    1. Sender sends frames `0, 1, 2, 3`; receiver accepts all and sends cumulative `ACK3`.
        
    2. All four `ACK3`s are lost; sender times out and retransmits `0, 1, 2, 3`.
        
    3. Receiver expects `0` (next after `3`), accepts the retransmitted `0, 1, 2, 3` as **new** frames, causing duplicate data.
        
- **Why $3$ works:**
    
    1. Sender sends `0, 1, 2`; receiver accepts all and sends `ACK2`.
        
    2. If `ACK2`s are lost, sender retransmits `0, 1, 2`; receiver expects `3`, so it discards `0, 1, 2` instead of treating them as new frames.
        

### Selective Repeat: Max Window $= 2^{m-1} = 2$

- **Why $3$ fails:**
    
    1. Sender sends `0, 1, 2`; receiver accepts all and sends `ACK0, ACK1, ACK2`.
        
    2. All ACKs are lost; sender times out and retransmits `0` (old frame).
        
    3. Meanwhile, receiver's window has slid to `[3, 0, 1]`, so it accepts retransmitted `0` as a **new** frame `0`, causing duplication.
        
- **Why $2$ works:**
    
    1. Sender sends `0, 1`; receiver accepts both and sends `ACK0, ACK1`.
        
    2. Even if all ACKs are lost and sender retransmits `0`, receiver's window `[2, 3]` does not contain `0`, so old `0` is rejected cleanly.
        

### Summary ($m = 2$)

|**Protocol**|**Formula**|**Max Window (m=2)**|**Consequence of Exceeding Limit**|
|---|---|---|---|
|**Go-Back-N**|$2^m - 1$|**3**|Lost cumulative ACKs cause retransmitted frames to be accepted as new.|
|**Selective Repeat**|$2^{m-1}$|**2**|Lost ACKs + window slide cause old retransmitted frames to overlap new window.|