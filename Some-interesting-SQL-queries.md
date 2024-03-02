## Get the list of all collectors  
```sql
SELECT 
  collector.name AS collector, 
  collector_type.name AS type, 
  host.name AS host 
FROM collector 
JOIN collector_type ON collector_type.id=collector.type_id
JOIN host ON host.id=collector.host_id;
```

## Get first 10 entries in our system   
```sql
SELECT 
  entry.name AS entry, data_type.name AS type, 
  collector.name AS collector, 
  collector_type.name AS collector_type,
  entry.collect_address, 
  to_timestamp(entry.created_at) AS created_at
FROM entry 
JOIN data_type ON data_type.id=entry.type_id 
JOIN collector ON collector.id=entry.collector_id
JOIN collector_type ON collector_type.id=collector.type_id
LIMIT 10 OFFSET 0;
```
  
## Get all entries with additional data
```sql
SELECT name, additional_data FROM entry WHERE additional_data IS NOT NULL;
```