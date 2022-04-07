## Pre- and Post-Coordination
Storing the information as a code that represents a single unique concept does not always convey all the information necessary for clinical care, population management, and research. The data modeling methods applied to address the issue are Pre- and Post-coordination. These approaches either provide the usage of complex structures (Post-coordination) or explicit all-in-one entities (Pre-coordination) to cover the source semantics.

Read more about it [here](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling).


## MedDRA
The data stored as The Medical Dictionary for Regulatory Activities ([MedDRA](https://www.meddra.org/)) terms are usually adverse events and medical history terms. The majority of classified terms are used to relate the medical events to specific drug or device exposures. Predominantly, these events are clinical findings and laboratory test abnormalities. The terms from the vocabulary are mapped to the appropriate OMOP standards by the following rules:


* Clinical events such as symptoms and signs, conditions and other clinical findings (excluding some allergic reactions) are mapped to explicit [pre-coordinated](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling#pre-coordination) OMOP entities, with  some cases of usage of independent [post-coordinated](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling#post-coordiantion) facts or 1-to-many mapping.
* Laboratory abnormalities, allergies are mapped to the [post-coordianted](https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling#post-coordiantion) pairs of events and its dependent attributive value (e.g. substance resulted in allergy, measurement result (high/low), dynamic (fluctuating/changing) or binary (presence/absence) attribute).

The most frequently utilized terms related to PH diagnosis and treatment are already a part of OMOP vocabulary with provided mappings to Standard. To look up and download the terms and mappings in [Athena](https://athena.ohdsi.org/search-terms/terms?vocabulary=MedDRA&page=1&pageSize=15&query=) the user has to be a [license owner](https://athena.ohdsi.org/vocabulary/list).

To look up the MedDRA mapping of the PH and related conditions click [here](https://github.com/OHDSI/ETL--PulmonaryHypertensionRegistries/wiki/PH-terminology-and-its-mapping-to-Standard-vocabulary#appendix-2---meddra-ph-codes-and-mapping-to-omop-standard-terms).

## WHODrug
The [WHO Drug](https://who-umc.org/whodrug/whodrug-global/) dictionary is an international classification of [medicines](https://en.wikipedia.org/wiki/Medicines) created by the WHO Programme for International Drug Monitoring and managed by the [Uppsala Monitoring Centre](https://en.wikipedia.org/wiki/Uppsala_Monitoring_Centre). Data sources may contain the drug [prescription ](https://who-umc.org/media/1547/29625.pdf)and administration information represented by these codes . However, the approach to ETL the data into OMOP is not established due to license issues yet.

## Free text concepts
The most common data elements originate from non-ontological sources and presented as free text values and/or their combinations. The data are usually describes the main diagnosis and its essential attributes such as:
* Diagnosis-defining or confirmatory  procedures and tests,
* medications used for treatment of PH and comorbid conditions,
* medical history (both personal and family),
* adverse events,
* data about causality, severity of events.

Examples of mapping can be found [here](https://github.com/OHDSI/ETL--PulmonaryHypertensionRegistries/wiki/PH-terminology-and-Its-Mapping-to-Standard-Vocabulary#mapping-from-ph-registries-to-omop-standard-vocabulary).

## PH-related terms in different Domains

According to OMOP conventions, different types of clinical facts should be reflected as events in appropriate Domains according to their mapping.

The tables below provide the examples of mappings performed on both MedDRA and free text source terms (excluding the PH diagnosis described [here](https://github.com/OHDSI/ETL--PulmonaryHypertensionRegistries/wiki/PH-terminology-and-Its-Mapping-to-Standard-Vocabulary)).


### Procedure


<table>
  <tr>
   <td>Source_vocabulary
   </td>
   <td>Source_code
   </td>
   <td>Source_code_description
   </td>
   <td>target_entity_type
   </td>
   <td>target_concept_id
   </td>
   <td>target_concept_code
   </td>
   <td>target_concept_name
   </td>
   <td>target_concept_class_id
   </td>
   <td>target_domain_id
   </td>
   <td>target_vocabulary_id
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>Right heart catheterization
   </td>
   <td>Right heart catheterization
   </td>
   <td>event
   </td>
   <td>4223626
   </td>
   <td>40403005
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4223626">Catheterization of right heart</a>
   </td>
   <td>Procedure
   </td>
   <td>Procedure
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>CABG
   </td>
   <td>CABG
   </td>
   <td>event
   </td>
   <td>4336464
   </td>
   <td>232717009
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4336464">Coronary artery bypass graft</a>
   </td>
   <td>Procedure
   </td>
   <td>Procedure
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10011077
   </td>
   <td>Coronary artery bypass
   </td>
   <td>event
   </td>
   <td>4336464
   </td>
   <td>232717009
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4336464">Coronary artery bypass graft</a>
   </td>
   <td>Procedure
   </td>
   <td>Procedure
   </td>
   <td>SNOMED
   </td>
  </tr>
</table>



### Condition


<table>
  <tr>
   <td>Source_vocabulary
   </td>
   <td>Source_code
   </td>
   <td>Source_code_description
   </td>
   <td>target_eentity_type
   </td>
   <td>target_concept_id
   </td>
   <td>target_concept_code
   </td>
   <td>target_concept_name
   </td>
   <td>target_concept_class_id
   </td>
   <td>target_domain_id
   </td>
   <td>target_vocabulary_id
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10001720
   </td>
   <td>Allergic reaction to antibiotics
   </td>
   <td>event
   </td>
   <td>439224
   </td>
   <td>416098002
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/439224">Allergy to drug</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Observation
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>10001720
   </td>
   <td>Allergic reaction to antibiotics
   </td>
   <td>value
   </td>
   <td>1035150
   </td>
   <td>LA30299-4
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/1035150">Antibiotic</a>
   </td>
   <td>Answer
   </td>
   <td>Meas Value
   </td>
   <td>LOINC
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10014313
   </td>
   <td>Effusion pleural
   </td>
   <td>event
   </td>
   <td>254061
   </td>
   <td>60046008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/254061">Pleural effusion</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Condition
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>CHRONIC PLEURAL EFFUSION
   </td>
   <td>CHRONIC PLEURAL EFFUSION
   </td>
   <td>event
   </td>
   <td>254061
   </td>
   <td>60046008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/254061">Pleural effusion</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Condition
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10059296
   </td>
   <td>Intermittent headache
   </td>
   <td>event
   </td>
   <td>37016721
   </td>
   <td>712826000
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/37016721">Intermittent headache</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Condition
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>HEADACHES, INTERMITTENT
   </td>
   <td>HEADACHES, INTERMITTENT
   </td>
   <td>event
   </td>
   <td>37016721
   </td>
   <td>712826000
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/37016721">Intermittent headache</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Condition
   </td>
   <td>SNOMED
   </td>
  </tr>
</table>



### Drug


<table>
  <tr>
   <td>Source_vocabulary
   </td>
   <td>Source_code
   </td>
   <td>Source_code_description
   </td>
   <td>target_entity_type
   </td>
   <td>target_concept_id
   </td>
   <td>target_concept_code
   </td>
   <td>target_concept_name
   </td>
   <td>target_concept_class_id
   </td>
   <td>target_domain_id
   </td>
   <td>target_vocabulary_id
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>trandolapril|TRANDOLAPRIL||ORAL
   </td>
   <td>trandolapril|TRANDOLAPRIL||ORAL
   </td>
   <td>event
   </td>
   <td>1342439
   </td>
   <td>38454
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/1342439">trandolapril</a>
   </td>
   <td>Ingredient
   </td>
   <td>Drug
   </td>
   <td>RxNorm
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>TELMISARTAN|TELMISARTAN|MG|80
   </td>
   <td>TELMISARTAN|TELMISARTAN|MG|80
   </td>
   <td>event
   </td>
   <td>1317678
   </td>
   <td>316765
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/1317678">telmisartan 80 MG</a>
   </td>
   <td>Clinical Drug Comp
   </td>
   <td>Drug
   </td>
   <td>RxNorm
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>ADEMPAS 1 MG TAB||||1|1
   </td>
   <td>ADEMPAS 1 MG TAB|||
   </td>
   <td>event
   </td>
   <td>44506640
   </td>
   <td>1439896
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44506640">riociguat 1 MG Oral Tablet [Adempas]</a>
   </td>
   <td>Branded Drug
   </td>
   <td>Drug
   </td>
   <td>RxNorm
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>sildenafilo|SILDENAFIL||ORAL
   </td>
   <td>sildenafilo|SILDENAFIL||ORAL
   </td>
   <td>event
   </td>
   <td>1316262
   </td>
   <td>136411
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/1316262">sildenafil</a>
   </td>
   <td>Ingredient
   </td>
   <td>Drug
   </td>
   <td>RxNorm
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10062117
   </td>
   <td>Steroid therapy
   </td>
   <td>event
   </td>
   <td>4180039
   </td>
   <td>297279009
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4180039">Administration of steroid</a>
   </td>
   <td>Procedure
   </td>
   <td>Procedure
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>STEROIDS (UNKNOWN)|||||
   </td>
   <td>STEROIDS (UNKNOWN)|||||
   </td>
   <td>event
   </td>
   <td>4180039
   </td>
   <td>297279009
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4180039">Administration of steroid</a>
   </td>
   <td>Procedure
   </td>
   <td>Procedure
   </td>
   <td>SNOMED
   </td>
  </tr>
</table>



### Measurement


<table>
  <tr>
   <td>Source_vocabulary
   </td>
   <td>Source_code
   </td>
   <td>Source_code_description
   </td>
   <td>target_entity_ type
   </td>
   <td>target_concept_id
   </td>
   <td>target_concept_code
   </td>
   <td>target_concept_name
   </td>
   <td>target_concept_class_id
   </td>
   <td>target_domain_id
   </td>
   <td>target_vocabulary_id
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>OTHER SIGNS OF RIGHT HEART FAILURE: ELEVATED BNP OF 2,293 PG/ML
   </td>
   <td>OTHER SIGNS OF RIGHT HEART FAILURE: ELEVATED BNP OF 2,293 PG/ML
   </td>
   <td>event
   </td>
   <td>4307029
   </td>
   <td>390917008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4307029">Brain natriuretic peptide measurement</a>
   </td>
   <td>Procedure
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>OTHER SIGNS OF RIGHT HEART FAILURE: ELEVATED BNP OF 2,293 PG/ML
   </td>
   <td>OTHER SIGNS OF RIGHT HEART FAILURE: ELEVATED BNP OF 2,293 PG/ML
   </td>
   <td>value
   </td>
   <td>21498551
   </td>
   <td>LA25349-4
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/21498551">Elevation</a>
   </td>
   <td>Answer
   </td>
   <td>Meas Value
   </td>
   <td>LOINC
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>PCO2|MM/HG
   </td>
   <td>Partial Pressure Carbon Dioxide|MM/HG
   </td>
   <td>event
   </td>
   <td>4099545
   </td>
   <td>25284008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4099545">Carbon dioxide measurement, partial pressure</a>
   </td>
   <td>Procedure
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10071033
   </td>
   <td>Walking distance test
   </td>
   <td>event
   </td>
   <td>4012948
   </td>
   <td>165263003
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4012948">Walking distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10071032
   </td>
   <td>Walking distance test abnormal
   </td>
   <td>event
   </td>
   <td>4012948
   </td>
   <td>165263003
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4012948">Walking distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>SIXMW106
   </td>
   <td>SIXMW1-Distance at 6 Minutes
   </td>
   <td>event
   </td>
   <td>44806532
   </td>
   <td>821761000000100
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44806532">6 minute walk test distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>PATIENT DESAT'S TO 83% WITH 6MWALK TESTING.
   </td>
   <td>PATIENT DESAT'S TO 83% WITH 6MWALK TESTING.
   </td>
   <td>event
   </td>
   <td>44806532
   </td>
   <td>821761000000100
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44806532">6 minute walk test distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>THE SUBJECT DESATURATED TO 80% DURING 6 MINUTE HALL WALK DESPITE BEING ON OXYGEN @ 2L/MIN.
   </td>
   <td>THE SUBJECT DESATURATED TO 80% DURING 6 MINUTE HALL WALK DESPITE BEING ON OXYGEN @ 2L/MIN.
   </td>
   <td>event
   </td>
   <td>44806532
   </td>
   <td>821761000000100
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44806532">6 minute walk test distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>PATIENT DESATURATING TO 84% WITH ACTIVITY DURING 6 MWALK
   </td>
   <td>PATIENT DESATURATING TO 84% WITH ACTIVITY DURING 6 MWALK
   </td>
   <td>event
   </td>
   <td>44806532
   </td>
   <td>821761000000100
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44806532">6 minute walk test distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>PER MD ASSESSMENT & NOTES, PATIENT WITH +2 BLE EDEMA ; 6MWD MUCH SHORTER COMPARED WITH ENROLLMENT VISIT 6MWD.
   </td>
   <td>PER MD ASSESSMENT & NOTES, PATIENT WITH +2 BLE EDEMA ; 6MWD MUCH SHORTER COMPARED WITH ENROLLMENT VISIT 6MWD.
   </td>
   <td>event
   </td>
   <td>44806532
   </td>
   <td>821761000000100
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44806532">6 minute walk test distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>Six min walk test: distance walked|ft
   </td>
   <td>Six min walk test: distance walked|ft
   </td>
   <td>event
   </td>
   <td>44806532
   </td>
   <td>821761000000100
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44806532">6 minute walk test distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>Six min walk test: distance walked|m
   </td>
   <td>Six min walk test: distance walked|m
   </td>
   <td>event
   </td>
   <td>44806532
   </td>
   <td>821761000000100
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44806532">6 minute walk test distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>Six min walk test: distance walked|
   </td>
   <td>Six min walk test: distance walked|
   </td>
   <td>event
   </td>
   <td>44806532
   </td>
   <td>821761000000100
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44806532">6 minute walk test distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>SMWTTWD|
   </td>
   <td>Distance Walked|
   </td>
   <td>event
   </td>
   <td>44806532
   </td>
   <td>821761000000100
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44806532">6 minute walk test distance</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>BNPPRONT|pg/mL
   </td>
   <td>N-Terminal ProB-type Natriuretic Peptide|pg/mL
   </td>
   <td>event
   </td>
   <td>3029187
   </td>
   <td>33762-6
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/3029187">Natriuretic peptide.B prohormone N-Terminal [Mass/volume] in Serum or Plasma</a>
   </td>
   <td>Lab Test
   </td>
   <td>Measurement
   </td>
   <td>LOINC
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>BNPPRONT|ng/L
   </td>
   <td>N-Terminal ProB-type Natriuretic Peptide|ng/L
   </td>
   <td>event
   </td>
   <td>3029187
   </td>
   <td>33762-6
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/3029187">Natriuretic peptide.B prohormone N-Terminal [Mass/volume] in Serum or Plasma</a>
   </td>
   <td>Lab Test
   </td>
   <td>Measurement
   </td>
   <td>LOINC
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>BNPPRONT|pmol/L
   </td>
   <td>N-Terminal ProB-type Natriuretic Peptide|pmol/L
   </td>
   <td>event
   </td>
   <td>3029435
   </td>
   <td>33763-4
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/3029435">Natriuretic peptide.B prohormone N-Terminal [Moles/volume] in Serum or Plasma</a>
   </td>
   <td>Lab Test
   </td>
   <td>Measurement
   </td>
   <td>LOINC
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>Brain Natriuretic Peptide (BNP)|pg/ml
   </td>
   <td>Brain Natriuretic Peptide (BNP)|pg/ml
   </td>
   <td>event
   </td>
   <td>3031569
   </td>
   <td>42637-9
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/3031569">Natriuretic peptide B [Mass/volume] in Blood</a>
   </td>
   <td>Lab Test
   </td>
   <td>Measurement
   </td>
   <td>LOINC
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>BMI
   </td>
   <td>Body Mass Index
   </td>
   <td>event
   </td>
   <td>4245997
   </td>
   <td>60621009
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4245997">Body mass index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10005895
   </td>
   <td>Body mass index decreased
   </td>
   <td>event
   </td>
   <td>4245997
   </td>
   <td>60621009
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4245997">Body mass index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10005895
   </td>
   <td>Body mass index decreased
   </td>
   <td>value
   </td>
   <td>4053347
   </td>
   <td>1250004
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4053347">Decreased</a>
   </td>
   <td>Qualifier Value
   </td>
   <td>Meas Value
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10007578
   </td>
   <td>Cardiac index increased
   </td>
   <td>event
   </td>
   <td>4208254
   </td>
   <td>54993008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4208254">Cardiac index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10007578
   </td>
   <td>Cardiac index increased
   </td>
   <td>value
   </td>
   <td>4146067
   </td>
   <td>35105006
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4146067">Increased</a>
   </td>
   <td>Qualifier Value
   </td>
   <td>Meas Value
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10007577
   </td>
   <td>Cardiac index decreased
   </td>
   <td>event
   </td>
   <td>4208254
   </td>
   <td>54993008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4208254">Cardiac index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10007577
   </td>
   <td>Cardiac index decreased
   </td>
   <td>value
   </td>
   <td>4053347
   </td>
   <td>1250004
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4053347">Decreased</a>
   </td>
   <td>Qualifier Value
   </td>
   <td>Meas Value
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>CARDIAC OUTPUT 11.8L/M, CARDIAC INDEX 5.8L/M/M2, PAP MEAN 60, PCWP 12 MEAN, 18 AT END EXPIRATION
   </td>
   <td>CARDIAC OUTPUT 11.8L/M, CARDIAC INDEX 5.8L/M/M2, PAP MEAN 60, PCWP 12 MEAN, 18 AT END EXPIRATION
   </td>
   <td>event
   </td>
   <td>4208254
   </td>
   <td>54993008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4208254">Cardiac index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>CARDIAC OUTPUT 11.8L/M, CARDIAC INDEX 5.8L/M/M2, PAP MEAN 60, PCWP 12 MEAN, 18 AT END EXPIRATION
   </td>
   <td>CARDIAC OUTPUT 11.8L/M, CARDIAC INDEX 5.8L/M/M2, PAP MEAN 60, PCWP 12 MEAN, 18 AT END EXPIRATION
   </td>
   <td>event
   </td>
   <td>4040920
   </td>
   <td>118433006
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4040920">Pulmonary artery wedge pressure</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>CARDIAC OUTPUT 11.8L/M, CARDIAC INDEX 5.8L/M/M2, PAP MEAN 60, PCWP 12 MEAN, 18 AT END EXPIRATION
   </td>
   <td>CARDIAC OUTPUT 11.8L/M, CARDIAC INDEX 5.8L/M/M2, PAP MEAN 60, PCWP 12 MEAN, 18 AT END EXPIRATION
   </td>
   <td>event
   </td>
   <td>4221102
   </td>
   <td>82799009
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4221102">Cardiac output</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>CARDIAC OUTPUT 11.8L/M, CARDIAC INDEX 5.8L/M/M2, PAP MEAN 60, PCWP 12 MEAN, 18 AT END EXPIRATION
   </td>
   <td>CARDIAC OUTPUT 11.8L/M, CARDIAC INDEX 5.8L/M/M2, PAP MEAN 60, PCWP 12 MEAN, 18 AT END EXPIRATION
   </td>
   <td>event
   </td>
   <td>4353611
   </td>
   <td>250767002
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4353611">Pulmonary artery pressure</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>CARDIAC OUTPUT 11.8L/M, CARDIAC INDEX 5.8L/M/M2, PAP MEAN 60, PCWP 12 MEAN, 18 AT END EXPIRATION
   </td>
   <td>CARDIAC OUTPUT 11.8L/M, CARDIAC INDEX 5.8L/M/M2, PAP MEAN 60, PCWP 12 MEAN, 18 AT END EXPIRATION
   </td>
   <td>event
   </td>
   <td>4353611
   </td>
   <td>250767002
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4353611">Pulmonary artery pressure</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>Calculated TD Cardiac Index|L/min/m2
   </td>
   <td>Calculated TD Cardiac Index|L/min/m2
   </td>
   <td>event
   </td>
   <td>4208254
   </td>
   <td>54993008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4208254">Cardiac index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>Calculated Fick Cardiac Index|L/min/m2
   </td>
   <td>Calculated Fick Cardiac Index|L/min/m2
   </td>
   <td>event
   </td>
   <td>4208254
   </td>
   <td>54993008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4208254">Cardiac index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>RHCCI|
   </td>
   <td>Cardiac Index (CI)|
   </td>
   <td>event
   </td>
   <td>4177046
   </td>
   <td>427990004
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4177046">Right ventricular cardiac index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>RHCCI|THERMODILUTION METHOD
   </td>
   <td>Cardiac Index (CI)|THERMODILUTION METHOD
   </td>
   <td>event
   </td>
   <td>4177046
   </td>
   <td>427990004
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4177046">Right ventricular cardiac index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>RHCCI|UNKNOWN
   </td>
   <td>Cardiac Index (CI)|UNKNOWN
   </td>
   <td>event
   </td>
   <td>4177046
   </td>
   <td>427990004
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4177046">Right ventricular cardiac index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>RHCCI|FICK METHOD
   </td>
   <td>Cardiac Index (CI)|FICK METHOD
   </td>
   <td>event
   </td>
   <td>4177046
   </td>
   <td>427990004
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4177046">Right ventricular cardiac index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>CARDIND|L/min/m2|RIGHT HEART CATHETERIZATION
   </td>
   <td>Cardiac Index|L/min/m2|RIGHT HEART CATHETERIZATION
   </td>
   <td>event
   </td>
   <td>4177046
   </td>
   <td>427990004
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4177046">Right ventricular cardiac index</a>
   </td>
   <td>Observable Entity
   </td>
   <td>Measurement
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>SLEEP APNEA, OBESITY , BMI 51, HYPERCAPNIA
   </td>
   <td>SLEEP APNEA, OBESITY , BMI 51, HYPERCAPNIA
   </td>
   <td>event
   </td>
   <td>4060985
   </td>
   <td>162864005
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4060985">Body mass index 30+ - obesity</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Observation
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>BMI >60
   </td>
   <td>BMI >60
   </td>
   <td>event
   </td>
   <td>4060985
   </td>
   <td>162864005
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4060985">Body mass index 30+ - obesity</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Observation
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>HYPERLIPIDEMIA BODY MASS INDEX 30+ - OBESITY
   </td>
   <td>HYPERLIPIDEMIA BODY MASS INDEX 30+ - OBESITY
   </td>
   <td>event
   </td>
   <td>4060985
   </td>
   <td>162864005
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4060985">Body mass index 30+ - obesity</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Observation
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>HYPERLIPIDEMIA, ASTHMA BODY MASS INDEX 30+ - OBESITY
   </td>
   <td>HYPERLIPIDEMIA, ASTHMA BODY MASS INDEX 30+ - OBESITY
   </td>
   <td>event
   </td>
   <td>4060985
   </td>
   <td>162864005
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4060985">Body mass index 30+ - obesity</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Observation
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>OBESITY. LAST BODY MASS INDEX IS 37.12 KG/(M^2) DONE ON 06-SEP-2016.
   </td>
   <td>OBESITY. LAST BODY MASS INDEX IS 37.12 KG/(M^2) DONE ON 06-SEP-2016.
   </td>
   <td>event
   </td>
   <td>4060985
   </td>
   <td>162864005
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4060985">Body mass index 30+ - obesity</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Observation
   </td>
   <td>SNOMED
   </td>
  </tr>
</table>





### Observation


<table>
  <tr>
   <td>Source_vocabulary
   </td>
   <td>Source_code
   </td>
   <td>Source_code_description
   </td>
   <td>target_entity_ type
   </td>
   <td>target_concept_id
   </td>
   <td>target_concept_code
   </td>
   <td>target_concept_name
   </td>
   <td>target_concept_class_id
   </td>
   <td>target_domain_id
   </td>
   <td>target_vocabulary_id
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>PAH WHO Functional Class I
   </td>
   <td>PAH WHO Functional Class I
   </td>
   <td>event
   </td>
   <td>2bil
   </td>
   <td>Pulmonary Arterial Hypertension (PAH) WHO Functional Class
   </td>
   <td>Pulmonary Arterial Hypertension (PAH) WHO Functional Class
   </td>
   <td>Staging / Scales
   </td>
   <td>Observation
   </td>
   <td>custom
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>PAH WHO Functional Class I
   </td>
   <td>PAH WHO Functional Class I
   </td>
   <td>value
   </td>
   <td>36307969
   </td>
   <td>LA28404-4
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/36307969">Class I</a>
   </td>
   <td>Answer
   </td>
   <td>Meas Value
   </td>
   <td>LOINC
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10077739
   </td>
   <td>Pulmonary arterial hypertension WHO functional class I
   </td>
   <td>event
   </td>
   <td>2bil
   </td>
   <td>Pulmonary Arterial Hypertension (PAH) WHO Functional Class
   </td>
   <td>Pulmonary Arterial Hypertension (PAH) WHO Functional Class
   </td>
   <td>Staging / Scales
   </td>
   <td>Observation
   </td>
   <td>custom
   </td>
  </tr>
  <tr>
   <td>MedDRA
   </td>
   <td>10077739
   </td>
   <td>Pulmonary arterial hypertension WHO functional class I
   </td>
   <td>value
   </td>
   <td>36307969
   </td>
   <td>LA28404-4
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/36307969">Class I</a>
   </td>
   <td>Answer
   </td>
   <td>Meas Value
   </td>
   <td>LOINC
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>event
   </td>
   <td>4214956
   </td>
   <td>417662000
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4214956">History of clinical finding in subject</a>
   </td>
   <td>Context-dependent
   </td>
   <td>Observation
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>value
   </td>
   <td>312437
   </td>
   <td>267036007
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/312437">Dyspnea</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Condition
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>value
   </td>
   <td>442588
   </td>
   <td>78275009
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/442588">Obstructive sleep apnea syndrome</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Condition
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>value
   </td>
   <td>318800
   </td>
   <td>235595009
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/318800">Gastroesophageal reflux disease</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Condition
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>value
   </td>
   <td>313217
   </td>
   <td>49436004
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/313217">Atrial fibrillation</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Condition
   </td>
   <td>SNOMED
   </td>
  </tr>
  <tr>
   <td>FreeText
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>AFIB,GERD 19/NOV/2009, CHF UNK/2014, OSA UNK/2017, DYSPNEA 14/JAN/2015
   </td>
   <td>value
   </td>
   <td>444031
   </td>
   <td>48447003
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/444031">Chronic heart failure</a>
   </td>
   <td>Clinical Finding
   </td>
   <td>Condition
   </td>
   <td>SNOMED
   </td>
  </tr>
</table>
