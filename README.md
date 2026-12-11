    Result = Value.NativeQuery(edl_Database,
        "SELECT trim(Emplid) AS Emplid, ManagerLevel, ManagerName
         FROM sandbox_rock_prod.rock.hierarchy_pivot
         WHERE trim(Emplid) IN (
           SELECT trim(Claim_Examiner_Code)
           FROM sttst6_edl.shadow_edw_dbo.dim_claim_examiner
           WHERE Current_Row_Indicator = 'Y')",
        null, [EnableFolding=true])
