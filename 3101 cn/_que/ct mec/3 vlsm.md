3. an organization has the network 172.16.0.0/24 and requires subnets for
	1. lan 1: 60 hosts
	2. lan 2: 30 hosts
	3. lan 3: 14 hosts
	4. lan 4: 06 hosts

The organization has `172.16.0.0/24`, giving 256 total addresses (`172.16.0.0`–`172.16.0.255`). Each LAN needs enough addresses for its required hosts plus the network address and broadcast address.

| LAN   | Required hosts | Minimum addresses | Required host bits | Block Size 2^host bit | Chosen prefix<br>(32-host bit) | Subnet address    | Usable host range           | Broadcast      |
| ----- | -------------- | ----------------- | ------------------ | --------------------- | ------------------------------ | ----------------- | --------------------------- | -------------- |
| LAN 1 | 60             | 62                | 6                  | 64                    | `/26`                          | `172.16.0.0/26`   | `172.16.0.1–172.16.0.62`    | `172.16.0.63`  |
| LAN 2 | 30             | 32                | 5                  | 32                    | `/27`                          | `172.16.0.64/27`  | `172.16.0.65–172.16.0.94`   | `172.16.0.95`  |
| LAN 3 | 14             | 16                | 4                  | 16                    | `/28`                          | `172.16.0.96/28`  | `172.16.0.97–172.16.0.110`  | `172.16.0.111` |
| LAN 4 | 6              | 8                 | 3                  | 8                     | `/29`                          | `172.16.0.112/29` | `172.16.0.113–172.16.0.118` | `172.16.0.119` |
For example, LAN 1 needs 60 hosts, so it requires 26−2=622^6 - 2 = 6226−2=62 usable addresses; therefore a `/26` subnet is used. Subnetting divides an IP address into network/subnet and host portions.