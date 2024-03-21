```sql  
CREATE OR REPLACE FUNCTION insert_or_return_overlapped_data_part(
  a_entry_id INT,
  a_file_id INT,
  a_first_ev_num BIGINT,
  a_last_ev_num BIGINT,
  a_first_epoch_second BIGINT,
  a_last_epoch_second BIGINT
) RETURNS TABLE (
  file_id INT,
  first_epoch_second BIGINT,
  last_epoch_second BIGINT
) AS $$
BEGIN
  RETURN QUERY SELECT dp.file_id, dp.first_epoch_second, dp.last_epoch_second
    FROM data_part dp
    WHERE 
      dp.entry_id = a_entry_id AND
      dp.last_epoch_second > a_first_epoch_second AND
      dp.first_epoch_second < a_last_epoch_second
    LIMIT 1;
  
  IF NOT FOUND THEN
    INSERT INTO data_part(entry_id, file_id, first_event_number, last_event_number, first_epoch_second, last_epoch_second) 
    VALUES(a_entry_id, a_file_id, a_first_ev_num, a_last_ev_num, a_first_epoch_second, a_last_epoch_second)
    RETURNING file_id, first_epoch_second, last_epoch_second;
  END IF;
END;
$$ LANGUAGE plpgsql;
```  