SELECT
  table_name,
  concat_ws(', ',
    transform(
      array_sort(collect_list(struct(ordinal_position, column_name))),
      x -> x.column_name
    )
  ) AS columns
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND (table_name RLIKE 'examiner|producer|underwriter|employee|hierarchy|division'
       OR lower(column_name) RLIKE 'examiner|manager|producer|underwriter|uw_')
GROUP BY table_name
ORDER BY table_name
