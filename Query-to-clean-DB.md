## DROP triggers and functions  
  
```sql  
DROP TRIGGER IF EXISTS trigger_check_row_count_during_deletion_from_collector_type ON collector_type;
DROP FUNCTION IF EXISTS check_row_count_in_delete();
DROP FUNCTION IF EXISTS check_row_count_in_insert();
```  
  
  
## DROP tables  

```sql
DROP TABLE data_part;
DROP TABLE data_file;
DROP TABLE entry;
DROP TABLE collector;
DROP TABLE host;
DROP TABLE collector_type;
DROP TABLE data_type;
```