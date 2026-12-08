SELECT table_name, column_name
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND lower(column_name) RLIKE lower(:keywords)
ORDER BY table_name, column_name
