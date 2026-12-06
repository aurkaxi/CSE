**Subnetting** is the process of dividing a larger IP network block into smaller logical sub-networks (**subnets**) by borrowing host bits from the host portion of an IP address to extend the network prefix (using a subnet mask or CIDR `/prefix` notation).

### Why Subnetting Is Used in IP

- **IP Address Conservation:** Reduces wasted IP addresses by sizing subnets closer to actual host counts (especially with **VLSM**).
    
- **Smaller Broadcast Domains:** Isolates broadcast and ARP traffic within each subnet, reducing unnecessary processing and bandwidth waste across the network.
    
- **Improved Security & Access Control:** Creates clear traffic boundaries between departments, VLANs, or security zones where firewalls and ACLs can filter packets.
    
- **Better Performance & Traffic Management:** Keeps local traffic inside its subnet instead of traversing core routers, improving network efficiency and isolation.
    
- **Hierarchical Routing & Summarization:** Lets routers group subnets into a single summary route (**route aggregation**), shrinking routing tables and simplifying troubleshooting.