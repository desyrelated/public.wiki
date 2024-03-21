```sql  
CREATE OR REPLACE FUNCTION return_data_part_overlap(
  a_entry_id INT,
  a_first_epoch_second BIGINT,
  a_last_epoch_second BIGINT
) RETURNS TABLE (
  file_id INT,
  first_epoch_second BIGINT,
  last_epoch_second BIGINT
) AS $$
BEGIN
  RETURN QUERY SELECT file_id, first_epoch_second, last_epoch_second
    FROM data_part
    WHERE 
      (entry_id = a_entry_id) AND
      (last_epoch_second > a_first_epoch_second) AND
      (first_epoch_second < a_last_epoch_second)
    LIMIT 1;
END;
$$ LANGUAGE plpgsql;
```  