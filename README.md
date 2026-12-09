WITH hr_all AS (
  SELECT trim(EMPLID) AS emplid, FIRST_NAME, PREF_FIRST_NAME, LAST_NAME, M_DEPARTMENT,
         M_EMPL_ACTIVE_IND, trim(SUPERVISOR_ID) AS supervisor_id,
         1 AS src_priority, CAST(NULL AS TIMESTAMP) AS eff_dt
  FROM edl_raw.dw_hrprd_dbo.ps_m_if_pers_vw_dly
  UNION ALL
  SELECT trim(EMPLID), FIRST_NAME, PREF_FIRST_NAME, LAST_NAME, M_DEPARTMENT,
         M_EMPL_ACTIVE_IND, trim(SUPERVISOR_ID), 2, EffectiveFromDate
  FROM edl_raw.dw_hrprd_historical.ps_m_if_pers_vw_dly
  WHERE coalesce(SoftDeleteFlag, false) = false
),
hr AS (
  SELECT * FROM hr_all
  QUALIFY ROW_NUMBER() OVER (PARTITION BY emplid ORDER BY src_priority, eff_dt DESC) = 1
),
ce AS (
  SELECT trim(Claim_Examiner_Id) AS Claim_Examiner_Id, trim(Claim_Examiner_Code) AS code,
         Supervisor_Name, Claim_Handling_Location_Name
  FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
  WHERE Current_Row_Indicator = 'Y'
),
all_ids AS (
  SELECT Claim_Examiner_Id, code FROM ce
  UNION
  SELECT trim(Primary_Claim_Examiner_Id), trim(Primary_Claim_Examiner_Id)
  FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_primary_examiner_history
  WHERE Current_Row_Indicator = 'Y'
    AND Primary_Claim_Examiner_Id IS NOT NULL
    AND trim(Primary_Claim_Examiner_Id) NOT IN (SELECT Claim_Examiner_Id FROM ce)
)
SELECT a.Claim_Examiner_Id,
       a.code AS CE_Person_Code,
       coalesce(concat_ws(' ', coalesce(nullif(trim(e.PREF_FIRST_NAME), ''), e.FIRST_NAME), e.LAST_NAME),
                a.code) AS Claim_Examiner_Name,
       e.M_DEPARTMENT        AS Claim_Examiner_Department,
       e.M_EMPL_ACTIVE_IND   AS Claim_Examiner_Is_Active,
       concat_ws(' ', coalesce(nullif(trim(m.PREF_FIRST_NAME), ''), m.FIRST_NAME), m.LAST_NAME) AS Manager_Name,
       c.Supervisor_Name,
       c.Claim_Handling_Location_Name
FROM all_ids a
LEFT JOIN ce c ON c.Claim_Examiner_Id = a.Claim_Examiner_Id
LEFT JOIN hr e ON e.emplid = a.code
LEFT JOIN hr m ON m.emplid = e.supervisor_id
QUALIFY ROW_NUMBER() OVER (PARTITION BY a.Claim_Examiner_Id ORDER BY c.Claim_Examiner_Id NULLS LAST) = 1



ex AS (
  SELECT DISTINCT trim(Claim_Examiner_Code) AS code
  FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
  WHERE Current_Row_Indicator = 'Y'
  UNION
  SELECT DISTINCT trim(Primary_Claim_Examiner_Id)
  FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_primary_examiner_history
  WHERE Current_Row_Indicator = 'Y' AND Primary_Claim_Examiner_Id IS NOT NULL
),



SELECT count(*) AS rows, count(DISTINCT Claim_Examiner_Id) AS ids FROM ( <query> ) t
