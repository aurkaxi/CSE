16. Consider the `128.100.112.0/21` block of IP addresses. This block of addresses must be divided into four sub-networks that have each at least 500 IP addresses.
	1. Give the sub-net mask of the four new sub-networks.
	2. Specify the network address and the network prefix for each sub-network.
	3. Identify the broadcast IP address for each sub-network.


**Step 1: Calculate the new subnet mask**
Each subnet needs at least 500 addresses. $2^9 = 512 \text{ addresses}$. 
Therefore, 9 host bits are required. $\text{Prefix} = 32-9 = /23$
**New subnet mask:** `255.255.254.0` **(/23)**

The original `/21` block contains $2^{32-21}=2048$ addresses, so it can be divided into four `/23` subnets, each containing 512 addresses.

**Step 2: Network and broadcast addresses**
in third octet /23 has only 24-23=1 host bit. so, block size in third octet is 2^1 = 2.

|Subnet|Network Address / Prefix|Broadcast Address|
|---|---|---|
|1|`128.100.112.0/23`|`128.100.113.255`|
|2|`128.100.114.0/23`|`128.100.115.255`|
|3|`128.100.116.0/23`|`128.100.117.255`|
|4|`128.100.118.0/23`|`128.100.119.255`|

**Final Answer**
1. **Subnet mask:** `255.255.254.0` (/23)
2. **Network addresses:** As listed in the table.
3. **Broadcast addresses:** As listed in the table.

All four subnets fit exactly within the original `/21` network.