# naomi.resources 0.0.9

2026 SHIPP tool updates:
* New surveys included: CMR2024PHIA, COD2024PHIA, ETH2024DHS, GIN2024DHS, MLI2001DHS, MLI2012DHS, MLI2018DHS, MWI2024DHS, RWA2025DHS and ZMB2024DHS. Renamed to match survey dates: SWZ2017PHIA to SWZ2016PHIA, TZA2016PHIA to TZA2017PHIA, UGA2016PHIA to UGA2017PHIA.
* Update KP PSE counts (`fsw-pse`, `msm-pse`, `pwid-pse`) in `SSA/goals_results.csv` to UNAIDS hierarchy PSE proportions (26 Oct 2025) applied to WPP 2024 sex-matched 15-49 populations for 2024, aligning with the Prevention Needs Tool. Prevalence and new infections are unchange

Bug fixes:
* Fix SRB prevalence log odds ratios (`prevalence_lor.csv`) being identical across countries. Previously the generating script fitted every country on the pooled multi-country survey data, now each country fitted on its own survey data. 
* Include ages 45-49 in `lor_30to49`. Previously a typo in the age-group filter (`Y045_49` instead of `Y045_049`) dropped 45-49 year olds from the 30-49 regression. `lor_15to29` is unchanged.
* Always estimate the `sexpaid12m_id` LOR. Previously `across(nosex12m:all)` skipped it whenever that column came after `all`, leaving it `NA` in many countries.
* Fix headline incidence category labels on the "Country plots I" (G2, M2) and "District outputs" (F2, K2) tabs of the SHIPP workbook template. These still used the pre-0.0.8 thresholds (0.3 / 1 / 3 per 100 PY) instead of 0.2 / 0.5 / 2, so they could disagree with the colour coding and the PSE category counts.
* Remove leftover MWI demo data from the SHIPP workbook template ("All outputs - F", "All outputs - M" and "Naomi outputs" data rows, and the "District outputs" area selector). Rows the R writer did not overwrite, in countries with fewer rows than MWI, stayed in generated workbooks.

# naomi.resources 0.0.8

* Update excel workbook with new incidence categories
* Update Country model tab with 2025 survey update
* Add in SRB survey year on Country Model tab
* Update SAE sexual risk behaviour model using subnational boundaries for 2025 UNAIDS HIV estimates (CY2024Q4) + inclusion of all available SRB surveys
* Year for SRB results now pulled in from "Model inputs" tab in the SHIPP wb template. Year set to year of most recent survey with SRB data and to 2018 for countries where most recent SRB survey is older that 2018.
* Add function to extract SRB survey year from SHIPP wb template.

# naomi.resources 0.0.7

* Update with new excel workbook, KP subpopulation now in hidden tab.
* Update to 2024 Goals estimates

# naomi.resources 0.0.6

* Update with new excel workbook, KP subpopulation now in hidden tab.
* Update to 2023 Goals estimates

# naomi.resources 0.0.5

* Update with SAE sexual risk behaviour model using subnational boundaries for 2024 UNAIDS HIV estimates process + inclusion of THISS survey. 


# naomi.resources 0.0.4

* Add GOALS-RSM estimates for KP PSEs and prevalence.
* Rename agyw tool -> SHIPP (Sub-national HIV estimates In Priority Populations) tool.
