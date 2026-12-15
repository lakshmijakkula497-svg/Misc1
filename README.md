SELECT ss.Claim_Feature_Substatus_Code, ss.Claim_Feature_Substatus_Name,
       COUNT(*) AS features
FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_status_history h
LEFT JOIN sttst6_edl.shadow_edw_dbo.dim_claim_feature_substatus ss
  ON ss.Claim_Feature_Substatus_Id = h.Claim_Feature_Substatus_Id
 AND ss.Current_Row_Indicator = 'Y'
WHERE h.Current_Row_Indicator = 'Y'
GROUP BY 1, 2
ORDER BY features DESC





LEFT JOIN
  (SELECT h.Claim_Feature_Claim_Id,
          MAX(CASE WHEN ss.Claim_Feature_Substatus_Code = 'V' THEN 'Y' ELSE 'N' END) AS Feature_Void_Flag
   FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_status_history h
   JOIN sttst6_edl.shadow_edw_dbo.dim_claim_feature_substatus ss
     ON ss.Claim_Feature_Substatus_Id = h.Claim_Feature_Substatus_Id
    AND ss.Current_Row_Indicator = 'Y'
   WHERE h.Current_Row_Indicator = 'Y'
   GROUP BY h.Claim_Feature_Claim_Id) fst
  ON fst.Claim_Feature_Claim_Id = fe.Claim_Feature_Claim_Id
