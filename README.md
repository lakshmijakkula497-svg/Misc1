Confirmed: Underwriter Name and the UW Division/Segment/Group/Unit fields are out of scope for now. The data team said to ignore underwriter until later.

Legal Entity: not in the picker for now. In presentation it only exists on the fact tables, so it gives empty or misleading results for most claims. It stays parked until a claim-level legal entity is available.

Coverage Description Text: yes, add it to the picker under Claim Fields, next to Coverage Code. It comes from dim_coverage_component_base[Legacy_Coverage_Description_Text], which is already related to the feature table and already used by the Coverage Description slicer. Propose the Ad Hoc Fields change but don't apply it until I review.
