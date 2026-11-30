SELECT table_name, column_name, data_type
FROM edl.information_schema.columns
WHERE table_schema = 'edw_dbo'
  AND ( table_name IN ('dim_claim_folder_base', 'dim_claim_feature_base',
                       'dim_claim_folder_status_hist', 'dim_claim_feature_status_history',
                       'dim_claim_folder_litigation', 'dim_coverage_component_base',
                       'dim_claim_feature_status', 'dim_claim_folder_status')
        OR table_name LIKE '%examiner%'
        OR table_name LIKE '%contribut%'
        OR table_name LIKE '%loss_type%'
        OR table_name LIKE '%companion%' )
ORDER BY table_name, ordinal_position;
