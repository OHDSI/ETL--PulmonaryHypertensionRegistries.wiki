## Pre- and Post-Coordination
Storing the information as a code that represents a single unique concept does not always convey all the information necessary for clinical care, population management, and research. The data modeling methods applied to address the issue are Pre- and Post-coordination. These approaches either provide the usage of complex structures (Post-coordination) or explicit all-in-one entities (Pre-coordination) to cover the source semantics.

Read more about it [here](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling).


## PH classification
Pulmonary hypertension with all its clinical complexity resulted in development of several ways to recognize and reflect the relevant clinical entities in schemas, called classifications. Design principles, internal ontological crosswalks for most prominent classifications are described in detail in [the respective chapter](https://github.com/OHDSI/ETL--PulmonaryHypertensionRegistries/wiki/PH-terminology-and-Its-Mapping-to-Standard-Vocabulary).


## Death
<!--
relation to the PH/PAH can be written as a flag in the source, i.e. PAHREL = 'Y', in this case cause can be populated with hardcoded concept id = 4013643 - Pulmonary arterial hypertension -->
For PH registries, it is crucial to know if death was related to the study disease, in our case to pulmonary hypertension, or not. This fact can be captured in the source dataset along with other causes of death, often as a flag value (i.e., PHREL or PAHREL equals to 'Y' or 1), whereas the granular cause of death is stored in a different column or table. Generally, it is worth carefully inspecting all the source tables for causes of death since they can be scattered across several tables. For example, in SDTM, cause of death can be found in Death Details domain and/or in Disposition Events with appropriate DSTERM, Adverse Events with AEOUT = 'FATAL', and Supplementary domains, i.e., SUPPDS, etc.   

So in the ultimate case, a patient can have more than two causes of death (i.e., a relation to the PH and a granular condition resulting in death). Here we recommend adding as many records to the death table for a person as needed to keep all the details. The date of death, in this case, should be the same for all records for this patient.  

Obviously, there is no reason for storing source records indicating only a fact of death without a reason for it if there is also a record with the reason. In such cases the latter should go into the CDM. Alternatively, if the only information available is that a particular patient died sometime, this should be taken into the CDM.
