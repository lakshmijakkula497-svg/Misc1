SELECT External_Source_Code_Id,
       COUNT(*) AS all_rows,
       SUM(CASE WHEN Current_Row_Indicator = 'Y' THEN 1 ELSE 0 END) AS current_rows,
       COUNT(DISTINCT lower(Claim_Feature_Claim_Id)) AS distinct_features
FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_base
WHERE External_Source_Code_Id IN ('28','15','25')
GROUP BY External_Source_Code_Id
