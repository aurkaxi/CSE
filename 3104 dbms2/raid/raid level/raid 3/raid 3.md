raid 3 divides data into bytes and distributes them across multiple data disks. each byte of data is written to a different disk in a round robin fashion. 
striping at the byte level allows for parallel access to data and enhances performance for large, sequential data transfers.
uses dedicated parity disk to store parity information
the parity disk holds the xor value of the corresponding bytes on the data disks
parity information enables the recovery of los or corrupted data in case of disk failure. it performs well ofr applications with large, sequential data transfers, such as video editing or streaming.