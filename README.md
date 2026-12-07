Selected Filters =
VAR yr = IF ( ISFILTERED ( dim_accounting_period[Accounting_Period_Year_Number] ),
    "Year: " & CONCATENATEX ( VALUES ( dim_accounting_period[Accounting_Period_Year_Number] ),
        dim_accounting_period[Accounting_Period_Year_Number], ", " ) )
VAR qt = IF ( ISFILTERED ( dim_accounting_period[Quarter] ),
    "Quarter: " & CONCATENATEX ( VALUES ( dim_accounting_period[Quarter] ),
        dim_accounting_period[Quarter], ", " ) )
VAR mo = IF ( ISFILTERED ( dim_accounting_period[Accounting_Period_Month_Code] ),
    "Month: " & CONCATENATEX ( VALUES ( dim_accounting_period[Accounting_Period_Month_Code] ),
        dim_accounting_period[Accounting_Period_Month_Code], ", ",
        dim_accounting_period[Accounting_Period_Month_Number], ASC ) )
VAR ct = IF ( ISFILTERED ( dim_claim_type[Claim_Type_Name] ),
    "Claim Type: " & CONCATENATEX ( VALUES ( dim_claim_type[Claim_Type_Name] ),
        dim_claim_type[Claim_Type_Name], ", " ) )
VAR ss = IF ( ISFILTERED ( dim_external_source[External_Source_Name] ),
    "Source System: " & CONCATENATEX ( VALUES ( dim_external_source[External_Source_Name] ),
        dim_external_source[External_Source_Name], ", " ) )
VAR ex = IF ( ISFILTERED ( dim_claim_exposure_type[Claim_Exposure_Type_Name] ),
    "Exposure: " & CONCATENATEX ( VALUES ( dim_claim_exposure_type[Claim_Exposure_Type_Name] ),
        dim_claim_exposure_type[Claim_Exposure_Type_Name], ", " ) )
VAR st = IF ( ISFILTERED ( dim_claim_folder_base[Loss_Location_Legacy_State_Code] ),
    "Accident State: " & CONCATENATEX ( VALUES ( dim_claim_folder_base[Loss_Location_Legacy_State_Code] ),
        dim_claim_folder_base[Loss_Location_Legacy_State_Code], ", " ) )
VAR cn = IF ( ISFILTERED ( dim_claim_folder_base[Claim_Folder_Number_Text] ),
    "Claim Number: " & CONCATENATEX ( VALUES ( dim_claim_folder_base[Claim_Folder_Number_Text] ),
        dim_claim_folder_base[Claim_Folder_Number_Text], ", " ) )
VAR cl = IF ( ISFILTERED ( dim_claim_cause_of_loss[Claim_Cause_Of_Loss_Description_Text] ),
    "Cause of Loss: " & CONCATENATEX ( VALUES ( dim_claim_cause_of_loss[Claim_Cause_Of_Loss_Description_Text] ),
        dim_claim_cause_of_loss[Claim_Cause_Of_Loss_Description_Text], ", " ) )
VAR parts = { yr, qt, mo, ct, ss, ex, st, cn, cl }
VAR shown = FILTER ( parts, NOT ISBLANK ( [Value] ) )
RETURN
    IF ( COUNTROWS ( shown ) = 0, "No filters applied",
         CONCATENATEX ( shown, [Value], "   |   " ) )
