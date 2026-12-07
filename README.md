SELECT ca.CAC_Agreement_Version_Id, ca.Policy_Number, ca.Policy_Effective_Date,
       ca.Policy_Expiration_Date, ca.Underwriter_Id, ca.Legacy_Producer_Id
FROM sttst6_edl.shadow_edw_dbo.dim_commercial_agreement_base ca
WHERE ca.Current_Row_Indicator = 'Y'
  AND ca.CAC_Agreement_Version_Id IN (
        SELECT CAC_Agreement_Version_Id
        FROM sttst6_edl.shadow_edw_dbo.dim_claim_folder_base
        WHERE Current_Row_Indicator = 'Y')



SELECT cc.COVC_Agreement_Version_Id, cc.Legacy_Coverage_Code, cc.Legacy_Coverage_Description_Text
FROM sttst6_edl.shadow_edw_dbo.dim_coverage_component_base cc
WHERE cc.Current_Row_Indicator = 'Y'
  AND cc.COVC_Agreement_Version_Id IN (
        SELECT COVC_Agreement_Version_Id
        FROM sttst6_edl.shadow_edw_dbo.dim_claim_feature_base
        WHERE Current_Row_Indicator = 'Y')
