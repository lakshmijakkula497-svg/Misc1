SELECT Claim_Status_Conformed,
       COUNT(DISTINCT Claim_Number) AS claims, COUNT(*) AS rows
FROM sandbox_rock_prod.rock.rock
GROUP BY 1
ORDER BY rows DESC


SELECT table_name, column_name
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND table_name ILIKE '%claim_folder%'
  AND column_name ILIKE '%status%'


SELECT <status_col>, COUNT(*) AS rows
FROM sttst6_edl.shadow_edw_dbo.<table>
GROUP BY 1
ORDER BY rows DESC  
