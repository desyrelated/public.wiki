## Possible/interesting queries  
  
#### let's first find all DAQ entries being collected by our system more than once  
```sql  
WITH duplicate_entries AS (
  SELECT collect_address, COUNT(*) AS duplicates_count,
    ARRAY_AGG(name || '(' || is_active::TEXT || ', ' || TO_TIMESTAMP(created_at)::TEXT || ')' 
      ORDER BY created_at) AS duplicate_names
  FROM data.entry
  WHERE collect_address IS NOT NULL
  GROUP BY collect_address
  HAVING COUNT(*) > 1
)
SELECT 
  collect_address, 
  duplicates_count,
  duplicate_names[1] AS duplicate1,
  duplicate_names[2] AS duplicate2,
  duplicate_names[3] AS duplicate3
FROM duplicate_entries
ORDER BY duplicates_count DESC;
```  
```sql  
WITH duplicate_entries AS (
  SELECT collect_address, COUNT(*) AS duplicates_count,
    ARRAY_AGG(name || '(' || is_active::TEXT || ', ' || TO_TIMESTAMP(created_at)::TEXT || ')' 
      ORDER BY created_at) AS duplicate_names
  FROM data.entry
  WHERE collect_address IS NOT NULL
  GROUP BY collect_address
  HAVING COUNT(*) > 1
)
SELECT count(*)
FROM duplicate_entries;
```
  
#### find entry using other names (keys)  
```sql  
SELECT entry.* 
FROM entry 
JOIN index_entry ON index_entry.entry_id=entry.id 
WHERE index_entry.index_txt='Address of GUN Coupler PMT';
``` 
  
#### Check if doocs address is being collected  
```sql  
SELECT name, is_active FROM entry WHERE collect_address='PITZ.WATER/WCS/TDS/SETPOINT';
```  
or 
```sql  
SELECT name, is_active FROM entry WHERE collect_address ILIKE 'PITZ.%/WCS/tds/SeT%';
```  
  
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
```sql  
SELECT 
  data_part.id,
  TO_TIMESTAMP(data_part.first_epoch_second) AS start,
  TO_TIMESTAMP(data_part.last_epoch_second) AS end,
  data_file.path
FROM data_part
JOIN data_file ON data_file.id=data_part.file_id 
JOIN entry ON entry.id=data_part.entry_id
WHERE 
  entry.name='RF2__WG2_GUN__VREFL_PHASE_20141218' AND 
  (data_part.last_epoch_second>=1739660401) AND (data_part.first_epoch_second<=1739746799);
```  
or use predefined function in db level  
```sql  
SELECT * FROM fetch_data('RF2__WG2_GUN__VREFL_PHASE_20141218', 1739660401, 1739746799);
``` 
```sql  
SELECT * FROM fetch_data('RF2__WG2_GUN__VREFL_PHASE_20141218', 1739660401);  -- this will get data up to query time
``` 
```sql  
SELECT * FROM fetch_data('RF2__WG2_GUN__VREFL_PHASE_20141218');  -- this will get data starting from 2025 Jan 01 to query time
```  
  
#### Get indexed data
```sql  
SELECT
    (get_byte(any_data.any_data, 3) << 24) +
    (get_byte(any_data.any_data, 2) << 16) +
    (get_byte(any_data.any_data, 1) << 8) +
    (get_byte(any_data.any_data, 0)) AS int_value,
	TO_TIMESTAMP(any_data.created_at) as created,
	any_data.data_proto
FROM any_data
JOIN index_any ON index_any.any_data_id=any_data.id 
WHERE index_any.index_txt ilike 'testi%';
```  