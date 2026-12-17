Ad Hoc Fields = {
    ("Accounting Year", NAMEOF('dim_accounting_period'[Accounting_Period_Year_Number]), 0, "Calendar", 0),
    ("Accounting Quarter", NAMEOF('dim_accounting_period'[Quarter]), 1, "Calendar", 0),
    ("Accounting Month", NAMEOF('dim_accounting_period'[Accounting_Period_Month_Code]), 2, "Calendar", 0),

    ("Accident Date", NAMEOF('dim_claim_folder_base'[Date_Of_Loss]), 3, "Claim Fields", 1),
    ("Accident State", NAMEOF('dim_claim_folder_base'[Loss_Location_Legacy_State_Code]), 4, "Claim Fields", 1),
    ("Cause Of Loss", NAMEOF('dim_claim_cause_of_loss'[Claim_Cause_Of_Loss_Description_Text]), 5, "Claim Fields", 1),
    ("Claim Examiner", NAMEOF('dim_claim_examiner'[Claim_Examiner_Name]), 6, "Claim Fields", 1),
    ("Claim Feature Key", NAMEOF('dim_claim_feature_base'[Claim_Feature_Claim_Id]), 7, "Claim Fields", 1),
    ("Claim Number", NAMEOF('dim_claim_folder_base'[Claim_Folder_Number_Text]), 8, "Claim Fields", 1),
    ("Claim Type", NAMEOF('dim_claim_type'[Claim_Type_Name]), 9, "Claim Fields", 1),
    ("Coverage Code", NAMEOF('dim_coverage_component_base'[Legacy_Coverage_Code]), 10, "Claim Fields", 1),
    ("Examiner Supervisor", NAMEOF('dim_claim_examiner'[Supervisor_Name]), 11, "Claim Fields", 1),
    ("Exposure Code", NAMEOF('dim_claim_exposure_type'[Claim_Exposure_Type_Name]), 12, "Claim Fields", 1),
    ("Handling Location", NAMEOF('dim_claim_examiner'[Claim_Handling_Location_Name]), 13, "Claim Fields", 1),
    ("Loss Description", NAMEOF('dim_claim_folder_base'[Claim_Folder_Description_Text]), 14, "Claim Fields", 1),
    ("Reported Date", NAMEOF('dim_claim_folder_base'[Reported_Date]), 15, "Claim Fields", 1),
    ("Source System", NAMEOF('dim_external_source'[External_Source_Name]), 16, "Claim Fields", 1),

    ("Policy Effective Date", NAMEOF('dim_commercial_agreement_base'[Policy_Effective_Date]), 17, "Policy Fields", 2),
    ("Policy Expiration Date", NAMEOF('dim_commercial_agreement_base'[Policy_Expiration_Date]), 18, "Policy Fields", 2),
    ("Policy Number", NAMEOF('dim_commercial_agreement_base'[Policy_Number]), 19, "Policy Fields", 2),
    ("Producer", NAMEOF('dim_legacy_producer'[Producer_Name]), 20, "Policy Fields", 2),

    ("Claim Count", NAMEOF('Metrics'[Claim Count]), 21, "Metrics", 3),
    ("Feature Count", NAMEOF('Metrics'[Feature Count]), 22, "Metrics", 3),
    ("Paid To-Date", NAMEOF('Metrics'[Paid To-Date]), 23, "Metrics", 3),
    ("Case Loss Reserve (To-Date)", NAMEOF('Metrics'[Case Loss Reserve (To-Date)]), 24, "Metrics", 3),
    ("Case ALAE Reserve (To-Date)", NAMEOF('Metrics'[Case ALAE Reserve (To-Date)]), 25, "Metrics", 3),
    ("Open Reserve", NAMEOF('Metrics'[Open Reserve]), 26, "Metrics", 3)
    // ("Expense Paid", NAMEOF('Metrics'[Expense Paid]), 27, "Metrics", 3)
}
