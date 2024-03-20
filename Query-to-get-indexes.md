```sql
SELECT data_part.id FROM data_part 
JOIN entry ON entry.id=data_part.entry_id 
WHERE entry.name='BEAM_CURRENT_MAX_NA' 
  AND data_part.last_epoch_second>=(EXTRACT(EPOCH FROM NOW()-INTERVAL '3 day')::BIGINT) 
  AND data_part.first_epoch_second <= (EXTRACT(EPOCH FROM NOW()-INTERVAL '2 day')::BIGINT);
```