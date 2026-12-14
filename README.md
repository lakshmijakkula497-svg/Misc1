SELECT COUNT(*)
FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_base
WHERE Current_Row_Indicator = 'Y'
