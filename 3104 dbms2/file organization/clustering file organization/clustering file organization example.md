lets consider two related tables:

student table:

| rollNo | Name  | Dept |
| ------ | ----- | ---- |
| 101    | alice | cse  |
| 102    | bob   | eee  |
marks table:

| rollNo | Subject | Marks |
| ------ | ------- | ----- |
| 101    | DBMS    | 85    |
| 101    | OS      | 7     |
| 102    | DBMS    | 90    |
traditional (non-clustering): student and marks are stored in separate files. for each join query, dbms must read blocks from both files. 

clustering: related records (e.g., student with rollNo 101 and their marks) are stored together in the same disk block. 
block 1:
	student:  
		101 | alice | cse
	marks:
		101 | DBMS | 85
		101 | OS | 78
block 2:
	student:
		102 | Bob | eee
	marks:
		102 | dbms | 90
