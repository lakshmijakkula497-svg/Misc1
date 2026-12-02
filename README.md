WITH feat AS (
  SELECT Claim_Feature_Claim_Id, Claim_Folder_Claim_Id, External_Source_Code_Id,
         Claim_Exposure_Type_Id, COVC_Agreement_Version_Id
  FROM edl.edw_dbo.dim_claim_feature_base WHERE Current_Row_Indicator = 'Y'
),
fld AS (
  SELECT Claim_Folder_Id, TRIM(Claim_Folder_Number_Text) AS Claim_Number, Date_Of_Loss,
         Loss_Location_Legacy_State_Code, Claim_Folder_Description_Text,
         Claim_Type_Id, Claim_Cause_Of_Loss_Id
  FROM edl.edw_dbo.dim_claim_folder_base WHERE Current_Row_Indicator = 'Y'
),
evt AS (
  SELECT cfe.Claim_Folder_Claim_Id, MAX(e.Event_Name) AS Event_Name
  FROM edl.edw_dbo.dim_claim_folder_event cfe
  JOIN edl.edw_dbo.dim_event e ON cfe.Event_Id = e.Event_Id
  WHERE cfe.Current_Row_Indicator = 'Y'
  GROUP BY cfe.Claim_Folder_Claim_Id
)
SELECT
  feat.Claim_Feature_Claim_Id,
  fld.Claim_Number,
  CAST(fld.Date_Of_Loss AS DATE)                        AS Accident_Date,
  fld.Loss_Location_Legacy_State_Code                   AS Claim_Accident_State,
  regexp_replace(fld.Claim_Folder_Description_Text, '[\\r\\n]+', ' ') AS Loss_Description,
  CASE WHEN RIGHT(fld.Claim_Number, 3) = 'D01' THEN 'Yes' ELSE 'No' END AS Policy_Rewrite,
  src.External_Source_Name                              AS Source_System,
  ct.Claim_Type_Name                                    AS Claim_Type,
  col.Claim_Cause_Of_Loss_Description_Text              AS Cause_Of_Loss_Description,
  ex.Claim_Exposure_Type_Name                           AS Exposure_Code,
  COALESCE(evt.Event_Name, 'Non-Cat')                   AS Conformed_Cat_Event_Name,
  cov.Legacy_Coverage_Code                              AS Coverage_Code,
  cov.Legacy_Coverage_Description_Text                  AS Coverage_Description_Text,
  cov.Legacy_Class_Code                                 AS Class_Code,
  cov.Legacy_Class_Description_Text                     AS Class_Description
FROM feat
LEFT JOIN fld ON feat.Claim_Folder_Claim_Id = fld.Claim_Folder_Id
LEFT JOIN edl.edw_dbo.dim_external_source src     ON feat.External_Source_Code_Id = src.External_Source_Code_Id
LEFT JOIN edl.edw_dbo.dim_claim_type ct           ON fld.Claim_Type_Id = ct.Claim_Type_Id
LEFT JOIN edl.edw_dbo.dim_claim_cause_of_loss col ON fld.Claim_Cause_Of_Loss_Id = col.Claim_Cause_Of_Loss_Id
LEFT JOIN edl.edw_dbo.dim_claim_exposure_type ex  ON feat.Claim_Exposure_Type_Id = ex.Claim_Exposure_Type_Id
LEFT JOIN evt ON fld.Claim_Folder_Id = evt.Claim_Folder_Claim_Id
LEFT JOIN edl.edw_dbo.dim_coverage_component_base cov
       ON feat.COVC_Agreement_Version_Id = cov.COVC_Agreement_Version_Id AND cov.Current_Row_Indicator = 'Y'
LIMIT 20;






SELECT COUNT(*) AS total_rows, COUNT(DISTINCT feat.Claim_Feature_Claim_Id) AS features
FROM feat
LEFT JOIN fld ON feat.Claim_Folder_Claim_Id = fld.Claim_Folder_Id
LEFT JOIN edl.edw_dbo.dim_external_source src     ON feat.External_Source_Code_Id = src.External_Source_Code_Id
LEFT JOIN edl.edw_dbo.dim_claim_type ct           ON fld.Claim_Type_Id = ct.Claim_Type_Id
LEFT JOIN edl.edw_dbo.dim_claim_cause_of_loss col ON fld.Claim_Cause_Of_Loss_Id = col.Claim_Cause_Of_Loss_Id
LEFT JOIN edl.edw_dbo.dim_claim_exposure_type ex  ON feat.Claim_Exposure_Type_Id = ex.Claim_Exposure_Type_Id
LEFT JOIN evt ON fld.Claim_Folder_Id = evt.Claim_Folder_Claim_Id
LEFT JOIN edl.edw_dbo.dim_coverage_component_base cov
       ON feat.COVC_Agreement_Version_Id = cov.COVC_Agreement_Version_Id AND cov.Current_Row_Indicator = 'Y';
