VAR cov = IF ( ISFILTERED ( dim_coverage_component_base[Legacy_Coverage_Description_Text] ), "Coverage Description: " & CONCATENATEX ( VALUES ( dim_coverage_component_base[Legacy_Coverage_Description_Text] ), dim_coverage_component_base[Legacy_Coverage_Description_Text], ", " ) )
VAR ce = IF ( ISFILTERED ( dim_claim_examiner[Claim_Examiner_Name] ), "Claim Examiner: " & CONCATENATEX ( VALUES ( dim_claim_examiner[Claim_Examiner_Name] ), dim_claim_examiner[Claim_Examiner_Name], ", " ) )
VAR mgr = IF ( ISFILTERED ( hierarchy_pivot[ManagerName] ), "Manager: " & CONCATENATEX ( VALUES ( hierarchy_pivot[ManagerName] ), hierarchy_pivot[ManagerName], ", " ) )
VAR cpc = IF ( ISFILTERED ( dim_claim_examiner[CE_Person_Code] ), "CE Person Code: " & CONCATENATEX ( VALUES ( dim_claim_examiner[CE_Person_Code] ), dim_claim_examiner[CE_Person_Code], ", " ) )
VAR prd = IF ( ISFILTERED ( dim_legacy_producer[Producer_Name] ), "Producer: " & CONCATENATEX ( VALUES ( dim_legacy_producer[Producer_Name] ), dim_legacy_producer[Producer_Name], ", " ) )



VAR parts = { yr, qt, mo, ct, ss, ex, st, cn, le, cl, cov, ce, mgr, cpc, prd }
