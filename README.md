# ForAct Database
Welcome to the general repository for the ForAct database. Resources related to project development will be posted here as they are generated. Code and a beta version of the database to be released in Fall 2027

# AGU Fall Meeting 2026
### Check out our poster here: https://github.com/American-Forests/ForAct/blob/main/AGU_2026_Poster.pdf
### There are lots of additional details which we could not fit on our poster. Here are some FAQs covering content we did not have room for:  
Q: What model/algorithm are you using for your classification? 

A: We are using a Gradient Boosted Machine algorithm from the XGBoost Python library. Classification is not assigned based on raw plurality vote (e.g., highest class probability wins), but rather an adjusted version, which accounts for the relative weight/occurrence of the class in our calibration dataset. This allows us to perform an a-priori "tuning" of the model to help control the inherent tradeoff in precision and recall.
 
Q: How are you preprocessing your Landsat data?

A: The Landsat data we are using in the project come from the Landsat 5/7/8/9, Level 2, Collection 2, Tier 1 datasets on Google Earth Engine (e.g., https://developers.google.com/earth-engine/datasets/catalog/LANDSAT_LT05_C02_T1_L2). These data are already atmospherically corrected and represent surface reflectance. To further preprocess the data, we apply the QA bands to mask out any pixels of suspected clouds, cloud shadows, snow/ice, cirrus, or water. Next, we convert the raw DN to percent reflectance, and discard any values >100% or <0%. Finally, for each pixel we find a seasonal medoid from all the scenes captured during that growing season (June 1 - September 30). The seasonal medoid is calculated as the individual observation that minimizes the sum of the squared difference in values for Red, Green, NIR, SWIR1 and SWIR2 from the median value across all scenes for that season. This gives us a single composite value for each pixel for each year. 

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
    - Forest Type, based on the 2014 version of TreeMap

Q: How are the metrics (accuracy, precision, recall, leak rate, macro vs overall) listed on your poster defined?
- Accuracy = $`\frac{\text{Correct Predictions}}{\text{Total Predictions}}`$ = $`\frac{\text{True Positives + True Negatives}}{\text{True Positives + True Negatives + False Positives + False Negatives}}`$
- Precision = $`\frac{\text{Correct Predictions for a Class}}{\text{Total Predictions for a Class}}`$ = $\frac{True Positives}{True Positives + False Positives}$
- Recall = $`\frac{\text{Correct Predictions for a Class}}{\text{Total Occurrences of a Class}}`$ = $\frac{True Positives}{True Positives + False Negatives}$
- Leak Rate: Rate of "No Disturbance" observations incorrectly classified as belonging to the "Natural" or "Management" superclass
- Overall (superclass level) statistics: The results from each subclass level statistic aggregated to the superclass level. Effetely weights each subclass by number of obervations
- Macro (subclass level) statistics: Either the statistic at the subclass level or when aggregated to the superclass given equal weight to each subclass regardless of number of obervations


Q: What is the source of the datasets listed on your poster?

A:

Q: Why did you choose to look at CONUS and why did you choose years from 2000-2024?

A:
