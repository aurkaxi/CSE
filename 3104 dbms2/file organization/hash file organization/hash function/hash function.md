### hash function
this hash function can also be simple mathematical function like mod, sin, cos, exponential etc. 
imagine we have hash function as $mod(5)$ to determine the address of the data block. so what happens to the above case?
it applies $mod(5)$ on primary keys and generates 3,3,1,4, and 2 respectively and the records are stored in those data block addresses. 
![[hash function.png]]
if bucket(s) is/are full, then overflow buckets can be used to store more records. hash function has to be chosen with extra care to avoid uneven distribution. that is, a bad hash function may assign more records to few buckets and less to to others. the attribute(s) that is frequently used for data manipulation can be chosen as the input for the hash function. 
same hash function that was used to store the records has to be used for deletion, modification or selection of records.