---
aliases:
  - linear probing
---
when a hash function generates an address at which data is already stored, the next free bucket is allocated to it. this mechanism is called open hashing. 
for example: suppose r3 is a new address which needs to be inserted, the hash function generates address as 110 for r3. but the generated address is already full. so the system searches next available data bucket, 113 and assignes r3 to it. 
![[open hashing.png]]