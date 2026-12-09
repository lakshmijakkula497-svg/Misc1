SELECT ManagerLevel, count(*) FROM (<query>) GROUP BY 1 ORDER BY 1;
SELECT * FROM (<query>) WHERE ManagerName IN ('Tom Gayner', 'Simon Wilson') LIMIT 50;


WITH hr AS (
  SELECT trim(EMPLID) AS emplid,
         concat_ws(' ', coalesce(nullif(trim(PREF_FIRST_NAME), ''), FIRST_NAME), LAST_NAME) AS name,
         M_EMPL_ACTIVE_IND AS status,
         trim(SUPERVISOR_ID) AS supervisor_id
  FROM edl_raw.dw_hrprd_historical.ps_m_if_pers_vw_dly
  WHERE coalesce(SoftDeleteFlag, false) = false
  QUALIFY ROW_NUMBER() OVER (PARTITION BY trim(EMPLID) ORDER BY EffectiveFromDate DESC) = 1
),
ex AS (
  SELECT DISTINCT trim(Claim_Examiner_Code) AS code
  FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
  WHERE Current_Row_Indicator = 'Y'
),
chain AS (
  SELECT ex.code, h0.name AS emp_name, h0.status,
         filter(array(h0.supervisor_id, h1.supervisor_id, h2.supervisor_id, h3.supervisor_id,
                      h4.supervisor_id, h5.supervisor_id, h6.supervisor_id, h7.supervisor_id,
                      h8.supervisor_id, h9.supervisor_id, h10.supervisor_id, h11.supervisor_id),
                x -> x IS NOT NULL AND x <> '') AS mgrs
  FROM ex
  JOIN hr h0  ON h0.emplid  = ex.code
  LEFT JOIN hr h1  ON h1.emplid  = h0.supervisor_id
  LEFT JOIN hr h2  ON h2.emplid  = h1.supervisor_id
  LEFT JOIN hr h3  ON h3.emplid  = h2.supervisor_id
  LEFT JOIN hr h4  ON h4.emplid  = h3.supervisor_id
  LEFT JOIN hr h5  ON h5.emplid  = h4.supervisor_id
  LEFT JOIN hr h6  ON h6.emplid  = h5.supervisor_id
  LEFT JOIN hr h7  ON h7.emplid  = h6.supervisor_id
  LEFT JOIN hr h8  ON h8.emplid  = h7.supervisor_id
  LEFT JOIN hr h9  ON h9.emplid  = h8.supervisor_id
  LEFT JOIN hr h10 ON h10.emplid = h9.supervisor_id
  LEFT JOIN hr h11 ON h11.emplid = h10.supervisor_id
)
SELECT DISTINCT
       c.code     AS Emplid,
       c.emp_name AS Employee_name,
       c.status   AS Employee_Status,
       concat('manager', 15 - (size(c.mgrs) - 1 - p.pos), '_name') AS ManagerLevel,
       m.name     AS ManagerName
FROM chain c
LATERAL VIEW posexplode(c.mgrs) p AS pos, mgr_id
JOIN hr m ON m.emplid = p.mgr_id
