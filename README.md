ID	Filter Name (ROCK)	Category	Slicer Type	Default Selection	Table	Column	Field Type	Logic / Formula	How Verified	Notes
1	Claim Folder Open Date	Date	Relative date	This Year	Rock	Claim_Folder_Open_Date	Source column		Slicer binding (visual.json)	
2	Claim Folder Closed Date	Date	Relative date	All	Rock	Claim_Folder_Closed_Date	Source column		Slicer binding (visual.json)	
3	Accident Date	Date	Relative date	All	Rock	Accident_Date	Source column		Slicer binding (visual.json)	
4	Claim Examiner Department	Claim	Dropdown	All	Rock	Claim_Examiner_Department	Source column		Slicer binding (visual.json)	
5	Product Vertical	Product	Dropdown	All	Division View	Product Vertical	Manual mapping table	Division View (Enter data) maps PL1/PL2 names to Product Vertical. In Rock's Power Query: lowercased Product_Line1_Name / Product_Line2_Name merged to Division View; no match and PL1 contains 'Reinsurance' -> 'Reinsurance'; remaining nulls -> 'Unmapped'.	Slicer binding (visual.json) + TMDL partition	Hand-maintained inside ROCK; not refreshed from any source. New product lines fall to 'Unmapped' until edited.
6	Source System	Claim	Dropdown	All	Rock	Source_System	Source column		Slicer binding (visual.json)	
7	Gross Total Incurred	Financial	Between (range)	Full range	Rock	Total_Incurred	Source column		Slicer binding (visual.json) + DAX query (max 206,598,661 matches slicer)	Feature-level value (one per Claim_Feature_Key). Can be negative (min -10,298,546.37).
8	Claim Number	Claim	Search list	Select all	Rock	Claim_Number	Source column		Slicer binding (visual.json)	Companion prefix filter: ClaimPrefixInput.Prefix + 'Show Only Claims for Entered Prefix'
9	Claim Type	Claim	Dropdown	All	Rock	Claim_Type	Source column		Slicer binding (visual.json)	
10	Claim Status	Claim	Dropdown	All	Rock	Claim_Status	Source column		Slicer binding (visual.json)	
11	Claim Feature Status	Claim	Dropdown	All	Rock	Claim_Feature_Status	Source column		Slicer binding (visual.json)	
12	Master Companion Flag	Claim	Dropdown	All	Rock	Master_Companion_Flag	Source column		Slicer binding (visual.json)	
13	Policy Rewrite?	Policy	Dropdown	All	Rock	Policy Rewrite (D01 Suffix)	Calculated (DAX)	IF( RIGHT( Rock[Claim_Number], 3 ) = "D01", "Yes", "No" )	Slicer binding (visual.json) + TMDL	
14	Active Claims	Claim	Dropdown	All	Rock	Active_Claim_Flag	Calculated (DAX)	IF( Rock[Claim_Folder_Calculated_Status] IN { "OPEN", "RE-OPENED" }, "Yes", "No" )	Slicer binding (visual.json) + TMDL	Depends on Rock[Claim_Folder_Calculated_Status]
15	Legal Entity	Policy	Dropdown	All	Rock	Legal_Entity	Source column		Slicer binding (visual.json)	
16	Conformed Cat Event Name	Catastrophe	Dropdown	All	Rock	Conformed_Cat_Event_Name	Source column		Slicer binding (visual.json)	
17	Claim Examiner Is Active?	Claim	Dropdown	All	Rock	Claim_Exmainer_Is_Active?	Calculated (DAX)	SWITCH( TRUE(), Rock[Claim_Examiner_Is_Active] IN { "A", "Y" }, "Active", Rock[Claim_Examiner_Is_Active] IN { "I" }, "Inactive", BLANK() )	Slicer binding (visual.json) + TMDL	Column name typo ('Exmainer') is in ROCK. A slicer on the raw Claim_Examiner_Is_Active also exists.
18	Claim Accident State	Claim	Dropdown	All	Rock	Claim_Accident_State	Source column		Slicer binding (visual.json)	
19	Loss Type	Loss	Dropdown	All	Rock	Loss_Type	Source column		Slicer binding (visual.json)	
20	Loss Description	Loss	Dropdown	All	Rock	Loss_Description	Source column		Slicer binding (visual.json)	
21	Cause Of Loss Description	Loss	Dropdown	All	Rock	Cause_Of_Loss_Description	Source column		Slicer binding (visual.json) (Property binding)	queryRef shows stale alias NEW_COL. Slicer synced across pages (sync group Cause_Of_Loss_Description).
22	Exposure Code	Claim	Dropdown	All	Rock	Exposure_Code	Source column		Slicer binding (visual.json)	
23	Coverage Description Text	Coverage	Dropdown	All	Rock	Coverage_Description_Text	Source column		Slicer binding (visual.json)	
24	Risk State	Policy	Dropdown	All	Rock	Risk_State	Source column		Slicer binding (visual.json)	
25	Coverage Code	Coverage	Dropdown	All	Rock	Coverage_Code	Source column		Slicer binding (visual.json)	
26	Class Code	Coverage	Dropdown	All	Rock	Legacy_Class_Code	Source column		Slicer binding (visual.json)	Uses Legacy (not Conformed) class code
27	Class Description	Coverage	Dropdown	All	Rock	Legacy_Class_Description	Source column		Slicer binding (visual.json)	Uses Legacy (not Conformed) class description
28	Litigation Date Ind	Claim	Dropdown	All	Rock	Litigation Date Ind	Calculated (DAX)	IF( ISBLANK( MIN( Rock[Litigation_Start_Date] ) ), "Date Not Present", "Date Present" )	Slicer binding (visual.json) + TMDL	Possible bug: MIN() in a calculated column evaluates over the whole table, so every row likely gets the same value. Per-row version: IF( ISBLANK( Rock[Litigation_Start_Date] ), ... )
29	Include Void Claims?	Claim	Dropdown	No	Rock	Include Void Claims?	Calculated (DAX)	IF( Rock[Claim_Status] = "Void" || Rock[Claim_Status] = "V" || Rock[Claim_Feature_Status] = "V" || Rock[Claim_Feature_Status] = "VOID" || Rock[Claim_Feature_Status] = "Void", "Yes", "No" )	Slicer binding (visual.json) + TMDL	Default = No, so void claims/features are excluded unless changed.
30	Primary Contributing Factor	Claim	Dropdown	All	Rock	PrimaryContributingFactor	Source column		Slicer binding (visual.json)	
31	Secondary Contributing Factor	Claim	Dropdown	All	Rock	SecondaryContributingFactor	Source column		Slicer binding (visual.json)
