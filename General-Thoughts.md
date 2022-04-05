Ideally, an ETL translates the source data into a target data module as accurately as possible without any data loss or alteration. However, it is not possible in practice since data cleaning is always happening to some extent.

Generally, in the ETL, we recommend dropping only records that a researcher would have dropped anyway (according to SAP, protocol, etc., or CDM restrictions, i.e., absence of patient identifier) and keeping all others. We do not correct errors in the lab results (delegating this to the researcher), except blunders and incomplete results, substituted with NULLs. The latter lets us keep the fact that a measurement was taken, although the result of that measurement is not available. To sum up, the data cleaning principle is to be transparent for the researcher without significant alteration of the source data.


## CDM version
Currently, three CDM versions, [5.3](https://ohdsi.github.io/CommonDataModel/cdm53.html), [5.4](https://ohdsi.github.io/CommonDataModel/cdm54.html), and [6.0](https://ohdsi.github.io/CommonDataModel/cdm60.html), are available as candidates for conversion. However, v6.0 is not fully supported by the OHDSI tools, and it is not ready for mainstream use.

Which version you use (v5.3 or v5.4) will be based upon the version of the target harmonization dataset, i.e., if you already have several datasets converted to v5.3, there is no sense in converting a new one to v5.4 and vice versa.

If you are starting building your harmonization project, we would recommend picking v5.4, since:
* it is the latest version
* changes between these two versions are not huge (they can be found [here](https://ohdsi.github.io/CommonDataModel/cdm54Changes.html))
* it is not tremendously complicated to create a downgrade converter from v5.4 to v5.3 by using, for example, [views](https://en.wikipedia.org/wiki/View_(SQL))
* if a source PH registry is multinational, v5.4 is handy since it has the country fields in the [location](https://ohdsi.github.io/CommonDataModel/cdm54.html#LOCATION) table


## Patient-Centricity
The CDM is a [patient-centric](https://ohdsi.github.io/TheBookOfOhdsi/CommonDataModel.html#model-Conv) model, so the person table is essential. Here are some aspects worth paying attention to.

One working on harmonization projects should always keep in mind that person source value should be unique across all aggregated datasets. If source datasets are in SDTM, unique subject identifiers (USUBJID) are preferred over just subject identifiers (SUBJID). If source data are in a different format, the idea of USUBJID is easily adjustable and transferable - use a combination of a study identifier and a unique patient identifier within the study as a person source value.     

Among mandatory person attributes, year of birth should be of top priority. However, sometimes in the source data, explicit patient's year of birth is absent, but age is present instead. In such cases, a year of birth should be calculated based on age and some reference date. This reference date can be when informed consent was signed, the first dose of a study drug was administered, a baseline visit occurred, etc. If you are dealing with SDTM, you can use an explicit subject reference date (RFSTDTC) if it is present in the Demographics domain.    

We recommend substituting original un-mappable values with some generic ones for race and ethnicity. This will allow you to do some analysis based on source values rather than concept ids since the latter is 0. For example, one dataset can have 'Mixed' or 'Mixed race' as a value for the race, the other - '2 or more races', etc. This type of race is non-standard and thus cannot be populated in race_concept_id. In this case, it makes sense to substitute original values with one, let us say 'MIXED', and put it into race_source_value. This will allow you to pick all mixed raced patients out for analysis from all studies without writing complex regular expressions. In such a manner, 'OTHER' and 'UNSPECIFIED' categories for races and ethnicities can be created if it adds value for analysis.
