SELECT column_name
FROM sandbox_rock_prod.information_schema.columns
WHERE table_schema = 'rock' AND table_name = 'rock'
  AND (column_name ILIKE '%void%' OR column_name ILIKE '%status%')



SELECT <void_col>, Claim_Status, Claim_Feature_Status, COUNT(*) AS rows
FROM sandbox_rock_prod.rock.rock
GROUP BY 1, 2, 3
ORDER BY rows DESC



SELECT table_name, column_name
FROM sttst6_edl.information_schema.columns
WHERE table_schema = 'shadow_edw_dbo'
  AND (column_name ILIKE '%void%' OR column_name ILIKE '%status%')
