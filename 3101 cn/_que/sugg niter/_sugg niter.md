1. Network Fundamentals & Models
	1. Define computer networks. Discuss the advantages and disadvantages of networking. [[1. computer networks]]
	2. Explain the basic communication model in network with process diagram. [[12. basic communication model]]
	3. Describe some different kinds of services that are benefited by networking technology in today’s world. [[13. real world network]]
	4. Compare the OSI model with the TCP/IP model. [[2. OSI vs TCP]]
	5. Why is an ad-hoc network called an infrastructure-less network? [[4 adhoc]]
	6. What is Dynamic Topology? [[7. Dynamic Topology]]
2. Switching, Delay, Bandwidth & Throughput
	1. Define switching and explain the different types of switching techniques used in computer networks. [[4. switching]]
	2. Does the Internet use virtual-circuit switching? Justify. [[2.2 virtual circuit]]
	3. Explain Circuit Switching and Packet Switching with appropriate figure. Write down the pros and cons of these two. Compare them in terms of latency and jitter with proper explanation. [[2. Switching]]
	4. What do you know about delays in computer networks? [[1. Delays]]
	5. A link has a transmission rate of 100 Mbps and a propagation delay of 10 ms. Calculate the total delay to send a 10 KB file. [[11. delay]]
	6. Write down the differences between Bandwidth and Throughput. [[3. Bandwidth vs Throughput.]]
	7. Mention some real-world examples of throughput. [[4. throughput.]]
3. Data Link Layer: Framing, Flow & Error Control
	1. Explain the framing concepts and the reasons for its use in network communication. [[20. framing concepts]]
	2. Draw the HDLC control field format and describe it for I-frame and S-frame. [[14. HDLC]]
	3. Define flow control and error control (short notes). [[24. flow error control]]
	4. Give the taxonomy / classification of the protocols used for flow control. [[10.2 flow control.]]
	5. Give an overview of flow control with the stop-and-wait protocol. [[13. stop-and-wait]]
	6. Write short notes on piggybacking and token passing. [[3101 cn/_que/final 2024/8. piggybacking|8. piggybacking]]
	7. Address the benefits of piggybacking for flow control algorithms. [[3101 cn/_que/final 2023/8. piggybacking|8. piggybacking]]
	8. Discuss the Go-Back-N ARQ and Selective Repeat ARQ processes, explaining (illustrating) the sending window size concept for a sender. [[9. sliding-window error-control]]
	9. considering the given scenario for N=4, if pkt2 is lost, explain how go-back-n and selective repeat handle retransmissions and acknowledgements [[error control example]]
	   ![[_sugg niter 1.png]]
	10. for m = 2, demonstrate with an example why the maximum sender window size is 2^m - 1 in go-back-n arq, whereas it is 2^(m-1) in selective repeat arq [[why formula]]
4. MAC Address, Wireless LAN & IEEE 802.11
	1. What is a MAC address? Describe its components. [[6. MAC address]]
	2. Compare and contrast between MAC address and IP address. [[23. MAC vs IP]]
	3. Is the size of the ARP packet fixed? [[10.1. ARP packet]]
	4. Explain the IEEE 802.11 architecture. [[21. IEEE 802.11]]
	5. Draw the IEEE 802.11 MAC frame format and explain its four address fields compared to the single address in CTS/ACK frames. [[mac frame]]
	6. Explain hidden and exposed terminal problems and a method to overcome the hidden terminal problem. [[terminal]]
	7. In wireless communication, how are collisions handled by MAC protocols? What are the key performance metrics for evaluating MAC protocols? [[20. MAC protocols]]
	8. Draw the IEEE 802.11 Distributed Coordination Function (DCF) timing diagram for the given scenario, showing DIFS, SIFS, RTS, CTS, back-off, NAV, DATA, and ACK, considering [[dcf]]:
		1. A, B, D, and E are neighbors; C and D are also neighbors.
		2. After E completes an ACK transmission to F, F accesses the medium first.
		3. A and D simultaneously have DATA to send to B and C, respectively.
		4. D and A choose back-off periods of 5 and 8 slots, respectively.
5. Network Layer: Forwarding & Routing
	1. What do you mean by packet forwarding? How is it related with the network layer? [[3. packet forwarding]]
	2. What are the differences between Routing and Flooding? [[1. Routing vs Flooding]]
	3. Describe the differences between static and dynamic routing. [[19. static vs dynamic]]
	4. Write down the taxonomy of routing protocols with proper example. [[routing taxonomy]]
	5. Demonstrate the concept of intra-domain and inter-domain routing protocols. [[22. routing protocols.]]
	6. What are routing algorithms? Compare distance vector and link state algorithms. [[21. routing algorithm]]
	7. Write down the steps of DVR (Distance Vector Routing). [[19. DVR]]
	8. For the given graph, determine the shortest paths from node B, and construct the least-cost path tree with forwarding table using Dijkstra’s algorithm. [[niter 2 3.2]]
	   ![[_sugg niter 2.png]]
	9. Consider the network below, starting at t = 10 s with synchronized clocks. Complete node A’s forwarding tables at 15 s, 25 s, and 35 s using distance-vector routing [[niter 2 3.3]]
	   ![[Pasted image 20261202220104.png]]
A’s Forwarding Table at t = 5 s

| destination | next hop | cost |
| ----------- | -------- | ---- |
| b           | b        | 5    |
| c           | c        | 20   |
| d           | d        | 30   |
| e           | --       | inf  |
| f           | --       | inf  |
6. IPv4 Addressing – Concepts (Classes, Subnetting, CIDR, NAT)
	1. What is sub-netting and why is it used in IP? [[15. sub-netting]]
	2. What are the different classes of IPv4 addresses (A, B, C, D and E)? Discuss their address formats and give the range of each class. [[8. IPv4 class]]
	3. How does CIDR differ from traditional (classful) IP addressing? Write down several advantages of CIDR over the traditional class-based addressing system. [[23. CIDR]] [[24. cidr]]
	4. Mention the 3 points which should be kept in mind while supernetting. Explain with proper example. [[4. supernetting]]
	5. What are the roles of Broadcast Addresses in routing? [[7. Broadcast Addresses]]
	6. Differentiate between private IP addresses and public IP addresses. What is NAT? How does NAT help private networks connect to the Internet? [[14. nat]] [[5 nat]]
7. IPv4 Addressing – Math Problems
	1. Classful addressing
	    1. [[10. ip properties]] For the following IP addresses, identify the Class, Network IP Address and Broadcast Address of each:
		    1. 1.2.3.4
		    2. 300.1.2.3
		    3. 10.15.20.60
		    4. 130.1.2.3
		    5. 150.0.150.150
		    6. 200.1.10.100
		    7. 220.15.1.10
	    2. How many bits are allocated for Network ID and Host ID in the address 23.192.157.234? [[22. net host id]]
	    3. Given IP address 132.6.17.85 and default class B mask, find the beginning address (network address). [[6. network address]]
	    4. If a class B network on the Internet has a subnet mask of 255.255.248.0, what is the maximum number of hosts per subnet? [[9. subnet size]]
	2. CIDR, subnet masks & subnetting
	    1. Convert the following CIDR prefixes into subnet masks: /20, /22, /30. [[1 cidr 2 mask]]
	    2. Convert the following subnet masks into CIDR notation: 255.255.255.192, 255.255.252.0, 255.255.255.248. [[2 mask 2 cidr]]
	    3. [[5. Subnet Mask]] Write the Subnet Mask, Subnet Address, Broadcast Address and valid Host range for the following addresses:
		    1. 192.168.1.66/27
		    2. 192.168.1.5/28
		4. [[math]] Answer the following IPv4 addressing problems:
			1. Identify the subnet containing host 192.168.60.172/29.
			2. Determine the valid host range for 172.23.25.106/23.
			3. Find the first valid host address in the subnet containing 172.17.95.130/25.
			4. Determine the subnet mask for 11 subnets with 11 hosts each in 192.168.1.0.
	    5. [[range from ip]] A classless address is given as 167.199.170.82/27. Calculate the number of addresses in the network.
	    6. Given the CIDR representation 20.10.30.35/27, find the range of IP addresses in the CIDR block. [[22 cidr]]
	    7. [[23. subnet]] A packet is received which has destination address 200.1.2.20/26. Find and explain how the router will identify which subnet address the network belongs to.
	    8. [[16. subnet]] A customer is using a Class C network of 192.168.10.0 subnetted with a 28-bit subnet mask.
		    1. Find the assignable addresses available in each of the subnets.
		    2. Given a subnet of 172.16.5.6/21, identify the IP addresses that belong to this subnet.
	    9. [[16 flsm]] Consider the 128.100.112.0/21 block of IP addresses. This block must be divided into four sub-networks that each have at least 500 IP addresses.
		    1. Give the subnet mask of the four new sub-networks.
		    2. Specify the network address and the network prefix for each sub-network.
		    3. Identify the broadcast IP address for each sub-network.
	3. Supernetting
	    1. [[5. supernetting]] Suppose 4 small networks of class C: 196.1.16.0/24, 196.1.17.0/24, 196.1.18.0/24, 196.1.19.0/24. Check whether the three conditions of supernetting are satisfied or not, and then build a bigger network that has a single network ID.
	4. VLSM / IP plan design
	    1. An organization has the network 172.16.0.0/24 and requires subnets for: LAN 1 – 60 hosts, LAN 2 – 30 hosts, LAN 3 – 14 hosts, LAN 4 – 6 hosts. [[3 vlsm]]
	    2. An organization has the 192.168.1.0/24 network with four departments: Sales – 100 computers, Purchase – 50 computers, Accounts – 25 computers, Management – 5 computers. Calculate the VLSM. [[20. vlsm]]
	    3. A network consists of three LANs (LAN1, LAN2, LAN3) connected with three serial links F, G and H, each with 2 hosts. Design an IP plan using VLSM if your class IP is 192.168.10.0/24, where LAN1 has 25 hosts, LAN2 has 55 hosts and LAN3 has 12 hosts. [[6. vlsm]]
	    4. [[vlsm 5]] Considering minimum wastage, allocate a suitable classful IP address to the given network, and determine the Network Address, Broadcast Address, and Subnet Mask for each LAN and WAN.
	   ![[Pasted image 20261202220932.png]]

9. IPv6
	1. Explain in detail the IPv6 address format. [[18. IPv6]]
	2. Differentiate between IPv4 and IPv6. Sketch the IPv4 datagram (frame) format and compare it with IPv6. [[15. IP frame format]]
	3. Write down the transition strategies from IPv4 to IPv6. [[18. IPv4 to IPv6]]
	4. Compress: 2001:0DB8:0000:0000:0001:0000:0000:0010 [[7 compress]]
	5. Expand the following IPv6 address: 2001:DB8::1 [[8 expand]]
	6. If a block of 1 million addresses is allocated every picosecond, how long will the addresses last? [[17. 1 million]]
10. Transport Layer: TCP & UDP
	1. Compare and contrast TCP and UDP, highlighting their features and applications. [[5. TCP vs UDP.]]
	2. What are the advantages of using UDP over TCP? [[13. UDP over TCP]]
	3. Analyze the scenarios where connectionless and connection-oriented services are used. [[17. 1 million]]
	4. What is meant by handshaking protocol? Explain its importance in establishing network connections. [[15. handshaking]]
	5. Explain the three-way handshake mechanism with proper diagram. [[7. three-way handshake]]
11. Congestion Control
	1. What is congestion? Elaborate the congestion control approaches used to ensure efficient network performance. [[congestion control definition]] [[10. congestion control]]
	2. Briefly discuss the policies adopted by open-loop congestion control. [[3. open loop policies]]
	3. Explain the Leaky Bucket Algorithm with neat sketch. [[11. Leaky Bucket]]
	4. Write down the mechanism of congestion control used in the TCP protocol. [[tcp congestion control mechanism]]
	5. Explain the congestion control mechanism of TCP Tahoe with a suitable diagram. [[6 tcp tahoe]]
	6. Write down the features and benefits of TCP Tahoe. [[14. TCP Tahoe]]
	7. Discuss TCP Reno with congestion window. [[12. TCP Reno]]
	8. Compare TCP Tahoe, Reno, and NewReno in response to three duplicate ACKs. [[duplicate ack]]
	9. [[reno graph]] Considering the given TCP Reno graph, answer the following with brief justifications (assume the lost segment’s ACK arrives immediately after three duplicate ACKs):
	   ![[Pasted image 20261202221237.png]]
		1. Determine the initial ssthresh at rounds 1, 18, and 24.
		2. Identify the periods of slow start and congestion avoidance.
		3. Find out whether segment loss after rounds 16 and 22 is detected by triple duplicate ACK or timeout.
12. Application Layer
	1. Let, a student enters http://example.com/course.html into a browser.
		1. Identify Protocol, Host, Port and Path of the given URL. [[1.1 url parts]]
		2. Depict object retrieval in both Non-Persistent and Persistent HTTP mode. [[1.3 persistent http]]
		3. Explain how a webpage loads after entering a URL in the Application layer. [[1.2 application layer]]
		4. Distinguish between Session and Persistent cookies considering an online website application. [[2.3 cookies diff]]
	2. List the steps involved when a user enters a URL (like www.exam.com) in a web browser until the corresponding IP address is obtained. [[25. dns]]
	3. Describe the interaction of various DNS servers (like root, top-level, authoritative and local). [[24. DNS servers]]
	4. Write down the role of HTTP status codes. Write the status codes for informational, server error and redirection. [[16. HTTP code]]
	5. Define HTTP response codes 100, 101, 200, 201, 203. [[21. HTTP code]]
	6. Explain the roles of UA, MTA, SMTP, MIME, and MAA in sending and receiving an email with attachments across multiple devices. [[4.1 email components]] [[4.2 mime]] [[4.3 imap pop3]] [[4.4 mta maa]]
	7. What is FTP? Discuss its functionality and mode of operation. [[26. FTP]]
	8. Describe the architecture of SNMP with its functions. [[17. SNMP]]
13. Network Security
	1. List the security protocols commonly used in wireless networks. [[18. security protocols]]
	2. Explain the concept of firewalls and antivirus with their types. [[19. firewalls and antivirus]]
z