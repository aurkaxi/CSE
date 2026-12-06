5. what is nat?


**NAT (Network Address Translation)** is a router function that translates private IP addresses and ports into public IP addresses and ports, allowing multiple devices on a private network to share one or more public IPv4 addresses.

Example:

```
Private host: 192.168.1.10:50000
        |
        | NAT translation
        v
Public address: 203.0.113.5:40001
        |
        v
Internet server
```

NAT conserves public IPv4 addresses, hides internal addressing, and provides a basic boundary between a private LAN and the Internet. It maintains a translation table so return traffic can be mapped back to the correct internal host.