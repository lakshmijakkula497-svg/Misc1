SELECT Source_System,
       COUNT(DISTINCT Claim_Number) AS claims,
       COUNT(*) AS rows
FROM sandbox_rock_prod.rock.rock
WHERE Claim_Examiner ILIKE '%Blacker%'
GROUP BY 1
ORDER BY rows DESC


SELECT Claim_Number, Source_System, Legacy_Claim_Examiner_Code,
       Claim_Examiner, Claim_Examiner_Supervisor_WorkDay
FROM sandbox_rock_prod.rock.rock
WHERE Claim_Examiner ILIKE '%Blacker%'
