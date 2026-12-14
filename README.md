"SELECT
    fo.Claim_Folder_Id,
    fo.Claim_Folder_Number_Text,
    fo.Date_Of_Loss,
    fo.Reported_Date,
    fo.Loss_Location_Legacy_State_Code,
    fo.Claim_Folder_Description_Text,
    fo.Claim_Type_Id,
    fo.Claim_Cause_Of_Loss_Id,
    fo.CAC_Agreement_Version_Id,
    ex.Primary_Claim_Examiner_Id,
    COALESCE(st.Claim_Status, 'Unknown') AS Claim_Status,
    COALESCE(st.Void_Flag, 'N') AS Void_Flag
FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_base fo
LEFT JOIN
    (SELECT Claim_Folder_Claim_Id,
            MAX(Primary_Claim_Examiner_Id) AS Primary_Claim_Examiner_Id
     FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_primary_examiner_history
     WHERE Current_Row_Indicator = 'Y'
       AND Effective_To_Date >= '9999-01-01'
     GROUP BY Claim_Folder_Claim_Id) ex
    ON ex.Claim_Folder_Claim_Id = fo.Claim_Folder_Id
LEFT JOIN
    (SELECT h.Claim_Folder_Claim_Id,
            MAX(ss.Claim_Folder_Substatus_Name) AS Claim_Status,
            MAX(CASE WHEN ss.Claim_Folder_Substatus_Code = 'V' THEN 'Y' ELSE 'N' END) AS Void_Flag
     FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_status_history h
     JOIN sttst6_edl.shadow_edw_dbo.dim_claim_folder_substatus ss
       ON ss.Claim_Folder_Substatus_Id = h.Claim_Folder_Substatus_Id
      AND ss.Current_Row_Indicator = 'Y'
     WHERE h.Current_Row_Indicator = 'Y'
     GROUP BY h.Claim_Folder_Claim_Id) st
    ON st.Claim_Folder_Claim_Id = fo.Claim_Folder_Id
WHERE fo.Current_Row_Indicator = 'Y'
QUALIFY ROW_NUMBER() OVER (PARTITION BY lower(fo.Claim_Folder_Id) ORDER BY fo.Valid_From_Date DESC) = 1",
null, [EnableFolding=true])
