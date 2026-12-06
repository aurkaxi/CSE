**Given:** Network block = `128.100.112.0/21`

We need four subnets, each supporting at least 500 IP addresses.

### **1. Find the new subnet mask**

Each subnet requires at least 500 addresses.

\[ 2^9=512 \text{ addresses} \]

Therefore, host bits = 9.

\[ \text{Prefix}=32-9=/23 \]

**Subnet mask =** `255.255.254.0`

### **2 & 3. Network and broadcast addresses**

The block size in the third octet is:

\[ 256-254=2 \]

Thus, the four subnets are:

|Subnet|Network Address / Prefix|Broadcast Address|
|---|---|---|
|1|`128.100.112.0/23`|`128.100.113.255`|
|2|`128.100.114.0/23`|`128.100.115.255`|
|3|`128.100.116.0/23`|`128.100.117.255`|
|4|`128.100.118.0/23`|`128.100.119.255`|

**Final Answer:**

- New subnet mask: `255.255.254.0` **(/23)**
    
- Total addresses per subnet: **512**
    
- Usable host addresses per subnet: **510**
    

All four subnets fit within the original `/21` network block.