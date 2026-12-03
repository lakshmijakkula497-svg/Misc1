[
  {
    "ID": 1,
    "Filter / Column Name": "Claim Folder Open Date",
    "Shadow Table": "cur.dim_claim_folder_base",
    "Shadow Column": "Source_Create_Date",
    "Join Path": "cur.dim_claim_folder_base fo",
    "Shadow Logic": "",
    "Shadow Status": "Candidate",
    "Notes": "Alt: Reported_Date. Compare with ROCK for a few claims."
  },
  {
    "ID": 2,
    "Filter / Column Name": "Claim Folder Closed Date",
    "Shadow Table": "cur.dim_claim_folder_status_history",
    "Shadow Column": "Effective_From_Date",
    "Join Path": "cur.dim_claim_folder_status_history sh ON sh.Claim_Folder_Claim_Id = fo.Claim_Folder_Id -> shd.dim_claim_folder_substatus ON Claim_Folder_Substatus_Id",
    "Shadow Logic": "Effective_From_Date of current row when substatus = closed",
    "Shadow Status": "Candidate",
    "Notes": "Substatus->Open/Closed rollup unknown (ask Chase)."
  },
  {
    "ID": 3,
    "Filter / Column Name": "Accident Date",
    "Shadow Table": "cur.dim_claim_folder_base",
    "Shadow Column": "Date_Of_Loss",
    "Join Path": "cur.dim_claim_folder_base fo",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 4,
    "Filter / Column Name": "Claim Examiner Department",
    "Shadow Table": "cur.dim_claim_examiner",
    "Shadow Column": "Claim_Handling_Location_Name",
    "Join Path": "cur.dim_claim_folder_primary_examiner_history ph ON ph.Claim_Folder_Claim_Id = fo.Claim_Folder_Id (current: Effective_To_Date = 9999-12-31) -> cur.dim_claim_examiner ex ON ex.Claim_Examiner_Id = ph.Primary_Claim_Examiner_Id",
    "Shadow Logic": "",
    "Shadow Status": "Candidate",
    "Notes": "ROCK values like PS-Carrier Alliance Claims - compare."
  },
  {
    "ID": 5,
    "Filter / Column Name": "Product Vertical",
    "Shadow Table": "ROCK Division View (Enter data)",
    "Shadow Column": "Product Vertical",
    "Join Path": "lower(PL1)+lower(PL2) -> Division View",
    "Shadow Logic": "Fallback Reinsurance / Unmapped as in ROCK",
    "Shadow Status": "Partial",
    "Notes": "Needs product lines first; copy Division View contents from ROCK."
  },
  {
    "ID": 6,
    "Filter / Column Name": "Source System",
    "Shadow Table": "shd.dim_external_source",
    "Shadow Column": "External_Source_Name",
    "Join Path": "shd.dim_external_source ON External_Source_Code_Id = fo.External_Source_Code_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": "Filter to current rows (duplicate codes otherwise)."
  },
  {
    "ID": 7,
    "Filter / Column Name": "Gross Total Incurred",
    "Shadow Table": "(derived)",
    "Shadow Column": "= Total Incurred",
    "Join Path": "payment + reserve logs",
    "Shadow Logic": "Range slicer on Total Incurred",
    "Shadow Status": "Hypothesis - confirm with Chase",
    "Notes": ""
  },
  {
    "ID": 8,
    "Filter / Column Name": "Claim Number",
    "Shadow Table": "cur.dim_claim_folder_base",
    "Shadow Column": "Claim_Folder_Number_Text",
    "Join Path": "cur.dim_claim_folder_base fo",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 9,
    "Filter / Column Name": "Claim Type",
    "Shadow Table": "shd.dim_claim_type",
    "Shadow Column": "Claim_Type_Name",
    "Join Path": "shd.dim_claim_type ON Claim_Type_Id = fo.Claim_Type_Id",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": "VIEW of edl.edw_dbo (same as earlier mapping)."
  },
  {
    "ID": 10,
    "Filter / Column Name": "Claim Status",
    "Shadow Table": "shd.dim_claim_folder_substatus",
    "Shadow Column": "Claim_Folder_Substatus_Name",
    "Join Path": "cur.dim_claim_folder_status_history sh ON sh.Claim_Folder_Claim_Id = fo.Claim_Folder_Id -> shd.dim_claim_folder_substatus ON Claim_Folder_Substatus_Id",
    "Shadow Logic": "Current status row (Effective_To_Date = 9999-12-31)",
    "Shadow Status": "Partial",
    "Notes": "Substatus has no parent status Id; Open/Closed/Reopened rollup unknown (ask Chase)."
  },
  {
    "ID": 11,
    "Filter / Column Name": "Claim Feature Status",
    "Shadow Table": "shd.dim_claim_feature_substatus",
    "Shadow Column": "Claim_Feature_Substatus_Name",
    "Join Path": "cur.dim_claim_feature_status_history fsh ON fsh.Claim_Feature_Claim_Id = fe.Claim_Feature_Claim_Id -> shd.dim_claim_feature_substatus ON Claim_Feature_Substatus_Id",
    "Shadow Logic": "Current status row",
    "Shadow Status": "Partial",
    "Notes": "shd.dim_claim_feature_status (Id, Code, Name) exists but no link found."
  },
  {
    "ID": 12,
    "Filter / Column Name": "Master Companion Flag",
    "Shadow Table": "",
    "Shadow Column": "",
    "Join Path": "",
    "Shadow Logic": "",
    "Shadow Status": "Not found",
    "Notes": ""
  },
  {
    "ID": 13,
    "Filter / Column Name": "Policy Rewrite?",
    "Shadow Table": "cur.dim_claim_folder_base",
    "Shadow Column": "Claim_Folder_Number_Text",
    "Join Path": "cur.dim_claim_folder_base fo",
    "Shadow Logic": "IF(RIGHT(Claim_Folder_Number_Text,3)='D01','Yes','No')",
    "Shadow Status": "Derived",
    "Notes": "Build in SQL view."
  },
  {
    "ID": 14,
    "Filter / Column Name": "Active Claims",
    "Shadow Table": "(derived)",
    "Shadow Column": "Claim Status",
    "Join Path": "see Claim Status",
    "Shadow Logic": "IF status IN ('OPEN','RE-OPENED') 'Yes' else 'No'",
    "Shadow Status": "Derived",
    "Notes": "Depends on Claim Status rollup."
  },
  {
    "ID": 15,
    "Filter / Column Name": "Legal Entity",
    "Shadow Table": "dim_internal_legal_entity",
    "Shadow Column": "(name)",
    "Join Path": "ca.Internal_Legal_Entity_Id (or p/r.Internal_Legal_Entity_Id) -> legal entity dim (NOT in shadow; edl.edw_dbo)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": "Use policy-level Id so it filters rows without a measure."
  },
  {
    "ID": 16,
    "Filter / Column Name": "Conformed Cat Event Name",
    "Shadow Table": "dim_event",
    "Shadow Column": "Event_Name",
    "Join Path": "cur.dim_claim_folder_event fev ON fev.Claim_Folder_Claim_Id = fo.Claim_Folder_Id -> dim_event ON Event_Id (NOT in shadow; edl.edw_dbo)",
    "Shadow Logic": "COALESCE(Event_Name,'Non-Cat')",
    "Shadow Status": "Missing dim",
    "Notes": ""
  },
  {
    "ID": 17,
    "Filter / Column Name": "Claim Examiner Is Active?",
    "Shadow Table": "",
    "Shadow Column": "",
    "Join Path": "",
    "Shadow Logic": "SWITCH A/Y->Active, I->Inactive (calc column)",
    "Shadow Status": "Not found",
    "Notes": "HR/Workday data - ask Chase."
  },
  {
    "ID": 18,
    "Filter / Column Name": "Claim Accident State",
    "Shadow Table": "cur.dim_claim_folder_base",
    "Shadow Column": "Loss_Location_Legacy_State_Code",
    "Join Path": "cur.dim_claim_folder_base fo",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 19,
    "Filter / Column Name": "Loss Type",
    "Shadow Table": "shd.dim_claim_segment_type",
    "Shadow Column": "Claim_Segment_Type_Name",
    "Join Path": "shd.dim_claim_segment_type ON Claim_Segment_Type_Id = fo.Claim_Segment_Type_Id",
    "Shadow Logic": "",
    "Shadow Status": "Candidate",
    "Notes": "Alt: shd.dim_claim_loss_occurred_location. Compare values with ROCK."
  },
  {
    "ID": 20,
    "Filter / Column Name": "Loss Description",
    "Shadow Table": "cur.dim_claim_folder_base",
    "Shadow Column": "Claim_Folder_Description_Text",
    "Join Path": "cur.dim_claim_folder_base fo",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 21,
    "Filter / Column Name": "Cause Of Loss Description",
    "Shadow Table": "shd.dim_claim_cause_of_loss",
    "Shadow Column": "Claim_Cause_Of_Loss_Description_Text",
    "Join Path": "shd.dim_claim_cause_of_loss ON Claim_Cause_Of_Loss_Id = fo.Claim_Cause_Of_Loss_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": "ROCK binding = NEW_COL."
  },
  {
    "ID": 22,
    "Filter / Column Name": "Exposure Code",
    "Shadow Table": "shd.dim_claim_exposure_type",
    "Shadow Column": "Claim_Exposure_Type_Name",
    "Join Path": "shd.dim_claim_exposure_type ON Claim_Exposure_Type_Id = fe.Claim_Exposure_Type_Id",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 23,
    "Filter / Column Name": "Coverage Description Text",
    "Shadow Table": "shd.dim_coverage_component_base",
    "Shadow Column": "Legacy_Coverage_Description_Text",
    "Join Path": "shd.dim_coverage_component_base cc ON cc.COVC_Agreement_Version_Id = fe.COVC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 24,
    "Filter / Column Name": "Risk State",
    "Shadow Table": "shd.dim_commercial_agreement_base",
    "Shadow Column": "Predominant_Legacy_Risk_State_Code",
    "Join Path": "shd.dim_commercial_agreement_base ca ON ca.CAC_Agreement_Version_Id = fo.CAC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Likely - verify",
    "Notes": ""
  },
  {
    "ID": 25,
    "Filter / Column Name": "Coverage Code",
    "Shadow Table": "shd.dim_coverage_component_base",
    "Shadow Column": "Legacy_Coverage_Code",
    "Join Path": "shd.dim_coverage_component_base cc ON cc.COVC_Agreement_Version_Id = fe.COVC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 26,
    "Filter / Column Name": "Class Code",
    "Shadow Table": "shd.dim_coverage_component_base",
    "Shadow Column": "Legacy_Class_Code",
    "Join Path": "shd.dim_coverage_component_base cc ON cc.COVC_Agreement_Version_Id = fe.COVC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": "Also on dim_commercial_agreement_base."
  },
  {
    "ID": 27,
    "Filter / Column Name": "Class Description",
    "Shadow Table": "shd.dim_coverage_component_base",
    "Shadow Column": "Legacy_Class_Description_Text",
    "Join Path": "shd.dim_coverage_component_base cc ON cc.COVC_Agreement_Version_Id = fe.COVC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 28,
    "Filter / Column Name": "Litigation Date Ind",
    "Shadow Table": "cur.dim_claim_folder_litigation",
    "Shadow Column": "Filing_Date",
    "Join Path": "cur.dim_claim_folder_litigation ON Claim_Folder_Claim_Id = fo.Claim_Folder_Id",
    "Shadow Logic": "'Date Present' if a litigation date exists else 'Date Not Present'",
    "Shadow Status": "Candidate",
    "Notes": "Alt: Service_Date. ROCK DAX has a MIN bug (table-wide) - build row-level."
  },
  {
    "ID": 29,
    "Filter / Column Name": "Include Void Claims?",
    "Shadow Table": "(derived)",
    "Shadow Column": "Claim Status / Feature Status",
    "Join Path": "see Claim Status",
    "Shadow Logic": "'Yes' if claim or feature status = Void/V",
    "Shadow Status": "Derived",
    "Notes": "Default slicer = No."
  },
  {
    "ID": 30,
    "Filter / Column Name": "Primary Contributing Factor",
    "Shadow Table": "",
    "Shadow Column": "",
    "Join Path": "",
    "Shadow Logic": "",
    "Shadow Status": "Not found",
    "Notes": ""
  },
  {
    "ID": 31,
    "Filter / Column Name": "Secondary Contributing Factor",
    "Shadow Table": "",
    "Shadow Column": "",
    "Join Path": "",
    "Shadow Logic": "",
    "Shadow Status": "Not found",
    "Notes": ""
  },
  {
    "ID": 32,
    "Filter / Column Name": "Primary Insured Name",
    "Shadow Table": "insured dim",
    "Shadow Column": "(name)",
    "Join Path": "ca.Insured_Id -> insured dim (NOT in shadow)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": "Personal data - may need _sd table / RG DS R SD."
  },
  {
    "ID": 33,
    "Filter / Column Name": "Policy Number",
    "Shadow Table": "shd.dim_commercial_agreement_base",
    "Shadow Column": "Policy_Number",
    "Join Path": "shd.dim_commercial_agreement_base ca ON ca.CAC_Agreement_Version_Id = fo.CAC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 34,
    "Filter / Column Name": "Policy Effective Date",
    "Shadow Table": "shd.dim_commercial_agreement_base",
    "Shadow Column": "Policy_Effective_Date",
    "Join Path": "shd.dim_commercial_agreement_base ca ON ca.CAC_Agreement_Version_Id = fo.CAC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 35,
    "Filter / Column Name": "Underwriter Name",
    "Shadow Table": "underwriter dim",
    "Shadow Column": "(name)",
    "Join Path": "lb.Secondary_Underwriter_Id / ca.Legacy_Underwriting_Team_Code -> underwriter dim (NOT in shadow)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": ""
  },
  {
    "ID": 36,
    "Filter / Column Name": "Policy Expiration Date",
    "Shadow Table": "shd.dim_commercial_agreement_base",
    "Shadow Column": "Policy_Expiration_Date",
    "Join Path": "shd.dim_commercial_agreement_base ca ON ca.CAC_Agreement_Version_Id = fo.CAC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 37,
    "Filter / Column Name": "Product_Group_Description_Text",
    "Shadow Table": "product line dim",
    "Shadow Column": "(group)",
    "Join Path": "cc.Product_Line_Id -> product line dim (NOT in shadow)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": ""
  },
  {
    "ID": 38,
    "Filter / Column Name": "Division",
    "Shadow Table": "ROCK Division View / Markel subdivision dim",
    "Shadow Column": "Division",
    "Join Path": "cc.Line_Of_Business_Markel_Subdivision_Id / cc.Coverage_Markel_Subdivision_Id -> Markel subdivision dim (NOT in shadow)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": "Check whether ROCK Division = Division View or org hierarchy."
  },
  {
    "ID": 39,
    "Filter / Column Name": "Subdivision_name",
    "Shadow Table": "Markel subdivision dim",
    "Shadow Column": "Subdivision name",
    "Join Path": "cc.Line_Of_Business_Markel_Subdivision_Id / cc.Coverage_Markel_Subdivision_Id -> Markel subdivision dim (NOT in shadow)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": ""
  },
  {
    "ID": 40,
    "Filter / Column Name": "Product Line2 Name",
    "Shadow Table": "product line dim",
    "Shadow Column": "(PL2 name)",
    "Join Path": "cc.Product_Line_Id -> product line dim (NOT in shadow)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": ""
  },
  {
    "ID": 41,
    "Filter / Column Name": "Product Line1 Name",
    "Shadow Table": "product line dim",
    "Shadow Column": "(PL1 name)",
    "Join Path": "cc.Product_Line_Id -> product line dim (NOT in shadow)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": "Also feeds Division View."
  },
  {
    "ID": 42,
    "Filter / Column Name": "Major Product Description Text",
    "Shadow Table": "product line dim",
    "Shadow Column": "(major product)",
    "Join Path": "cc.Product_Line_Id -> product line dim (NOT in shadow)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": ""
  },
  {
    "ID": 43,
    "Filter / Column Name": "Product Description",
    "Shadow Table": "product line dim",
    "Shadow Column": "(product)",
    "Join Path": "cc.Product_Line_Id -> product line dim (NOT in shadow)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": ""
  },
  {
    "ID": 44,
    "Filter / Column Name": "Subline Description",
    "Shadow Table": "shd.dim_coverage_component_base",
    "Shadow Column": "Legacy_Subline_Description_Text",
    "Join Path": "shd.dim_coverage_component_base cc ON cc.COVC_Agreement_Version_Id = fe.COVC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 45,
    "Filter / Column Name": "Policy Source System",
    "Shadow Table": "shd.dim_commercial_agreement_base",
    "Shadow Column": "Legacy_Policy_Source_Code",
    "Join Path": "shd.dim_commercial_agreement_base ca ON ca.CAC_Agreement_Version_Id = fo.CAC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Candidate",
    "Notes": "ROCK values look like PZAZ."
  },
  {
    "ID": 46,
    "Filter / Column Name": "Annual Statement Line NAIC Description Text",
    "Shadow Table": "shd.dim_coverage_component_base",
    "Shadow Column": "Legacy_Annual_Statement_Line_Description_Text",
    "Join Path": "shd.dim_coverage_component_base cc ON cc.COVC_Agreement_Version_Id = fe.COVC_Agreement_Version_Id (Current_Row_Indicator='Y')",
    "Shadow Logic": "",
    "Shadow Status": "Candidate",
    "Notes": "Alt: Annual_Statement_Line_NAIC_Id -> NAIC dim (not in shadow)."
  },
  {
    "ID": 47,
    "Filter / Column Name": "Manager Name",
    "Shadow Table": "",
    "Shadow Column": "",
    "Join Path": "",
    "Shadow Logic": "",
    "Shadow Status": "Not found",
    "Notes": "ROCK source = hierarchy_pivot.ManagerName (HR)."
  },
  {
    "ID": 48,
    "Filter / Column Name": "Claim Examiner",
    "Shadow Table": "cur.dim_claim_examiner",
    "Shadow Column": "Claim_Examiner_Name",
    "Join Path": "cur.dim_claim_folder_primary_examiner_history ph ON ph.Claim_Folder_Claim_Id = fo.Claim_Folder_Id (current: Effective_To_Date = 9999-12-31) -> cur.dim_claim_examiner ex ON ex.Claim_Examiner_Id = ph.Primary_Claim_Examiner_Id",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": "Check _sd version if names are masked."
  },
  {
    "ID": 49,
    "Filter / Column Name": "CE Person Code",
    "Shadow Table": "",
    "Shadow Column": "",
    "Join Path": "",
    "Shadow Logic": "",
    "Shadow Status": "Not found",
    "Notes": "HR data."
  },
  {
    "ID": 50,
    "Filter / Column Name": "Producer Name",
    "Shadow Table": "producer dim",
    "Shadow Column": "(name)",
    "Join Path": "ca.Legacy_Producer_Id -> producer dim (NOT in shadow)",
    "Shadow Logic": "",
    "Shadow Status": "Missing dim",
    "Notes": ""
  },
  {
    "ID": 51,
    "Filter / Column Name": "UW Division",
    "Shadow Table": "UW hierarchy",
    "Shadow Column": "",
    "Join Path": "",
    "Shadow Logic": "",
    "Shadow Status": "Not found",
    "Notes": "Ask Chase (ROCK may use hierarchy_pivot)."
  },
  {
    "ID": 52,
    "Filter / Column Name": "UW Unit",
    "Shadow Table": "UW hierarchy",
    "Shadow Column": "",
    "Join Path": "",
    "Shadow Logic": "",
    "Shadow Status": "Not found",
    "Notes": ""
  },
  {
    "ID": 53,
    "Filter / Column Name": "UW Group",
    "Shadow Table": "UW hierarchy",
    "Shadow Column": "",
    "Join Path": "",
    "Shadow Logic": "",
    "Shadow Status": "Not found",
    "Notes": ""
  },
  {
    "ID": 54,
    "Filter / Column Name": "UW Segment",
    "Shadow Table": "UW hierarchy",
    "Shadow Column": "",
    "Join Path": "",
    "Shadow Logic": "",
    "Shadow Status": "Not found",
    "Notes": ""
  },
  {
    "ID": 55,
    "Filter / Column Name": "Claim Number",
    "Shadow Table": "cur.dim_claim_folder_base",
    "Shadow Column": "Claim_Folder_Number_Text",
    "Join Path": "cur.dim_claim_folder_base fo",
    "Shadow Logic": "",
    "Shadow Status": "Found",
    "Notes": ""
  },
  {
    "ID": 56,
    "Filter / Column Name": "Claim Status",
    "Shadow Table": "shd.dim_claim_folder_substatus",
    "Shadow Column": "Claim_Folder_Substatus_Name",
    "Join Path": "cur.dim_claim_folder_status_history sh ON sh.Claim_Folder_Claim_Id = fo.Claim_Folder_Id -> shd.dim_claim_folder_substatus ON Claim_Folder_Substatus_Id",
    "Shadow Logic": "Current status row (Effective_To_Date = 9999-12-3
