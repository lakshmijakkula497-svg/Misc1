SELECT r.column_name AS rock_column,
       e.table_name  AS edw_table,
       e.column_name AS edw_column
FROM sandbox_bain_project_m.information_schema.columns r
LEFT JOIN edl.information_schema.columns e
  ON e.table_schema = 'edw_dbo'
 AND lower(replace(e.column_name, '_', '')) = lower(replace(r.column_name, '_', ''))
WHERE r.table_schema = 'claims'
  AND r.table_name   = 'rock'
ORDER BY r.column_name, e.table_name;
