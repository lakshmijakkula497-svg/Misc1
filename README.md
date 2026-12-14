SELECT Claim_Examiner_Id, Claim_Examiner_Name, Claim_Examiner_Code,
       Current_Row_Indicator, Supervisor_Name
FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner_sd
WHERE Claim_Examiner_Name ILIKE '%Blacker%'
   OR Claim_Examiner_Name ILIKE '%Temple%'
   OR Claim_Examiner_Name ILIKE '%Secrest%'


SELECT Emplid, ManagerLevel, ManagerName
FROM sandbox_rock_prod.rock.hierarchy_pivot
WHERE ManagerName = 'Chad Irish'
