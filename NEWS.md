# epiparameterDB (development version)

## New features

* Three new parameter types have been added to the `epi_name` enum in the data dictionary (`data_dictionary.json`): `"basic reproduction number"`, `"asymptomatic proportion"` and `"presymptomatic transmission proportion"`.

* 30 new entries have been added to the database (`parameters.json`). These cover:
    * Offspring distributions (joint basic reproduction number and dispersion) for COVID-19 wild-type, Alpha and Delta, MERS, influenza A(H5N1) and influenza A(H7N7).
    * Basic reproduction numbers, where no joint estimate with the dispersion parameter was available, for Ebola Sudan, Marburg, and influenza A(H1N1)pdm, A(H2N2), A(H3N2) and A(H7N9).
    * Asymptomatic proportions for COVID-19, SARS, MERS, Ebola, Marburg, influenza A(H5N1) and influenza A(H1N1)pdm.
    * Presymptomatic transmission proportions for COVID-19 wild-type, Alpha, Delta and Omicron, and MERS.

* The database now contains its first entries for the SARS-CoV-2 Alpha, Delta and Omicron variants as separate pathogens.

## Bug fixes

* None

## Deprecated and defunct

* None

# epiparameterDB 0.1.0

This is the first minor release of the `{epiparameterDB}` R package. It contains the epidemiological parameter database originally part of the `{epiparameter}` R package. 

## New features

* The first release contains the parameter database (`parameters.json`) from the `{epiparameter}` package v0.3.0. 
* Functionality to read the JSON file (`parameters.json`), render the database as a vignette (`database.Rmd`), and validate the JSON database with a data dictionary (`data_dictionary.json`) using a GitHub actions workflow (`validate-json.yaml`) have been copied from the original `{epiparameter}` implementation.

## Bug fixes

* None

## Deprecated and defunct

* None
