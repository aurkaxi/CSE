- **Extract Subnet Mask from `/26`:** A `/26` prefix sets the first 26 bits to `1` and the remaining 6 bits to `0`, giving subnet mask `255.255.255.192` (`11111111.11111111.11111111.11000000`).
    
- **Perform Bitwise AND:** The router performs a bitwise logical **AND** between the destination IP and the subnet mask (the first three octets match unchanged):
    
    - Destination IP (4th octet): `20` $\rightarrow$ `00010100`
        
    - Subnet Mask (4th octet): `192` $\rightarrow$ `11000000`
        
    - Bitwise AND result: `00000000` $\rightarrow$ `0`
        
- **Block-Size Shortcut:** With $32 - 26 = 6$ host bits, the 4th-octet block size is $2^6 = 64$ (subnet multiples `0, 64, 128, 192`). Since `20` falls in `0–63`, the subnet ID is **`200.1.2.0/26`** (broadcast `200.1.2.63`, usable hosts `.1`–`.62`).
    
- **Forwarding Lookup:** The router matches `200.1.2.0/26` against its routing table (using longest prefix match if multiple routes overlap) and forwards the packet out the corresponding interface or next hop.