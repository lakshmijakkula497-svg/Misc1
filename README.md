SELECT Claim_Status, Claim_Status_Conformed,
       Claim_Feature_Status, Claim_Feature_Calculated_Status,
       Claim_Folder_Calculated_Status,
       COUNT(*) AS rows
FROM sandbox_rock_prod.rock.rock
GROUP BY 1, 2, 3, 4, 5
ORDER BY rows DESC
