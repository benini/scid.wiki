### Filter bar

### Filter by current position

#### _Performance_
To improve the speed of searches, particularly for current position searches, compacting the database is recommended.  
Games are treated as immutable data to ensure reliability and prevent data loss in case of errors.  
They are not overwritten, instead a new version is added to the database.  
[[Compacting the database|Manage-databases#compacting-databases]] reduce the amount of unused space, resulting in faster searches.
