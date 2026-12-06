To allocate **`192.168.1.0/24`** using **VLSM**, sort departments from largest to smallest host requirement and choose the smallest host bit count $h$ where $2^h - 2 \ge \text{hosts}$ (prefix $= 32 - h$):

### Host Bit Calculation

- **Sales (100 hosts):** $2^7 - 2 = 126 \ge 100 \rightarrow h = 7$, prefix **`/25`** (block size $128$)
    
- **Purchase (50 hosts):** $2^6 - 2 = 62 \ge 50 \rightarrow h = 6$, prefix **`/26`** (block size $64$)
    
- **Accounts (25 hosts):** $2^5 - 2 = 30 \ge 25 \rightarrow h = 5$, prefix **`/27`** (block size $32$)
    
- **Management (5 hosts):** $2^3 - 2 = 6 \ge 5 \rightarrow h = 3$, prefix **`/29`** (block size $8$)
    

### VLSM Allocation Table

|**Department**|**Required**|**Usable**|**Network Address**|**Subnet Mask**|**Valid Host Range**|**Broadcast Address**|
|---|---|---|---|---|---|---|
|**Sales**|100|126|`192.168.1.0/25`|`255.255.255.128`|`192.168.1.1` – `192.168.1.126`|`192.168.1.127`|
|**Purchase**|50|62|`192.168.1.128/26`|`255.255.255.192`|`192.168.1.129` – `192.168.1.190`|`192.168.1.191`|
|**Accounts**|25|30|`192.168.1.192/27`|`255.255.255.224`|`192.168.1.193` – `192.168.1.222`|`192.168.1.223`|
|**Management**|5|6|`192.168.1.224/29`|`255.255.255.248`|`192.168.1.225` – `192.168.1.230`|`192.168.1.231`|

_(Unallocated remaining space: `192.168.1.232` – `192.168.1.255`, i.e., `192.168.1.232/29` and `192.168.1.240/28` — 24 addresses available for future links or growth.)_