SELECT COUNT(DISTINCT table_name) AS tables, COUNT(*) AS columns
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND data_type = 'STRING'
  AND table_name LIKE 'dim%'
  AND table_name NOT LIKE '%base%'
  AND table_name NOT LIKE '%history%'
  AND table_name NOT LIKE '%log%'
