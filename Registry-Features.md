## Multiple sources
Sometimes a registry is formed by several sources that come from different case report forms. In such cases, different CRF forms should be handled differently during ETL so that no peculiarity is missed.


## Type concepts
Type concepts indicate the provenance of a record in the OMOP CDM. [32809 - Case Report Form](https://athena.ohdsi.org/search-terms/terms/32809) and [32879 - Registry](https://athena.ohdsi.org/search-terms/terms/32879) can be used as type concepts for registry data.  


## Qualifiers and linked facts
Registry data (as well as, clinical trials data) abounds in qualifiers and interlinked facts, like seriousness and causality for adverse events, pre- and postexercise lab data, etc. To find out how to store such data, see [How to Link Facts](https://github.com/OHDSI/ETL--PulmonaryHypertensionRegistries/wiki/How-to-link-facts) chapter.


## Negative and unknown events
In clinical trials and registries, it is common to store 'negative' events that have not been done or have not occurred. However, it is not the case for the OMOP CDM. The CDM handles 'negative' events differently because of the observation period. If there is no record of an event during this time, this event is considered absent. Nevertheless, this statement should not be extrapolated for 'negative' events outside the observation period. Although such an approach is refined for observational studies, it cannot satisfy the needs of researchers who work with registries and clinical trial data. Thankfully, the [Athena](https://athena.ohdsi.org/) concept set allows us to store 'negative' events if there are strong use cases for them.   

All 'negative' events disregarding their source domains are stored in the Observation table. If there is a valid standard concept summarizing the absence of an event, then it should be used, i.e., 44811030 - No history of deep vein thrombosis, 45763681 - No history of depression, etc. If there is no such concept, the event itself is stored as value as concept id with the observation concept id among the following:  [40481925 - No history of clinical finding in subject](https://athena.ohdsi.org/search-terms/terms/40481925), [4166732 - No history of procedure](https://athena.ohdsi.org/search-terms/terms/4166732), or [4032324 - No history of](https://athena.ohdsi.org/search-terms/terms/4032324).  

For 'Unknown' events, the idea proposed above is valid. Among Athena offerings for observation concept id the following concepts worth considering: [4270455 - Procedure status unknown](https://athena.ohdsi.org/search-terms/terms/4270455), [4287024 - Medical history unknown](https://athena.ohdsi.org/search-terms/terms/4287024).
