WITH hr AS (
  SELECT trim(EMPLID) AS emplid, trim(SUPERVISOR_ID) AS supervisor_id
  FROM edl_raw.dw_hrprd_historical.ps_m_if_pers_vw_dly
  QUALIFY ROW_NUMBER() OVER (PARTITION BY trim(EMPLID) ORDER BY EffectiveFromDate DESC) = 1
)
SELECT count(DISTINCT ce.Claim_Examiner_Code) AS examiners_2_levels_down
FROM hr lvl1
JOIN hr lvl2 ON lvl2.supervisor_id = lvl1.emplid
JOIN sttst6_edl.shadow_edw_dbo.dim_claim_examiner ce
  ON trim(ce.Claim_Examiner_Code) = lvl2.emplid
WHERE lvl1.supervisor_id = '302206' AND ce.Current_Row_Indicator = 'Y';
