1. Answer the following IPv4 addressing problems:
	1. Identify the subnet containing host 192.168.60.172/29.
	2. Determine the valid host range for 172.23.25.106/23.
	3. Find the first valid host address in the subnet containing 172.17.95.130/25.
	4. Determine the subnet mask for 11 subnets with 11 hosts each in 192.168.1.0.

### 1. Subnet for `192.168.60.172/29`

- **Block size (4th octet):** $2^{32-29} = 8$
    
- **Subnet boundary:** $172 \div 8 = 21\text{ R}4 \rightarrow 21 \times 8 = 168$
    
- **Subnet:** **`192.168.60.168/29`** _(range `.168`–`.175`, usable `.169`–`.174`)_
    

### 2. Valid Host Range for `172.23.25.106/23`

- **Block size (3rd octet):** $2^{24-23} = 2$
    
- **Network ID:** `172.23.24.0/23` _(3rd octet `24`–`25`)_
    
- **Broadcast address:** `172.23.25.255`
    
- **Valid host range:** **`172.23.24.1` – `172.23.25.254`**
    

### 3. First Valid Host for `172.17.95.130/25`

- **Block size (4th octet):** $2^{32-25} = 128$
    
- **Subnet ID:** `172.17.95.128/25` _(range `.128`–`.255`)_
    
- **First valid host:** **`172.17.95.129`**
    

### 4. Subnet Mask for 11 Subnets & 11 Hosts Each (`192.168.1.0`)

- **Subnet bits needed:** $2^4 = 16 \ge 11$ subnets $\rightarrow$ **4 bits** borrowed.
    
- **Host bits needed:** $2^4 - 2 = 14 \ge 11$ usable hosts $\rightarrow$ **4 bits** retained ($4 + 4 = 8$ host bits in `/24`).
    
- **New prefix & mask:** **`/28`** $\rightarrow$ **`255.255.255.240`** _(yields 16 subnets with 14 valid hosts each)_.