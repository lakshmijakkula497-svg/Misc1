SELECT table_name, COUNT(*) AS total_columns
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND table_name IN ('dim_claim_feature_base','dim_claim_folder_base',
                     'fact_claim_feature_payment_log','fact_claim_feature_reserve_log',
                     'dim_claim_examiner_sd','dim_commercial_agreement_base')
GROUP BY table_name
