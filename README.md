SELECT COUNT(*) AS features,
       SUM(CASE WHEN n > 1 THEN 1 ELSE 0 END) AS multi_entity_features
FROM (
  SELECT Claim_Feature_Claim_Id, COUNT(DISTINCT Internal_Legal_Entity_Id) AS n
  FROM sttst6_edl.shadow_edw_dbo.fact_claim_feature_reserve_log
  GROUP BY 1
) t


SELECT table_name, column_name
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND (column_name ILIKE '%company%' OR column_name ILIKE '%entity%' OR column_name ILIKE '%insurer%')
ORDER BY table_name
