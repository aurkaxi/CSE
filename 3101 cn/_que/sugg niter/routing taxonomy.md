|**Dimension**|**Category**|**Key Characteristics**|**Examples**|
|---|---|---|---|
|**Administrative Scope**|**Interior Gateway Protocols (IGP)**|Routes **within** a single Autonomous System (AS) under unified policy.|**OSPF**, **RIP**, **EIGRP**, **IS-IS**|
||**Exterior Gateway Protocols (EGP)**|Routes **between** separate ASes across the Internet using path/policy rules.|**BGP** (specifically eBGP)|
|**Algorithm / Update Mechanism**|**Distance Vector (DV)**|Shares distance vectors with neighbors; uses Bellman-Ford; prone to slow convergence/loops without safeguards.|**RIP** (v1/v2), **IGRP**|
||**Link State (LS)**|Floods LSAs so every router builds a full topology map; runs Dijkstra's shortest-path algorithm.|**OSPF**, **IS-IS**|
||**Path Vector**|Advertises full AS-path sequences to prevent loops and enforce inter-AS policies.|**BGP**|
||**Hybrid / Advanced DV**|Combines distance-vector concepts with bounded updates/diffusing computation (DUAL).|**EIGRP**|
|**Operation / Route Discovery**|**Proactive (Table-Driven)**|Maintains up-to-date routing tables continuously regardless of immediate traffic demand (common in wired networks & some MANETs).|**OSPF**, **RIP**, **OLSR**, **DSDV**|
||**Reactive (On-Demand)**|Discovers routes only when a source needs to send data (common in wireless ad-hoc / MANETs).|**AODV**, **DSR**|
|**Addressing / Network Type**|**Unicast**|Delivers packets from one source to a single destination.|**OSPF**, **BGP**, **RIP**|
||**Multicast**|Delivers packets from one/multiple sources to a subscribed group of receivers.|**PIM** (Sparse/Dense Mode), **DVMRP**, **MOSPF**|
||**IPv4 vs. IPv6 Support**|Carries IPv4 prefixes, IPv6 prefixes, or both via address families.|**OSPFv2** (IPv4) vs. **OSPFv3** (IPv6), **RIPng** (IPv6), **MP-BGP**|