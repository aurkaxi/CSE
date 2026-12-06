6. explain the congestion control mechanism of TCP tahoe with a suitable diagram. 

![[tcp tahoe congestion window.png]]

**TCP Tahoe** is an early congestion-control algorithm that detects network congestion from **packet loss**—either via a **retransmission timeout (RTO)** or **3 duplicate ACKs**—and regulates sending rate using two state variables:
- **`cwnd` (Congestion Window):** Maximum unacknowledged bytes/segments the sender can have in flight.
- **`ssthresh` (Slow Start Threshold):** Target window size separating exponential growth from linear growth.

1. Slow Start
	- TCP begins with a small congestion window, usually `cwnd = 1 MSS`.
	- For every ACK received, TCP increases `cwnd` by 1 MSS.
	- As a result, `cwnd` doubles during each round-trip time (RTT), producing **exponential growth**.
	- This phase continues until `cwnd` reaches `ssthresh`.
```
cwnd = 1 MSS
After RTT 1: cwnd = 2 MSS
After RTT 2: cwnd = 4 MSS
After RTT 3: cwnd = 8 MSS
```

2. AIMD Phase
   When `cwnd >= ssthresh`, TCP enters the **AIMD phase** (also called congestion avoidance).
	- **Additive Increase:** Increase `cwnd` by approximately 1 MSS per RTT.
	- **Multiplicative Decrease:** When congestion is detected, reduce `cwnd` sharply.
```
cwnd = 8 MSS
After RTT 1: cwnd = 9 MSS
After RTT 2: cwnd = 10 MSS
After RTT 3: cwnd = 11 MSS
```
This linear increase prevents TCP from rapidly overwhelming the network after recovering from congestion.

3. Fast Retransmission
   TCP Tahoe uses fast retransmission when it receives **three duplicate ACKs**, indicating that a segment was probably lost.
	- TCP immediately retransmits the missing segment without waiting for the retransmission timer to expire.
	- It sets:
```
ssthresh = cwnd / 2
cwnd = 1 MSS
```
- TCP then returns to the **Slow Start** phase.
