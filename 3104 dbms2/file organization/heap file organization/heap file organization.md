## heap file organization
1. this is the simplest form of file organization
2. here records are inserted at the end of the file as and when they are inserted
3. there is no sorting or ordering of the records
4. once the data block is full, the next record is stored in the new block
5. this new block need not be the very next block. 
6. this method can select any block in the memory to store the new records. 
7. it is similar to pile file in the sequential method, but here data blocks are not selected sequentially. 
8. they can be any data blocks in the memory
9. it is the responsibility of the dbms to store the records and manage them
![[heap file organization.png]]