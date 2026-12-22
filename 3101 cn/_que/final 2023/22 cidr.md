22. Given the CIDR representation `20.10.30.35 / 27`. Find the range of IP Addresses in the CIDR block.


The CIDR block 20.10.30.35/27 covers 20.10.30.32 to 20.10.30.63.

**Working**

- A /27 mask is 255.255.255.224. That leaves 5 host bits, so each block holds 2⁵ = 32 addresses.
- The block size in the last octet is 32, so the blocks start at 0, 32, 64 and so on.
- 35 falls in the block starting at 32, because 32 ≤ 35 < 64.

**Result**

- Network address: 20.10.30.32
- First usable host: 20.10.30.33
- Last usable host: 20.10.30.62
- Broadcast address: 20.10.30.63
- Total addresses: 32
- Usable hosts: 30

The address 20.10.30.35 is a host inside this block. It is not the network address.