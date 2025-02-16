## Possible/interesting queries  
  
#### number of all entries in the DAQ  
```sql  
SELECT COUNT(*) FROM entry;
```  
  
#### number of entries being actively collected  
```sql  
SELECT COUNT(*) FROM entry WHERE is_active=true;
```  

#### Just list entries  
```sql  
SELECT 
  entry.name AS entry,
  entry.is_active AS active,
  (CAST(data_type.id AS TEXT) || '(' || data_type.name || ')') AS dtype,
  collector.name AS collector,
  entry.collect_address AS doocsAdr,
  entry.additional_data AS extraData,
  COALESCE(TO_TIMESTAMP(entry.created_at)::TEXT, 'unknown') AS created,
  COALESCE(TO_TIMESTAMP(entry.expires_at)::TEXT, 'never') AS expiration
FROM entry
LEFT JOIN data_type ON data_type.id=entry.type_id
LEFT JOIN collector ON collector.id=entry.collector_id
LIMIT 20;
```  
  
#### get information on DAQ entry (doocs address etc.)
```sql  
SELECT 
  entry.name AS entry,
  entry.is_active AS active,
  (CAST(data_type.id AS TEXT) || '(' || data_type.name || ')') AS dtype,
  collector.name AS collector,
  entry.collect_address AS doocsAdr,
  entry.additional_data AS extraData,
  COALESCE(TO_TIMESTAMP(entry.created_at)::TEXT, 'unknown') AS created,
  COALESCE(TO_TIMESTAMP(entry.expires_at)::TEXT, 'never') AS expiration
FROM entry
LEFT JOIN data_type ON data_type.id=entry.type_id
LEFT JOIN collector ON collector.id=entry.collector_id
WHERE entry.name='TDS__SP_Q_20170512';
```  
  
#### get information on DAQ entries by pattern (doocs address etc.)
```sql  
SELECT 
  entry.name AS entry,
  entry.is_active AS active,
  (CAST(data_type.id AS TEXT) || '(' || data_type.name || ')') AS dtype,
  collector.name AS collector,
  entry.collect_address AS doocsAdr,
  entry.additional_data AS extraData,
  COALESCE(TO_TIMESTAMP(entry.created_at)::TEXT, 'unknown') AS created,
  COALESCE(TO_TIMESTAMP(entry.expires_at)::TEXT, 'never') AS expiration
FROM entry
LEFT JOIN data_type ON data_type.id=entry.type_id
LEFT JOIN collector ON collector.id=entry.collector_id
WHERE entry.name ILIKE 'TDS_%';
``` 
  
#### Check if doocs address is being collected  
```sql  
SELECT name, is_active FROM entry WHERE collect_address='PITZ.RF/LLRF.CONTROLLER/WG2.GUN/VREFL.PHASE';
```  
  
#### Get data files for ``'RF2__WG2_GUN__VREFL_PHASE_20141218'`` for `2025 Feb 16`  
epoch range for this is [1739660401 - 1739746799]