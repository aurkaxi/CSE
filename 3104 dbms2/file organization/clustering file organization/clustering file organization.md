in clustering file organization, related records from different tables are physically stored together in the same disk block based on a common attribute (like a foreign key). 
this improves performance for frequent join operations. it is commonly used when multiple tables are accessed together in queries. cluster records by relationship, not by table. 
unlike traditional file organization where each table is stored separately, clustering stores related tuples together in one block.
