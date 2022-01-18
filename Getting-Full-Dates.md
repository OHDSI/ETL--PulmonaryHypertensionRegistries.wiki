<!-- Problem of dates imputation
Why does the CDM require full dates?
Different people impute dates (during ETL) and perform analysis - can cause incorrect conclusions  -->

The CDM requires full dates for events. Although it is not explicitly stated, setting date fields as required and being of date type comprise the need for complete dates. This is somewhat different from other data models, like SDTM, where incomplete and partial dates are allowed. Regarding the conversion process, such a full date requirement demands that incomplete and partial dates be handled in the ETL. Records with such problematic dates can be either dropped or imputed.

There is no need to say that this step can tremendously affect scientific results. While the first option tempts by its easiness, it can lead to a substantial data loss which is not permissible for small datasets common for PH registries. At the same time, the second option is not as straightforward as the first one. Moreover, it may mislead researchers, giving them a false feeling of completeness of the data since teams that perform ETL often do not analyze data for scientific purposes. Anyway, we believe date imputation is worth the effort it takes since it saves valuable information destined to be lost, and if it is well documented, it will not mislead researchers.

## General approach for date imputation

The main principle we recommend following is to keep an original date in the CDM data. It can be useful to trace back to the source dates for resolving some data issues. This may also help when a researcher has a different view on how dates should be imputed.

Secondly, it is always good to follow instructions for dates imputation for the particular PH registry if they are available. They can be found in documentation like statistical analysis plans (SAPs), study protocols, etc.

Lastly, all the source documentation and tables should be carefully inspected for clues about when any given event happened. For example, lots of patient information is captured at the baseline visit. There might be some relative time points, i.e., something happened since the last visit, etc. 
