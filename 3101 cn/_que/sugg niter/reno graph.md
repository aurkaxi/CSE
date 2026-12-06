Considering the given TCP Reno graph, answer the following with brief justifications (assume the lost segment’s ACK arrives immediately after three duplicate ACKs):
	   ![[Pasted image 20261202221237.png]]
		1. Determine the initial ssthresh at rounds 1, 18, and 24.
		2. Identify the periods of slow start and congestion avoidance.
		3. Find out whether segment loss after rounds 16 and 22 is detected by triple duplicate ACK or timeout.
### **1. Initial** `ssthresh` **values**

In TCP Reno, `ssthresh` is set to half the congestion window when packet loss is detected.

|Round|`ssthresh`|Justification|
|---|---|---|
|1|32 segments|Initial threshold; slow start ends at 32|
|18|21 segments|Half of the window at round 16: \(42/2=21\)|
|24|14.5 segments|Half of the window at round 22: \(29/2=14.5\)|

### **2. Slow Start and Congestion Avoidance periods**

- **Slow Start:** Rounds 1–6 (exponential growth).
    
- **Congestion Avoidance:** Rounds 6–16 (linear growth).
    
- **Congestion Avoidance:** Rounds 17–22 (resumes after fast recovery).
    
- **Slow Start:** Rounds 23–26 (after timeout).
    

### **3. Segment loss detection**

- **After round 16: Triple Duplicate ACK.** The congestion window decreases approximately by half (from 42 to 24, including Reno's fast recovery adjustment).
    
- **After round 22: Timeout.** The congestion window drops to 1 segment, indicating a timeout. TCP resets `cwnd` to 1 MSS and enters Slow Start.
    

**Conclusion:** TCP Reno uses Fast Retransmit and Fast Recovery for the first loss, but Slow Start after the second loss.