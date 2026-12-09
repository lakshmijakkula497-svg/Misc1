SELECT table_name, column_name
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND lower(column_name) IN ('claim_folder_status_name','claim_feature_status_name',
       'legacy_type_of_loss_code','legacy_coverage_description_text',
       'legacy_class_description_text','legacy_subline_description_text',
       'legacy_annual_statement_line_description_text','division_name',
       'legacy_catastrophe_code','oracle_product_code')
ORDER BY 2, 1;
