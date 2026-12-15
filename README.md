SELECT s.External_Source_Name, COUNT(*) AS features
FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_base f
JOIN sttst6_edl.shadow_edw_dbo.dim_external_source s
  ON s.External_Source_Code_Id = f.External_Source_Code_Id
WHERE f.Current_Row_Indicator = 'Y'
GROUP BY 1
ORDER BY features DESC
