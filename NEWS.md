# epiparameterDB (development version)

* Corrected three COVID-19 entries from Linton et al. (2020), <https://doi.org/10.3390/jcm9020538>: the upper limit of the mean incubation period with right truncation, and the summary statistics of onset to hospitalisation (gamma, deceased cases) and of hospitalisation to death (Weibull).

# epiparameterDB 0.1.0

This is the first minor release of the `{epiparameterDB}` R package. It contains the epidemiological parameter database originally part of the `{epiparameter}` R package. 

## New features

* The first release contains the parameter database (`parameters.json`) from the `{epiparameter}` package v0.3.0. 
* Functionality to read the JSON file (`parameters.json`), render the database as a vignette (`database.Rmd`), and validate the JSON database with a data dictionary (`data_dictionary.json`) using a GitHub actions workflow (`validate-json.yaml`) have been copied from the original `{epiparameter}` implementation.

## Bug fixes

* None

## Deprecated and defunct

* None
