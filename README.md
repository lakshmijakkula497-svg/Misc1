SELECT 'reserve' AS src, count(*) AS rows
FROM sttst6_edl.shadow_edw_dbo.fact_claim_feature_reserve_log r
JOIN sttst6_edl.shadow_edw_dbo.dim_claim_feature_base fb
  ON fb.Claim_Feature_Claim_Id = r.Claim_Feature_Claim_Id
WHERE fb.Claim_Folder_Claim_Id = '000-10-051895||15'
UNION ALL
SELECT 'payment', count(*)
FROM sttst6_edl.shadow_edw_dbo.fact_claim_feature_payment_log p
JOIN sttst6_edl.shadow_edw_dbo.dim_claim_feature_base fb
  ON fb.Claim_Feature_Claim_Id = p.Claim_Feature_Claim_Id
WHERE fb.Claim_Folder_Claim_Id = '000-10-051895||15';
