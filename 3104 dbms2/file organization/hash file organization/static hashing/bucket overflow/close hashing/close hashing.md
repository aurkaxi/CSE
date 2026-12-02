---
aliases:
  - overflow chaining
---
when buckets are full, then a new data bucket is allocated for the same has result and is linked after the previous one. this mechanism is known as overflow chaining or close hashing.
for example: suppose r3 is a new address which needs to be inserted into the table, the hash function generates address as 100 for it. but this bucket is full to store the new data. in this case, a new bucket is inserted at the end of 110 buckets and is linked to it.
![[close hashing.png]]