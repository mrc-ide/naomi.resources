# naomi.resources 0.0.9

* Fix SRB prevalence log odds ratios (`prevalence_lor.csv`) being identical across countries. Previously the generating script fitted every country on the pooled multi-country survey data, so all countries except ZAF shared one set of LORs; now each country is fitted on its own survey data, falling back to pooled data where a country has no usable rows, and for CAF, BEN and ZWE, and ZAF and GMB men, where per-country fits are unstable.
* Include ages 45-49 in `lor_30to49`. Previously a typo in the age-group filter (`Y045_49` instead of `Y045_049`) dropped 45-49 year olds from the 30-49 regression. `lor_15to29` is unchanged.
* Always estimate the `sexpaid12m_id` LOR. Previously `across(nosex12m:all)` skipped it whenever that column came after `all`, leaving it `NA` in many countries.
* Use the pooled LOR for a country, sex, risk group and age band with no survey rows, or where every prevalence estimate is 0 or every one is 1. These have infinite log odds, so the per-country fit gave `NA` or |LOR| of about 20. This affects 47 values: 46 `sexpaid12m_id` and COG male `sexcohab_id` 15-29 (no HIV-positive cohabiting men aged 15-29 in COG2009AIS).
* Update the SAE sexual risk behaviour results (`{female,male}_best-3p1-multi-sexbehav-sae.csv`) and `prevalence_lor.csv` for 34 countries and SSA from the hivtools-analysis SHIPP SAE tasks (git `9f44922`; `sae_differentiate` female `20261212-031233-53a5815a`, male `20261212-133430-345e2066`). Survey inputs are from hivtools-data (pooled packet `20261211-130959-1f4c4c13`): 131 surveys with data, up from 121. New surveys: CMR2024PHIA, COD2024PHIA, ETH2024DHS, GIN2024DHS, MLI2001DHS, MLI2012DHS, MLI2018DHS, MWI2024DHS, RWA2025DHS and ZMB2024DHS. Renamed to match survey dates: SWZ2017PHIA to SWZ2016PHIA, TZA2016PHIA to TZA2017PHIA, UGA2016PHIA to UGA2017PHIA. The model now uses the intended PC prior on the random-effect precisions; the previous code passed the prior name incorrectly (`prec = "pc.prec"`), so INLA used its default loggamma(2.5, 0.01). ZAF `prevalence_lor.csv`, which is the pooled LOR for both sexes, is updated to the new pooled values; ZAF SAE results are unchanged.
* Remove the ERI, GNB, GNQ and SSD SHIPP folders. They had no SAE results, so SHIPP could not run for them, and their LORs were only the pooled values.
* Update KP PSE counts (`fsw-pse`, `msm-pse`, `pwid-pse`) in `SSA/goals_results.csv` to UNAIDS hierarchy PSE proportions (26 Oct 2025) applied to WPP 2024 sex-matched 15-49 populations for 2024, aligning with the Prevention Needs Tool. Prevalence and new infections are unchanged.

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
