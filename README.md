WITH hr AS (
  SELECT trim(EMPLID) AS emplid, FIRST_NAME, PREF_FIRST_NAME, LAST_NAME,
         trim(SUPERVISOR_ID) AS supervisor_id
  FROM edl_raw.dw_hrprd_historical.ps_m_if_pers_vw_dly
  QUALIFY ROW_NUMBER() OVER (PARTITION BY trim(EMPLID) ORDER BY EffectiveFromDate DESC) = 1
)
SELECT s.emplid, s.FIRST_NAME, s.PREF_FIRST_NAME, s.LAST_NAME,
       count(r.emplid) AS direct_reports
FROM hr s
LEFT JOIN hr r ON r.supervisor_id = s.emplid
WHERE lower(s.LAST_NAME) = 'wilson'
  AND (lower(s.FIRST_NAME) LIKE 'sim%' OR lower(s.PREF_FIRST_NAME) LIKE 'sim%')
GROUP BY 1, 2, 3, 4;



SELECT ce.Claim_Examiner_Code, ce.Claim_Examiner_Name
FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner ce
JOIN edl_raw.dw_hrprd_historical.ps_m_if_pers_vw_dly h
  ON trim(h.EMPLID) = trim(ce.Claim_Examiner_Code)
WHERE trim(h.SUPERVISOR_ID) = '<Simon EMPLID>'
  AND ce.Current_Row_Indicator = 'Y';
