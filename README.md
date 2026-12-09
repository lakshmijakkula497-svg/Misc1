WITH hr_all AS (
  SELECT trim(EMPLID) AS emplid, FIRST_NAME, LAST_NAME, M_DEPARTMENT,
         M_EMPL_ACTIVE_IND, trim(SUPERVISOR_ID) AS supervisor_id,
         1 AS src_priority, CAST(NULL AS TIMESTAMP) AS eff_dt
  FROM edl_raw.dw_hrprd_dbo.ps_m_if_pers_vw_dly
  UNION ALL
  SELECT trim(EMPLID), FIRST_NAME, LAST_NAME, M_DEPARTMENT,
         M_EMPL_ACTIVE_IND, trim(SUPERVISOR_ID),
         2, EffectiveFromDate
  FROM edl_raw.dw_hrprd_historical.ps_m_if_pers_vw_dly
  WHERE coalesce(SoftDeleteFlag, false) = false
),
hr AS (
  SELECT * FROM hr_all
  QUALIFY ROW_NUMBER() OVER (PARTITION BY emplid
                             ORDER BY src_priority, eff_dt DESC) = 1
)
SELECT ce.Claim_Examiner_Id,
       trim(ce.Claim_Examiner_Code)                      AS CE_Person_Code,
       coalesce(concat_ws(' ', e.FIRST_NAME, e.LAST_NAME),
                ce.Claim_Examiner_Code)                  AS Claim_Examiner_Name,
       e.M_DEPARTMENT                                    AS Claim_Examiner_Department,
       e.M_EMPL_ACTIVE_IND                               AS Claim_Examiner_Is_Active,
       concat_ws(' ', m.FIRST_NAME, m.LAST_NAME)         AS Manager_Name,
       ce.Supervisor_Name,
       ce.Claim_Handling_Location_Name
FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner ce
LEFT JOIN hr e ON e.emplid = trim(ce.Claim_Examiner_Code)
LEFT JOIN hr m ON m.emplid = e.supervisor_id
WHERE ce.Current_Row_Indicator = 'Y'



SELECT count(*) AS rows, count(DISTINCT Claim_Examiner_Id) AS examiners,
       count(Claim_Examiner_Department) AS with_dept
FROM ( <paste query above> )
