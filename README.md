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
         array_distinct(
           filter(array(h0.supervisor_id, h1.supervisor_id, h2.supervisor_id, h3.supervisor_id,
                        h4.supervisor_id, h5.supervisor_id, h6.supervisor_id, h7.supervisor_id,
                        h8.supervisor_id, h9.supervisor_id, h10.supervisor_id, h11.supervisor_id),
                  x -> x IS NOT NULL AND x <> '' AND x <> ex.code)
         ) AS mgrs
  FROM ex
  JOIN hr h0       ON h0.emplid  = ex.code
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
),
exploded AS (
  SELECT c.code, c.emp_name, c.status, size(c.mgrs) AS n, p.pos, p.mgr_id
  FROM chain c
  LATERAL VIEW posexplode(c.mgrs) p AS pos, mgr_id
),
final AS (
  SELECT DISTINCT
         e.code     AS Emplid,
         e.emp_name AS Employee_name,
         e.status   AS Employee_Status,
         concat('manager', 15 - (e.n - 1 - e.pos), '_name') AS ManagerLevel,
         m.name     AS ManagerName
  FROM exploded e
  JOIN hr m ON m.emplid = e.mgr_id
)
SELECT * FROM final
WHERE ManagerName IN ('Tom Gayner', 'Simon Wilson')
LIMIT 50;
