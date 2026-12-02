popular raid level that provides both data striping and parity information across multiple disks. 
divides data into blocks and distributes them across multiple data disks. each block of data, along with parity information, is written to a different disk in a round robin fashion.
raid 5 uses distributed parity across all the disks in the array.
parity information is calculated and distributed across the disks to provide fault tolerance and data recovery capabilities.
can tolerate the failure of a single disk in the array without losing data. the usable capacity of the array is (n-1) where n is the total number of disks in the array.