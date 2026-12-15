SELECT table_name, column_name
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND column_name ILIKE '%legal_entity%'
  AND table_name ILIKE '%claim%'
ORDER BY table_name
