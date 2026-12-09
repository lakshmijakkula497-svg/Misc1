WITH f AS (
  SELECT DISTINCT Claim_Folder_Id, <primary_col> AS ex_key
  FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_base
  WHERE Current_Row_Indicator = 'Y'
)
SELECT
  CASE WHEN ex_key IS NULL OR trim(ex_key) = '' THEN 'null/blank'
       WHEN ce.Claim_Examiner_Id IS NULL THEN 'no match'
       ELSE 'matched' END AS status,
  count(*) AS folders
FROM f
LEFT JOIN (SELECT DISTINCT Claim_Examiner_Id
           FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
           WHERE Current_Row_Indicator = 'Y') ce
  ON ce.Claim_Examiner_Id = f.ex_key
GROUP BY 1;




-- same WITH f AS (...) as above
SELECT f.ex_key, count(*) AS folders
FROM f
LEFT JOIN sttst6_edl.shadow_edw_dbo.dim_claim_examiner ce
  ON ce.Claim_Examiner_Id = f.ex_key AND ce.Current_Row_Indicator = 'Y'
WHERE f.ex_key IS NOT NULL AND ce.Claim_Examiner_Id IS NULL
GROUP BY 1 ORDER BY 2 DESC LIMIT 20;






WITH ex AS (
  SELECT Claim_Folder_Claim_Id, MAX(Primary_Claim_Examiner_Id) AS pid
  FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_primary_examiner_history
  WHERE Current_Row_Indicator = 'Y' AND Effective_To_Date >= '9999-01-01'
  GROUP BY Claim_Folder_Claim_Id
)
SELECT
  count(*)                                                          AS folders_with_examiner,
  count_if(cur.Claim_Examiner_Id IS NOT NULL)                       AS match_current_examiner,
  count_if(cur.Claim_Examiner_Id IS NULL AND anyv.Claim_Examiner_Id IS NOT NULL) AS match_only_old_version,
  count_if(anyv.Claim_Examiner_Id IS NULL)                          AS no_match_at_all
FROM ex
LEFT JOIN (SELECT DISTINCT Claim_Examiner_Id FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
           WHERE Current_Row_Indicator = 'Y') cur ON cur.Claim_Examiner_Id = ex.pid
LEFT JOIN (SELECT DISTINCT Claim_Examiner_Id FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner) anyv
       ON anyv.Claim_Examiner_Id = ex.pid;
