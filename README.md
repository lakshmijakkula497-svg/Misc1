Claim_Recovery_Type_Id = -1 marks normal (non-recovery) transactions. It's being added as a filter in the DAX to-date measures (Paid To-Date, Case Loss/ALAE Reserve), not in the fact SQL, so the fact tables keep all rows. It could move into the EDL views later.

Yes, recovery amounts (salvage, subrogation) come from the non -1 rows. Another team's logic calculates salvage deposits from payment log rows with recovery types (SUBRO, CLAIMCOST/EXPENSE_MKL). Deductibles are unconfirmed.

Net Incurred is an open decision: ROCK uses Total Incurred − Open Recovery Reserve, while the other logic uses Gross − salvage received. Don't build Net Incurred yet. Just list which recovery type IDs and amount columns exist in the fact tables, so we can decide.
