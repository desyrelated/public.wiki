```sql
SELECT 
  entry.name as entry, data_type.name as type, 
  collector.name as collector, 
  collector_type.name as collector_type,
  entry.collect_address, 
  to_timestamp(entry.created_at) as created_at
FROM entry 
JOIN data_type ON data_type.id=entry.type_id 
JOIN collector ON collector.id=entry.collector_id
JOIN collector_type ON collector_type.id=collector.type_id
LIMIT 10 OFFSET 0;
```