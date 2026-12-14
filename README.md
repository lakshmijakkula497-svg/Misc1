SELECT TRIM(h.Emplid) AS Emplid, h.ManagerLevel,
       e.Claim_Examiner_Id, e.Claim_Examiner_Name,
       e.Claim_Examiner_Code, e.Current_Row_Indicator
FROM sandbox_rock_prod.rock.hierarchy_pivot h
LEFT JOIN sttst6_edl.shadow_edw_dbo.dim_claim_examiner_sd e
  ON TRIM(e.Claim_Examiner_Code) = TRIM(h.Emplid)
WHERE h.ManagerName = 'Lisa Nastasi'
