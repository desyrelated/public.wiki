## 1. data_type  
  
```sql
CREATE TABLE data_type (
  id INT PRIMARY KEY,
  name TEXT UNIQUE NOT NULL,
  handler TEXT NOT NULL
);
```