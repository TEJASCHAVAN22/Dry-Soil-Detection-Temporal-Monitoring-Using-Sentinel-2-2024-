# Dry Soil Detection (Sentinel-2) — README

Last updated: 2025-12-26  
Author: TEJASCHAVAN22

## Introduction
This Google Earth Engine (GEE) script detects and visualizes "dry soil" in a user-defined Area of Interest (AOI) using Sentinel-2 imagery for a specified date range. The script computes a simple dry-soil mask per image using a band-expression, aggregates results into 5-day intervals to produce a time series of mean dry-soil values, displays a line chart and median dry-soil image on the map, and exports a final raster to Google Drive.

## Aim
To identify temporal changes in dry-soil occurrence for a chosen administrative unit (filtered by `dt_code`) using Sentinel-2 imagery and to produce a 5-day interval time-series of mean dry-soil values plus a median dry-soil image for mapping and further analysis.

## Objectives
- Load and limit Sentinel-2 imagery to an AOI and date range.
- Create a per-image dry-soil band using a threshold expression.
- Aggregate the dry-soil band into 5-day time intervals and compute mean dry-soil values.
- Visualize results as a line chart and a map layer (median dry-soil mask).
- Provide an exportable product (image exported to Google Drive) for offline use.

## Method
1. AOI: a FeatureCollection asset is loaded and filtered by `dt_code` (example: `531`).
   - In the script: `projects/gee-trial2/assets/Shapfile/WMH_Distric` and `.filter(ee.Filter.eq('dt_code', 531))`
2. Sentinel-2 ImageCollection:
   - Collection used: `COPERNICUS/S2`
   - Filters: bounds (AOI), date range (`2024-01-01` to `2024-12-31`), cloud cover `< 10%`.
   - Selected bands: `B1`, `B2`, `B4`, `B5` (note below about band choice).
3. Dry-soil detection:
   - A derived band `DS` is created per image using the expression:
     `swir1 > blue && red > 0.05`
     where `blue = B2`, `red = B4`, `swir1 = B5` (script uses B5 as swir1).
   - The expression produces a binary/boolean mask (true/false) and is added as a band named `DS`.
4. 5-day interval aggregation:
   - Create sequence of 5-day interval start dates from start to end date.
   - For each interval, filter the DS-enabled image collection to that period and compute mean DS over the AOI via `reduceRegion` (mean of `DS`).
   - Build a FeatureCollection of interval records with properties `date` and `mean_DS`.
5. Visualization:
   - A line chart (ui.Chart) plots `mean_DS` vs `date` with a 5-day interval.
   - A median image of the `DS` band across the year is computed and added to the map with palette `['red', 'orange']`.
   - A legend UI is created and added to the map.
6. Export:
   - Optional export to Google Drive using `Export.image.toDrive` with `scale: 10`, region set to AOI, and file name `Dry_Soil_Mask_Sentinel2`.

## Analysis & Interpretation
- The `mean_DS` value per interval represents the fraction/mean of pixels classified as dry-soil (value true or 1) over the AOI.
- Higher `mean_DS` indicates larger area proportion flagged as dry-soil for that interval.
- The median `DS` image visualizes persistent dry-soil across the whole period.
- Use the chart to detect seasonal patterns, abrupt changes (e.g., irrigation, rainfall), or long-term trends.

Caveats and recommendations:
- Band selection: Sentinel-2 "SWIR1" is typically B11 (centered at ~1610 nm). The provided script uses `B5` (a red-edge band ~705 nm) as `swir1`. For better dry-soil detection consider using `B11` (and/or `B12`) if your analysis requires SWIR sensitivity. If switching bands, add/select `B11` in the ImageCollection select list.
- Cloud masking: The script filters by `CLOUDY_PIXEL_PERCENTAGE < 10`, but this is a scene-level property and not a per-pixel cloud mask. For more accurate results, apply a per-pixel cloud mask (e.g., Sentinel-2 QA60 band, or the S2 Cloud Probability dataset) before computing dry-soil.
- Scale and resolution: The script uses `reduceRegion` with `scale: 30` while Sentinel-2 has native 10 m (B2/B4) and 20 m (B5/B11) bands. Use `scale: 10` if all bands used are 10 m or choose 20/10 depending on bands used and your application.
- Boolean vs numeric: The `DS` expression currently yields booleans which are interpreted as 0/1 when averaged. Validate thresholds (for example, `red > 0.05`) for your region and seasons; these may need tuning.
- Temporal sampling: 5-day intervals are created; ensure adequate imagery coverage for each interval. Intervals with no images return `mean_DS: null` in the time series.

## Output
- Map layers (in GEE Code Editor):
  - "Dry Soil Mask" (median DS image clipped to AOI).
  - Legend panel showing colors for "Non-Dry Soil" and "Dry Soil".
- Chart:
  - "Mean Dry Soil Index (5-Day Interval)" — line chart printed to the GEE Console.
- Export:
  - Google Drive file: `Dry_Soil_Mask_Sentinel2` (as configured in `Export.image.toDrive`).
- Data table:
  - The `timeSeries` FeatureCollection contains features with properties:
    - `date` (interval start)
    - `mean_DS` (mean dry-soil value or null)

## How to use / Quick Start
1. Open the Google Earth Engine Code Editor: https://code.earthengine.google.com/
2. Create or update your AOI asset and note its asset path. Replace the AOI path in the script if needed:
   - Current example: `projects/gee-trial2/assets/Shapfile/WMH_Distric`
3. Update the `dt_code` filter to the district code you want, or replace the AOI filtering code with a different geometry selection.
4. Paste the provided script into the Code Editor.
5. (Optional) Modify date range, cloud threshold, or band selection as described in "Analysis & Interpretation".
6. Run the script to visualize the map, chart, and export the image to Drive.

## Suggested Improvements
- Replace `B5` with `B11` (or include `B11`) for a true SWIR1-based test:
  - e.g., `.select(['B2','B4','B11', ...])` and update expression to use `B11`.
- Implement a cloud mask using the Sentinel-2 QA band or the S2 cloud probability dataset.
- Use morphological filters or connected-component analysis to remove isolated noise pixels.
- Validate dry-soil results with ground truth or high-resolution imagery where available.
- Save the `timeSeries` FeatureCollection as a CSV (Export.table.toDrive) for external time-series analysis.

## References
- Google Earth Engine: https://earthengine.google.com/
- Sentinel-2 (COPERNICUS/S2) dataset in GEE: https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S2
- Copernicus Open Access Hub / Sentinel missions: https://scihub.copernicus.eu/ (for background)
- Best practices for Sentinel-2 processing (cloud masking, band usage): see Earth Engine docs and community recipes.

## 🏆 Author

Tejas Chavan  
* GIS Expert at Government Of Maharashtra Revenue & Forest Department  
* tejaskchavan22@gmail.com  
* +91 7028338510  
  - Add an export of the `timeSeries` as CSV.
  - Create a short usage guide with annotated code lines.
  
