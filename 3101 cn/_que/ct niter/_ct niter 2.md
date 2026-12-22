1. 
	1. What is Congestion. Write down the mechanism of congestion control used in TCP protocol.
	2. Compare and contrast among TCP Tahoe, Reno, and New Reno algorithm considering three duplicate acknowledgments (ACKs).
	3. Answer the following questions with a short justification, considering the given figure using TCP Reno (Assume that the ACK of a lost segment arrives directly after the three duplicate ACKs.)
	   ![[Pasted image 20261206141551.png]]

		1. What is the initial value of ssthresh at the first, 18th, and 24th transmission round?
		2. Identify the time intervals when TCP slow start and congestion avoidance are operating.
		3. Find out if the segment loss detected after the 16th and 22nd transmission round is detected by a triple duplicate ACK or by a timeout.

2. 
	1. Define subnetting. Discuss the class A, B, C, D and E address formats for IPv4 addressing.
	2. Answer the following IPv4 addressing problems:
		1. Which subnet does host 192.168.60.172/29 belong to?
		2. What valid host range is the IP address 172.23.25.100 with subnet mask 255.255.254.0 a part of?
		3. What is the first valid host on the subnetwork of 172.17.95.130/25?
		4. You need 11 subnets with up to 11 hosts on each subnet. What subnet mask should you use?
	3. Suppose you are the Network Administrator for the network given in the figure below. Using the subnetting (VLSM) technique, choose an appropriate classful IP address from a given private classful IP address range and allocate it efficiently so that wastage of IP addresses is minimized. Derive the network address, broadcast address and subnet mask for each LAN and WAN subnet. 
	   ![[Pasted image 20261206141812.png]]

3. 
	1. Write down the taxonomy of routing protocol with proper example. 
	2. For the graph G = (V, E) shown in the figure below, where V is the set of routers and E is the set of links, use Dijkstra’s link-state routing algorithm to compute the least-cost path from node B to all other nodes. Show the resulting least-cost-path tree and the forwarding table for B. 
	   ![[Pasted image 20261206141839.png]]
	3. Consider the network, where distance-vector routing updates are exchanged among neighboring nodes every 10 seconds, starting at t = 10s, with synchronized clocks. Given node A’s forwarding table at t = 5s, complete the forwarding tables at 15s, 25s, and 35s.
	   ![[Pasted image 20261206141848.png]]

| destination | next hop | cost |
| ----------- | -------- | ---- |
| b           | b        | 5    |
| c           | c        | 20   |
| d           | d        | 30   |
| e           | -        | inf  |
| f           | -        | inf  |
