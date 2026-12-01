# ForAct Database
Welcome to the general repository for the ForAct database. Resources related to project development will be posted here as they are generated. Code and a beta version of the database to be released in Fall 2027

# AGU Fall Meeting 2026
### Check out our poster here: https://github.com/American-Forests/ForAct/blob/main/AGU_2026_Poster.pdf
### There are lots of additional details which we could not fit on our poster. Here are some FAQs covering content we did not have room for:  
Q: What model/algorithm are you using for your classification? 

A: We are using a Gradient Boosted Machine algorithm from the XGBoost Python library. Classification is not assigned based on raw plurality vote (e.g., highest class probability wins), but rather an adjusted version, which accounts for the relative weight/occurrence of the class in our calibration dataset. This allows us to perform an a-priori "tuning" of the model to help control the inherent tradeoff between precision and recall.
 
Q: How are you preprocessing your Landsat data?

A: The Landsat data we are using in the project come from the Landsat 5/7/8/9, Level 2, Collection 2, Tier 1 datasets on Google Earth Engine (e.g., https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LT05_C02_T1_L2). These data are already atmospherically corrected and represent surface reflectance. To further preprocess the data, we apply the QA bands to mask out any pixels of suspected clouds, cloud shadows, snow/ice, cirrus, or water. Next, we convert the raw DN to percent reflectance, and discard any values >100% or <0%. Finally, for each pixel we find a seasonal medoid from all the scenes captured during that growing season (June 1 - September 30). The seasonal medoid is calculated as the individual observation that minimizes the sum of the squared difference in values for Red, Green, NIR, SWIR1 and SWIR2 from the median band values across all scenes for that season. This gives us a single composite value for each pixel for each year. 

Q: Can you list all the predictors used in your model?

A: Our base model contains 127 predictor values, from four different data sources: 
 - Landsat (113 total predictors)
    - Annual values: relative difference ((T<sub>+1</sub> - T<sub>-1</sub>)/T<sub>-1</sub>) in Red, Green, Blue, NIR, SWIR1, SWIR2, NBR, NDMI, NDSI, NDVI, and TCW
    - Focal stats: mean, SD, and range of annual relative difference in NBR, NDMI, SWIR1, and TCW taken at windows of 3, 5, 7, and 9 pixels around the focal pixel
    - Temporal stats: pre-event mean, post-event mean, difference in pre- and post-event mean, maximum year-over-year drop, pre-event slope, and post-event slope in NBR, NDMI, NDVI, SWIR1, SWIR2, and TCW, taken at +/- 3 years of the focal year
 - CTrees 100m Above Ground Biomass (AGB) dataset (9 total predictors)
    - Annual values: relative difference ((T<sub>+1</sub> - T<sub>-1</sub>)/T<sub>-1</sub>) in AGB
    - Temporal stats: pre-event mean, post-event mean, difference in pre- and post-event mean, maximum year-over-year drop, pre-event slope, and post-event slope in AGB, taken at +/- 3 years of the focal year
 - USGS 3D Elevation Program (4 total predictors)
    - Slope, elevation, and aspect (decomposed into northness and eastness) from the most recent available data
 - Forest Inventory and Analysis TreeMap (1 predictors)
    - Forest Type, based on the 2022 version of TreeMap

Q: How are the metrics (accuracy, precision, recall, leak rate, macro vs overall) listed on the poster defined?
- Accuracy = $`\frac{\text{Correct Predictions}}{\text{Total Predictions}}`$ = $`\frac{\text{True Positives + True Negatives}}{\text{True Positives + True Negatives + False Positives + False Negatives}}`$
- Precision = $`\frac{\text{Correct Predictions for a Class}}{\text{Total Predictions for a Class}}`$ = $\frac{\text{True Positives}}{\text{True Positives + False Positives}}$
- Recall = $`\frac{\text{Correct Predictions for a Class}}{\text{Total Occurrences of a Class}}`$ = $\frac{\text{True Positives}}{\text{True Positives + False Negatives}}$
- Leak Rate: Rate of "No Disturbance" observations incorrectly classified as belonging to the "Natural" or "Management" superclass
- Overall (superclass level) statistics: The results from each subclass level classification, aggregated to the superclass level. Effectively weights each subclass by number of observations
- Macro (subclass level) statistics: Statistic calculated at the subclass level, then aggregated to the superclass level, giving equal weight to each subclass regardless of number of observations

Q: What is the source of the datasets listed on your poster?
- Predictors: 
  - Landsat 5/7/8/9, Level 2, Collection 2, Tier 1 datasets (https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LT05_C02_T1_L2; https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LE07_C02_T1_L2; https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC08_C02_T1_L2: https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LC09_C02_T1_L2)
  - CTrees 100m Above Ground Biomass (https://registry.opendata.aws/ctrees-agb-100m-global/)
  - USGS 3D Elevation Program, National Elevation Dataset 1 arc-second (https://data.usgs.gov/datacatalog/data/USGS:35f9c4d4-b113-4c8d-8691-47c428c29a5b))
  - Forest Invintory and Analysis TreeMap (https://research.fs.usda.gov/firelab/products/dataandtools/treemap-tree-level-model-united-states-forests)
  - EPA Level III Ecoregions (https://www.epa.gov/eco-research/level-iii-and-iv-ecoregions-continental-united-states)
- Disturbance data (Cal/Val):
  - Landfire Annual Disturbance Data (https://www.landfire.gov/disturbance/annualdisturbance)
  - USDA Forest Service Forest Activity Tracking System (FACTS) (https://data.fs.usda.gov/geodata/edw/edw_resources/meta/Actv_CommonAttribute_PL_Region01.xml)
  - Treatment and Wildfire Interagency Geodatabase (TWIG) Treatment Index (https://reshapewildfire.org/resources/twig-data-resources/)
  - Monitoring Trends in Burn Severity (MTBS) (https://burnseverity.cr.usgs.gov/direct-download)
  - Rapid Assessment of Vegetation Condition after Wildfire (RAVG) (https://burnseverity.cr.usgs.gov/ravg/data-access)
  - USDA Forest Service Insect and Disease Surveys (IDS) (https://www.fs.usda.gov/science-technology/data-tools-products/fhp-mapping-reporting/detection-surveys)
  - Hanson et al. (2013) Global Forest Change (https://storage.googleapis.com/earthenginepartners-hansen/GFC-2025-v1.13/download.html)

Q: Why did you choose to look at CONUS and why did you choose years from 2000-2024?

A: We chose to restrict this analysis to CONUS due to limited satellite coverage in AK, and the unique forest types and disturbance regimes present in HI and the US territories. In addition, we chose to cover years from 2000-2024 so that the ForAct database could be used to establish a long-term baseline/average of forest management and disturbance. Hindcasting back to 2000 means that our model relies on Landsat data, which are temporally consistent, but have lower resolution than many of the latest genoration sensors/platforms. For more contemporary years (e.g., 2018+) we plan to supplement these data with embeddings from foundation models, which leverage higher (temporal, spectral, and spatial) resolution sensors.
