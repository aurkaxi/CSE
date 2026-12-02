data dictionary is a collection of information about the data stored in a database. it contains metadata, meaning "data about data."
the data dictionary is usually maintained by the dbms. it helps dbms understand the structure of the database.

information about relations
- the data dictionary stores information about tables (relations) in the database
- example: a data has relation/table named `student`

names of relations
- in stores the names of all talbes in the database
- example: `student`, `course`, `teacher`

names and types of attributes of each relation
- it stores the column names and their data types for each table
- example
	- `stuedent_id` -> `integer`
	- `name` -> `varchar(50)`
	- `age` -> `integer`
	- `department` -> `varchar(30)`

Names and definitions of views
  - It stores the names and definitions of views created in the database.
  - Example: A view named CSE_STUDENTS may be defined as:
    - `SELECT * FROM STUDENT WHERE Department = 'CSE';`
  - The data dictionary records that this view exists and what query defines it.

Integrity constraints
  - It stores the rules that database data must follow.
  - Example:
    - `Student_ID` → Primary Key
    - `Age` → `CHECK (Age > 0)`
    - `Department` → Foreign Key referencing another table.

User and accounting information, including passwords
  - It stores information about database users and their privileges.
  - Example:
    - User: `Rahim`
    - Privilege: `SELECT on STUDENT`
  - Password information is managed by the DBMS in its system/security catalog.

Statistical and descriptive data
- It stores information that describes the size and characteristics of tables.
- Example: The `STUDENT` table contains 5,000 tuples (rows).

Number of tuples in each relation
- It stores the number of records/rows in each table.
- Example:
	- `STUDENT` → 5,000 tuples
	- `COURSE` → 100 tuples
- This information can help the DBMS choose an efficient query execution plan.

Physical file organization information
- It stores information about how the table's records are physically organized in storage.
- Example: The `STUDENT` records may be stored using:
	- Sequential organization
	- Hash organization
	- Indexed organization

How relation is stored (sequential/hash/...)
- It records the physical storage method used for a relation.
- Example:
	- `STUDENT` → Sequential organization
	- `EMPLOYEE` → Hash organization

Physical location of relation
- It stores information about where the table's physical data is located on storage.
- Example: The DBMS may know that the `STUDENT` table is stored in a particular database file.

Operating system file name
- The data dictionary may store the file name used by the operating system for the relation.
- Example:
	- Relation: `STUDENT`
	- Physical file: `student.dat`

Disk addresses of blocks containing records
- It may store information about the disk blocks where the table's records are located.
- Example:
	- `STUDENT` records → Blocks 120, 121, 122, 123.

Information about indices
- The data dictionary stores information about indexes created on tables.
- Example:
	- Table: `STUDENT`
	- Index: `idx_student_id`
	- Indexed column: `Student_ID`