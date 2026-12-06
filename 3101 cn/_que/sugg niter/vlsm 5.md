### Classful Block Selection

- Total VLSM address space required across all 5 LANs and 5 point-to-point WAN links is **$20,756$ addresses** (`LAN-4` alone needs $5,000$ hosts, requiring a `/19` block of $8,192$ addresses).
    
- A **Class C** (`/24`, $256$ addresses) is too small, while a **Class A** (`/8`, $16,777,216$ addresses) causes massive wastage.
    
- **Best Classful Choice:** A **Class B** network block such as **`172.16.0.0/16`** (default mask `255.255.0.0`, $65,536$ addresses) accommodates all subnets with minimal wastage.
    

### Host Bit Sizing (Sorted Largest to Smallest)

- **LAN-4 (5,000 hosts):** $2^{13} - 2 = 8,190 \ge 5,000 \rightarrow$ **`/19`** ($8,192$ total)
    
- **LAN-2 (4,096 hosts):** $2^{13} - 2 = 8,190 \ge 4,096 \rightarrow$ **`/19`** ($8,192$ total)
    
- **LAN-5 (1,096 hosts):** $2^{11} - 2 = 2,046 \ge 1,096 \rightarrow$ **`/21`** ($2,048$ total)
    
- **LAN-3 (1,024 hosts):** $2^{11} - 2 = 2,046 \ge 1,024 \rightarrow$ **`/21`** ($2,048$ total)
    
- **LAN-1 (127 hosts):** $2^{8} - 2 = 254 \ge 127 \rightarrow$ **`/24`** ($256$ total)
    
- **WAN-1 to WAN-5 (2 hosts each):** $2^{2} - 2 = 2 \ge 2 \rightarrow$ **`/30`** ($4$ total each)
    

### VLSM Subnet Allocation (`172.16.0.0/16`)

|**Segment**|**Hosts Needed**|**Network Address**|**Subnet Mask**|**Broadcast Address**|
|---|---|---|---|---|
|**LAN-4**|5000|`172.16.0.0/19`|`255.255.224.0`|`172.16.31.255`|
|**LAN-2**|4096|`172.16.32.0/19`|`255.255.224.0`|`172.16.63.255`|
|**LAN-5**|1096|`172.16.64.0/21`|`255.255.248.0`|`172.16.71.255`|
|**LAN-3**|1024|`172.16.72.0/21`|`255.255.248.0`|`172.16.79.255`|
|**LAN-1**|127|`172.16.80.0/24`|`255.255.255.0`|`172.16.80.255`|
|**WAN-1**|2|`172.16.81.0/30`|`255.255.255.252`|`172.16.81.3`|
|**WAN-2**|2|`172.16.81.4/30`|`255.255.255.252`|`172.16.81.7`|
|**WAN-3**|2|`172.16.81.8/30`|`255.255.255.252`|`172.16.81.11`|
|**WAN-4**|2|`172.16.81.12/30`|`255.255.255.252`|`172.16.81.15`|
|**WAN-5**|2|`172.16.81.16/30`|`255.255.255.252`|`172.16.81.19`|