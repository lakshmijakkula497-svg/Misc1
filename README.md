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






WITH fo AS (
  SELECT DISTINCT Claim_Folder_Id
  FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_base
  WHERE Current_Row_Indicator = 'Y'
)
SELECT
  count(*) AS folders,
  count_if(EXISTS (SELECT 1 FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_primary_examiner_history h
                   WHERE h.Claim_Folder_Claim_Id = fo.Claim_Folder_Id))                       AS any_history,
  count_if(EXISTS (SELECT 1 FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_primary_examiner_history h
                   WHERE h.Claim_Folder_Claim_Id = fo.Claim_Folder_Id
                     AND h.Current_Row_Indicator = 'Y'
                     AND h.Effective_To_Date >= '9999-01-01'))                                  AS current_filter
FROM fo;
