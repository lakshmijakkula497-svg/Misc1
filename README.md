Selected Filters =
VAR yr = IF ( ISFILTERED ( dim_accounting_period[Accounting_Period_Year_Number] ), "Year: " & CONCATENATEX ( VALUES ( dim_accounting_period[Accounting_Period_Year_Number] ), dim_accounting_period[Accounting_Period_Year_Number], ", " ) )
VAR qt = IF ( ISFILTERED ( dim_accounting_period[Quarter] ), "Quarter: " & CONCATENATEX ( VALUES ( dim_accounting_period[Quarter] ), dim_accounting_period[Quarter], ", " ) )
VAR mo = IF ( ISFILTERED ( dim_accounting_period[Accounting_Period_Month_Code] ), "Month: " & CONCATENATEX (
        SUMMARIZE ( dim_accounting_period, dim_accounting_period[Accounting_Period_Month_Code], dim_accounting_period[Accounting_Period_Month_Number] ),
        dim_accounting_period[Accounting_Period_Month_Code], ", ",
        dim_accounting_period[Accounting_Period_Month_Number], ASC ) )
VAR ct = IF ( ISFILTERED ( dim_claim_type[Claim_Type_Name] ), "Claim Type: " & CONCATENATEX ( VALUES ( dim_claim_type[Claim_Type_Name] ), dim_claim_type[Claim_Type_Name], ", " ) )
VAR ss = IF ( ISFILTERED ( dim_external_source[External_Source_Name] ), "Source System: " & CONCATENATEX ( VALUES ( dim_external_source[External_Source_Name] ), dim_external_source[External_Source_Name], ", " ) )
VAR ex = IF ( ISFILTERED ( dim_claim_exposure_type[Claim_Exposure_Type_Name] ), "Exposure: " & CONCATENATEX ( VALUES ( dim_claim_exposure_type[Claim_Exposure_Type_Name] ), dim_claim_exposure_type[Claim_Exposure_Type_Name], ", " ) )
VAR st = IF ( ISFILTERED ( dim_claim_folder_base[Loss_Location_Legacy_State_Code] ), "Claim Accident State: " & CONCATENATEX ( VALUES ( dim_claim_folder_base[Loss_Location_Legacy_State_Code] ), dim_claim_folder_base[Loss_Location_Legacy_State_Code], ", " ) )
VAR cn = IF ( ISFILTERED ( dim_claim_folder_base[Claim_Folder_Number_Text] ), "Claim Number: " & CONCATENATEX ( VALUES ( dim_claim_folder_base[Claim_Folder_Number_Text] ), dim_claim_folder_base[Claim_Folder_Number_Text], ", " ) )
VAR cl = IF ( ISFILTERED ( dim_claim_cause_of_loss[Claim_Cause_Of_Loss_Description_Text] ), "Cause of Loss: " & CONCATENATEX ( VALUES ( dim_claim_cause_of_loss[Claim_Cause_Of_Loss_Description_Text] ), dim_claim_cause_of_loss[Claim_Cause_Of_Loss_Description_Text], ", " ) )
VAR le = IF ( ISFILTERED ( dim_internal_legal_entity[Internal_Legal_Entity_Name] ), "Legal Entity: " & CONCATENATEX ( VALUES ( dim_internal_legal_entity[Internal_Legal_Entity_Name] ), dim_internal_legal_entity[Internal_Legal_Entity_Name], ", " ) )
VAR mgr = IF ( ISFILTERED ( hierarchy_pivot[ManagerName] ), "Manager: " & SELECTEDVALUE ( hierarchy_pivot[ManagerName], "Multiple" ) )

-- New: HR Hierarchy slicers
VAR exm = IF ( ISFILTERED ( dim_claim_examiner[Claim_Examiner_Name] ),   // CHECK column
        "Claim Examiner: " & CONCATENATEX ( VALUES ( dim_claim_examiner[Claim_Examiner_Name] ), dim_claim_examiner[Claim_Examiner_Name], ", " ) )
VAR pc = IF ( ISFILTERED ( dim_claim_examiner[CE_Person_Code] ),          // CHECK column
        "CE Person Code: " & CONCATENATEX ( VALUES ( dim_claim_examiner[CE_Person_Code] ), dim_claim_examiner[CE_Person_Code], ", " ) )
VAR pr = IF ( ISFILTERED ( dim_legacy_producer[Producer_Name] ),
        "Producer: " & CONCATENATEX ( VALUES ( dim_legacy_producer[Producer_Name] ), dim_legacy_producer[Producer_Name], ", " ) )

-- New: Policy slicer
VAR cov = IF ( ISFILTERED ( dim_coverage_component_base[Coverage_Description] ),   // CHECK column
        "Coverage: " & CONCATENATEX ( VALUES ( dim_coverage_component_base[Coverage_Description] ), dim_coverage_component_base[Coverage_Description], ", " ) )

-- New: Void (shown only when set to Yes, since No is the default)
VAR vd = IF ( SELECTEDVALUE ( 'Void Option'[Include Void], "No" ) = "Yes", "Void Claims Only" )   // CHECK column

VAR parts = { yr, qt, mo, ct, ss, ex, st, cn, cl, le, mgr, exm, pc, pr, cov, vd }
VAR shown = FILTER ( parts, NOT ISBLANK ( [Value] ) )
RETURN
    IF ( COUNTROWS ( shown ) = 0, "--", CONCATENATEX ( shown, [Value], " | " ) )
