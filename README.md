This dataset provides the training and validation point samples, along with
accuracy assessment figures, used in a land use and land cover (LULC)
classification of the Alto Juruá region (Acre and Amazonas states, Brazil),
covering the years 2018-2024.

The classification was produced with a Random Forest machine learning model
applied over an Earth observation data cube built from 16-day Brazil Data
Cube (BDC) composites, using the SITS package (Simões et al., 2021).
Accuracy assessment followed design-based good practices: the stratified
estimator of Olofsson et al. (2014) for 2018-2023 and the ratio estimator of
Stehman (2014) for 2024 (see "Accuracy estimators" below).

The dataset is organized into three parts:
- TRAINING: point samples (ESRI Shapefile) used to train the classification
  model for each year.
- VALIDATION: independent reference point samples (ESRI Shapefile) used for
  accuracy assessment.
- VALIDATION_IMAGES: accuracy comparison charts and confusion matrices for
  each year, including three alternative classification experiments run for
  2024 (data cube composition, segmentation, and Self-Organizing Map).

All points use the SIRGAS 2000 geographic CRS (EPSG:4674). A classification
key (PDF) describing each of the 12 land use/land cover classes (visual
interpretation criteria: shape, tone, texture, border, context and temporal
behavior) is included in every folder.

This dataset is part of an ongoing Master's thesis at the National Institute
for Space Research (INPE), Brazil, and has not yet been published in a
journal or conference.

## Accuracy estimators

- 2018-2023: stratified estimator of Olofsson et al. (2014), with the map
  classes as strata.
- 2024: ratio estimator of Stehman (2014), with strata defined by the
  concordance among three segmentations (sampling frame and sample of the
  record https://doi.org/10.5281/zenodo.24203623).

The accuracy images in VALIDATION_IMAGES show these values. The confusion
matrices show the number of validation points, which does not depend on the
estimator.

## Zenodo

The same samples are archived on Zenodo:
https://doi.org/10.5281/zenodo.22759288 (version 1.1.1; the record page lists
the later versions).

## Version history

- 2.0.0: the 2018 validation points were replaced by a new stratified random
  sample (1,700 points) drawn on the final 2018 map, and the 2018 accuracy
  images were updated accordingly.
- 2.0.1: the classification key (PDF) is the complete version (6 pages); the
  2024 accuracy images show the values of the ratio estimator of Stehman
  (2014). The training points and the validation points of 2019-2024 are
  unchanged.

## References

Olofsson, P., Foody, G. M., Herold, M., Stehman, S. V., Woodcock, C. E., and
Wulder, M. A. (2014). Good practices for estimating area and assessing
accuracy of land change. Remote Sensing of Environment, 148, 42-57.

Simoes, R., Camara, G., Queiroz, G., Souza, F., Andrade, P. R., Santos, L.,
Carvalho, A., and Ferreira, K. (2021). Satellite Image Time Series Analysis
for Big Earth Observation Data. Remote Sensing, 13(13), 2428.

Stehman, S. V. (2014). Estimating area and map accuracy for stratified random
sampling when the strata are different from the map classes. International
Journal of Remote Sensing, 35(13), 4923-4939.
