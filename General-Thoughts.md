## CDM version
Currently, three CDM versions, [5.3](https://ohdsi.github.io/CommonDataModel/cdm53.html), [5.4](https://ohdsi.github.io/CommonDataModel/cdm54.html), and [6.0](https://ohdsi.github.io/CommonDataModel/cdm60.html), are available as candidates for conversion. However, v6.0 is not fully supported by the OHDSI tools, and it is not ready for mainstream use.

Which version you use (v5.3 or v5.4) will be based upon the version of the target harmonization dataset, i.e., if you already have several datasets converted to v5.3, there is no sense in converting a new one to v5.4 and vice versa.

If you are starting building your harmonization project, we would recommend picking v5.4, since:
* it is the latest version
* changes between these two versions are not huge (they can be found [here](https://ohdsi.github.io/CommonDataModel/cdm54Changes.html))
* it is not tremendously complicated to create a downgrade converter from v5.4 to v5.3 by using, for example, [views](https://en.wikipedia.org/wiki/View_(SQL))
* if a source PH registry is multinational, v5.4 is handy since it has the country fields in the [location](https://ohdsi.github.io/CommonDataModel/cdm54.html#LOCATION) table

<!-- ## Different sources
A registry can be formed from different sources. Different CRF forms should be handled accordingly  -->

## Patient
<!-- CDM is a patient-centric model. Race -->

<!-- ## Negative events
Events that have not been done or not occurred, etc. -->

## PH classification
<!-- Clinical classification to SDTM classification and to SNOMED concepts that are used in the OMOP CDM -->


## Death
<!-- Cause of death related to PH, why it is important -->
