WITH rock_void AS (
  SELECT Claim_Feature_Key, Claim_Number, Claim_Status, Claim_Status_Conformed,
         Claim_Feature_Status, Claim_Feature_Calculated_Status
  FROM sandbox_rock_prod.rock.rock
  WHERE Source_System = 'PRIMIS'
    AND ( Claim_Status_Conformed = 'VOID'
          OR UPPER(Claim_Feature_Status) IN ('V','VOID')
          OR UPPER(Claim_Status) IN ('V','VOID') )
),
ours AS (
  SELECT fe.Claim_Feature_Claim_Id,
         fss.Claim_Feature_Substatus_Code AS feat_code,
         css.Claim_Folder_Substatus_Code  AS claim_code
  FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_base fe
  LEFT JOIN sttst6_edl.shadow_edw_dbo.dim_claim_feature_status_history fh
    ON fh.Claim_Feature_Claim_Id = fe.Claim_Feature_Claim_Id AND fh.Current_Row_Indicator = 'Y'
  LEFT JOIN sttst6_edl.shadow_edw_dbo.dim_claim_feature_substatus fss
    ON fss.Claim_Feature_Substatus_Id = fh.Claim_Feature_Substatus_Id AND fss.Current_Row_Indicator = 'Y'
  LEFT JOIN sttst6_edl.shadow_edw_dbo.dim_claim_folder_status_history ch
    ON ch.Claim_Folder_Claim_Id = fe.Claim_Folder_Claim_Id AND ch.Current_Row_Indicator = 'Y'
  LEFT JOIN sttst6_edl.shadow_edw_dbo.dim_claim_folder_substatus css
    ON css.Claim_Folder_Substatus_Id = ch.Claim_Folder_Substatus_Id AND css.Current_Row_Indicator = 'Y'
  WHERE fe.Current_Row_Indicator = 'Y'
)
SELECT r.*, o.feat_code, o.claim_code
FROM rock_void r
LEFT JOIN ours o ON o.Claim_Feature_Claim_Id = r.Claim_Feature_Key
WHERE COALESCE(o.feat_code,'') <> 'V' AND COALESCE(o.claim_code,'') <> 'V'
LIMIT 200
