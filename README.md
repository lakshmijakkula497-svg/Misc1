    Result = Value.NativeQuery(edl_Database,
        "SELECT
            fe.Claim_Feature_Claim_Id,
            fe.Claim_Folder_Claim_Id,
            fe.Claim_Exposure_Type_Id,
            fe.COVC_Agreement_Version_Id,
            fe.External_Source_Code_Id,
            CASE WHEN fst.Feature_Void = 'Y' OR cst.Claim_Void = 'Y' THEN 'Y' ELSE 'N' END AS Void_Flag
        FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_base fe
        LEFT JOIN
            (SELECT h.Claim_Feature_Claim_Id,
                    MAX(CASE WHEN ss.Claim_Feature_Substatus_Code = 'V' THEN 'Y' ELSE 'N' END) AS Feature_Void
             FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_status_history h
             JOIN sttst6_edl.shadow_edw_dbo.dim_claim_feature_substatus ss
               ON ss.Claim_Feature_Substatus_Id = h.Claim_Feature_Substatus_Id
              AND ss.Current_Row_Indicator = 'Y'
             WHERE h.Current_Row_Indicator = 'Y'
             GROUP BY h.Claim_Feature_Claim_Id) fst
            ON fst.Claim_Feature_Claim_Id = fe.Claim_Feature_Claim_Id
        LEFT JOIN
            (SELECT h.Claim_Folder_Claim_Id,
                    MAX(CASE WHEN ss.Claim_Folder_Substatus_Code = 'V' THEN 'Y' ELSE 'N' END) AS Claim_Void
             FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_status_history h
             JOIN sttst6_edl.shadow_edw_dbo.dim_claim_folder_substatus ss
               ON ss.Claim_Folder_Substatus_Id = h.Claim_Folder_Substatus_Id
              AND ss.Current_Row_Indicator = 'Y'
             WHERE h.Current_Row_Indicator = 'Y'
             GROUP BY h.Claim_Folder_Claim_Id) cst
            ON cst.Claim_Folder_Claim_Id = fe.Claim_Folder_Claim_Id
        WHERE fe.Current_Row_Indicator = 'Y'
        QUALIFY ROW_NUMBER() OVER (PARTITION BY lower(fe.Claim_Feature_Claim_Id) ORDER BY fe.Valid_From_Date DESC) = 1",
        null, [EnableFolding=true])
in
    Result
