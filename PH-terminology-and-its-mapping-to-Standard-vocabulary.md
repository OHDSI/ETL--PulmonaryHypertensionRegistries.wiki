<h1>Principles of clinical classification</h1>


<p>
The course of pulmonary hypertension (PH) makes physicians underestimate its real prevalence resulting in inadequate disease management, poor control and inferior outcomes [<a href="https://err.ersjournals.com/content/23/134/450#ref-2">link</a>]. Disease-specific data collections, such as PH registries, may inform and improve the caregivers' adjustments, decrease time to diagnosis,  and support treatment decisions in real world clinical practice.
</p>
<p>
The most common and explicit terminology which is used by clinicians in guidance and management of patients with PH is the World Symposium on Pulmonary Hypertension Clinical Classification (WSCC) [<a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6584967/">link</a>]. There are 5 specific groups in which PH patients can be classified  according to pathogenesis and practical relevance (Table 1).
</p>
<p>
<strong>Table 1 - Clinical classification of pulmonary hypertension (6th World Symposium on Pulmonary Hypertension, February 2018)</strong>
</p>

<table>
  <tr>
   <td><strong>1 PAH</strong>
   </td>
  </tr>
  <tr>
   <td>1.1 Idiopathic PAH
   </td>
  </tr>
  <tr>
   <td>1.2 Heritable PAH
   </td>
  </tr>
  <tr>
   <td>1.3 Drug- and toxin-induced PAH
   </td>
  </tr>
  <tr>
   <td>1.4 PAH associated with:
   </td>
  </tr>
  <tr>
   <td>1.4.1 Connective tissue disease
   </td>
  </tr>
  <tr>
   <td>1.4.2 HIV infection
   </td>
  </tr>
  <tr>
   <td>1.4.3 Portal hypertension
   </td>
  </tr>
  <tr>
   <td>1.4.4 Congenital heart disease
   </td>
  </tr>
  <tr>
   <td>1.4.5 Schistosomiasis
   </td>
  </tr>
  <tr>
   <td>1.5 PAH long-term responders to calcium channel blockers
   </td>
  </tr>
  <tr>
   <td>1.6 PAH with overt features of venous/capillaries (PVOD/PCH) involvement
   </td>
  </tr>
  <tr>
   <td>1.7 Persistent PH of the newborn syndrome
   </td>
  </tr>
  <tr>
   <td><strong>2 PH due to left heart disease</strong>
   </td>
  </tr>
  <tr>
   <td>2.1 PH due to heart failure with preserved LVEF
   </td>
  </tr>
  <tr>
   <td>2.2 PH due to heart failure with reduced LVEF
   </td>
  </tr>
  <tr>
   <td>2.3 Valvular heart disease
   </td>
  </tr>
  <tr>
   <td>2.4 Congenital/acquired cardiovascular conditions leading to post-capillary PH
   </td>
  </tr>
  <tr>
   <td><strong>3 PH due to lung disease and/or hypox</strong>ia
   </td>
  </tr>
  <tr>
   <td>3.1 Obstructive lung disease
   </td>
  </tr>
  <tr>
   <td>3.2 Restrictive lung disease
   </td>
  </tr>
  <tr>
   <td>3.3 Other lung disease with mixed restrictive/obstructive pattern
   </td>
  </tr>
  <tr>
   <td>3.4 Hypoxia without lung disease
   </td>
  </tr>
  <tr>
   <td>3.5 Developmental lung disorders
   </td>
  </tr>
  <tr>
   <td><strong>4 PH due to pulmonary artery obstructions</strong>
   </td>
  </tr>
  <tr>
   <td>4.1 Chronic thromboembolic PH
   </td>
  </tr>
  <tr>
   <td>4.2 Other pulmonary artery obstructions
   </td>
  </tr>
  <tr>
   <td><strong>5 PH with unclear and/or multifactorial mechanisms </strong>
   </td>
  </tr>
  <tr>
   <td>5.1 Hematologic disorders
   </td>
  </tr>
  <tr>
   <td>5.2 Systemic and metabolic disorders
   </td>
  </tr>
  <tr>
   <td>5.3 Others
   </td>
  </tr>
  <tr>
   <td>5.4 Complex congenital heart disease
   </td>
  </tr>
</table>


<p>
Another clinically relevant classification of PH into 5 groups is the World Health Organization Classification (WHO) which essentially overlaps with WSCC but is less detailed::
</p>
<p>
Group 1 - Pulmonary arterial hypertension (PAH)
</p>
<p>
Group 2 - Pulmonary hypertension due to left-sided heart disease
</p>
<p>
Group 3 - Pulmonary hypertension due to lung diseases and/or hypoxia
</p>
<p>
Group 4 - Chronic thromboembolic pulmonary hypertension (CTEPH)
</p>
<p>
Group 5 - Pulmonary hypertension with unclear or multifactorial etiologies, including hematologic disorders (eg, myeloproliferative disorders), systemic disorders (eg, sarcoidosis, pulmonary Langerhans cell histiocytosis, lymphangioleiomyomatosis, neurofibromatosis, vasculitis), metabolic disorders (eg, glycogen storage disease, Gaucher disease, thyroid disorders), and miscellaneous conditions (eg, tumor obstruction, mediastinal fibrosis, chronic renal failure on dialysis).
</p>
<p>
WSCC terms can not be fully mapped to the SNOMED terminology in 1-to-1 fashion due to differences in diagnosis representation (<a href="https://github.com/OHDSI/ETL--PulmonaryHypertensionRegistries/wiki/PH-terminology-and-its-mapping-to-Standard-vocabulary#appendix-1---wscc-clinical-ph-diagnosis-and-its-representation-in-snomed">Appendix 1</a>). However, this does not create any real limitations in studies and may be solved by using the <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling">post-coordinated</a> expressions in phenotyping or creation of new <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling">pre-coordinated</a> Condition concepts.
</p>
<p>
The recording and differentiation of  a diagnosis of PH can be complex in a variety of data sources. Clinicians usually record the diagnosis in fashion that is not appropriate for subsequent analysis (e.g. free text or unstructured data), thus mapping and harmonization steps are crucial.
</p>
<h1>Data representation in PH registries</h1>


<p>
The real world data (RWD) assets may have several ways to define PH diagnosis:
</p>
<ul>

<li>Development of custom, registry-defined dictionaries.

<li>Utilization of existing terminologies according to registry protocols.
</li>
</ul>
<h2>1. Custom solutions</h2>


<p>
Due to database design principles the source concept definition may not be trivial. Sometimes source_code and source_code_descrition may be only defined as a concatenation of different dependent variables or fields (Table 2).
</p>
<p>
<strong>Table 2 - PH source terms representation examples</strong>
</p>

<table>
  <tr>
   <td><strong>field<sub>1</sub></strong>
   </td>
   <td><strong>field<sub>2</sub></strong>
   </td>
   <td><strong>field<sub>3</sub></strong>
   </td>
   <td><strong>field<sub>4</sub></strong>
   </td>
  </tr>
  <tr>
   <td>PULMONARY ARTERIAL HYPERTENSION
   </td>
   <td>PAH ASSOCIATED WITH...
   </td>
   <td>CONNECTIVE TISSUE DISEASE
   </td>
   <td>SYSTEMIC SCLEROSIS/SCLERODERMA
   </td>
  </tr>
  <tr>
   <td>PULMONARY ARTERIAL HYPERTENSION
   </td>
   <td>HERITABLE PAH
   </td>
   <td>BMPR2
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>PH
   </td>
   <td>UNCLEAR MULTIFACTORIAL MECHANISMS
   </td>
   <td>HEMATOLOGIC DISORDERS
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>PULMONARY HYPERTENSION DUE TO LUNG DISEASES AND/OR HYPOXIA
   </td>
   <td>INTERSTITIAL LUNG DISEASE
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>PULMONARY HYPERTENSION DUE TO LEFT HEART DISEASE
   </td>
   <td>LEFT VENTRICULAR SYSTOLIC DYSFUNCTION
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>PULMONARY ARTERIAL HYPERTENSION
   </td>
   <td>PAH ASSOCIATED WITH..
   </td>
   <td>PORTAL HYPERTENSION
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>CHRONIC THROMBOEMBOLIC PULMONARY HYPERTENSION
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>PULMONARY ARTERIAL HYPERTENSION
   </td>
   <td>PULMONARY VENO-OCCLUSIVE DISEASE AND/OR PULMONARY CAPILLARY HEMANGIOMATOSIS
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


<h2>2. Utilization of existing terminologies</h2>


<p>
The Medical Dictionary for Regulatory Activities (<a href="https://www.meddra.org/">MedDRA</a>), hierarchically structured and licensed vocabulary, is also used in many sources. The structure of the vocabulary predisposes to only a limited number of codes to be exactly used in real-world databases (RWD), like registries.
</p>
<p>
We analyzed the MedDRA terminology, its utilization and cross vocabulary relationships based on <a href="https://www.meddra.org/news-and-events/news/snomed-ct-meddra-mappings-are-now-available">SNOMED-MedDRA initiative</a> mappings and mappings built during the current project. The mappings and MedDRA PH terms usage in the RWD are shown in the <a href="https://github.com/OHDSI/ETL--PulmonaryHypertensionRegistries/wiki/PH-terminology-and-its-mapping-to-Standard-vocabulary#appendix-2---meddra-ph-codes-and-mapping-to-omop-standard-terms">Appendix 2</a>.
</p>
<p>
Based on our experience, not the entire collection of the MedDRA terms is used in the RWD (we found that it is only about ~28% (15/54) of codes). Outstanding codes are mapped to the SNOMED terms, mostly to the Pulmonary Hypertension axis. However, 15% (8/54) of MedDRA terms are not related to that. Only 11 codes of SNOMED were used to cover 31 MedDRA terms.
</p>
<p>
Such peculiarities are important to be mentioned as they reflect internal discrepancies between classification systems. Such differences determine the need to build the <a href="https://ohdsi.github.io/TheBookOfOhdsi/Cohorts.html#conceptSets">concept sets</a> based on specific terms rather than to rely on conflicting hierarchies of different classification systems.
</p>
<h1>Data representation in Electronic Health Records (EHR)</h1>


<p>
The EHR is an alternative data source used in observational research. It mostly uses the International Classification of Disease (ICD) and its versions.
</p>
<p>
Currently a variety of ICD versions, both chronological and regional, are <a href="https://athena.ohdsi.org/search-terms/terms?vocabulary=ICD10&vocabulary=ICD10CM&vocabulary=ICD10CN&vocabulary=ICD10GM&vocabulary=ICD9CM&vocabulary=CIM10&page=1&pageSize=15&query=">ingested into OMOP CDM</a>. The most common coding systems for EHR are ICD10 (ex-U.S. data) and ICD10CM (U.S data). The examples of codes, their descriptions and diagnostic entities reliable for the code with appropriate SNOMED targets are shown in <a href="https://github.com/OHDSI/ETL--PulmonaryHypertensionRegistries/wiki/PH-terminology-and-its-mapping-to-Standard-vocabulary#appendix-3---icd10-who-version-representation-and-its-mapping-to-snomed">Appendixes 3 and 4</a>.
</p>
<p>
	The ICD terminology is less detailed than SNOMED or WSCC, but still a widely used option in the PH-related data sources.
</p>
<p>
<strong>		</strong>
</p>
<h1>SNOMED terminology representation</h1>


<p>
The Systematized Nomenclature of Medicine clinical terms (<a href="https://www.snomed.org/">SNOMED CT</a>) is an OMOP CDM standard to track the condition dynamics. SNOMED terminology has a very explicit set of <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling">pre-coordinated</a> concepts covering PH condition and its subtypes.
</p>
<p>
At glance, SNOMED and other PH terminologies, like ICD,  have almost an identical set of concepts and attributes to address the diagnosis subtypes; however, in fact the classification principles and, therefore, the hierarchical relationships between concepts make full matching impossible. Distinct SNOMED codes may be the ancestors for codes coming from distinct ancestry groups in other terminologies. Such discrepancies do not make any of the terminology improper, but reflect the differences in their origination and, therefore, require special methods of its utilization and analysis.
</p>
<p>
The example of “Pulmonary hypertension due to interstitial lung disease” ancestry is shown on Figure 1.
</p>
<p>
<strong>Figure 1 - “Pulmonary hypertension due to interstitial lung disease” concept and its hierarchical representation in SNOMED</strong>
</p>
<h1>Mapping from PH registries to OMOP Standard vocabulary</h1>


<p>
We’ve figured out that in some cases, PH registries provide detailed information on PH diagnosis that is not captured in the Standard vocabulary. The SNOMED terminology, being the OMOP Standard, is still an acceptable option to represent the semantics of these source codes. Even if <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling">pre-coordinated</a> terms are missing, the information still can be preserved in the <a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling">post-coordinated</a> way as 1-to-many mapping (table 3, row 1).
</p>
<p>
Only a little number of source codes requires new concept creation to reflect their full granularity. They have some overlapping features such as “and/or” discriminator in their names, a well known data standards naming issue. The codes we recommend to be created as the OMOP Extension terms:
</p>
<ul>

<li>Drugs and toxins induced pulmonary arterial hypertension;

<li>Pulmonary hypertension with unclear and/or multifactorial mechanisms;

<li>Heritable PAH: ALK-1/ENG/SMAD9/CAV1/KCNK3.
</li>
</ul>
<p>
The SNOMED is the constantly evolving terminology with active collaborators ready to create new concepts based on the users’ demand. Thus, we expect that new revisions of WSCC will be covered by the SNOMED soon.
</p>
<p>
<strong>Table 3 - Source PH terms to SNOMED mapping</strong>
</p>

<table>
  <tr>
   <td colspan="2" ><strong>Source code description</strong>
   </td>
   <td><strong>SNOMED code</strong>
   </td>
   <td><strong>SNOMED description</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="2" colspan="2" >PULMONARY ARTERIAL HYPERTENSION|PAH ASSOCIATED WITH...||<strong>CONNECTIVE TISSUE DISEASE|SYSTEMIC SCLEROSIS/SCLERODERMA</strong>
   </td>
   <td>697903007
   </td>
   <td>Pulmonary arterial hypertension associated with connective tissue disease
   </td>
  </tr>
  <tr>
   <td>89155008
   </td>
   <td><strong>Systemic sclerosis</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >PULMONARY ARTERIAL HYPERTENSION|HERITABLE PAH|<strong>BMPR2</strong>
   </td>
   <td>697899000
   </td>
   <td>Heritable pulmonary arterial hypertension due <strong>to BMPR2 mutation</strong>
   </td>
  </tr>
  <tr>
   <td colspan="2" >Group I: Pulmonary Arterial Hypertension|Idiopathic PAH (IPAH)
   </td>
   <td>697898008
   </td>
   <td>Idiopathic pulmonary arterial hypertension
   </td>
  </tr>
  <tr>
   <td colspan="2" >PH|UNCLEAR MULTIFACTORIAL MECHANISMS|HEMATOLOGIC DISORDERS
   </td>
   <td>697917003
   </td>
   <td>Pulmonary hypertension due to hematological disorder
   </td>
  </tr>
  <tr>
   <td colspan="2" >Group IV: Chronic Thromboembolic Pulmonary Hypertension (CTEPH)
   </td>
   <td>233947005
   </td>
   <td>Chronic thromboembolic pulmonary hypertension
   </td>
  </tr>
  <tr>
   <td colspan="2" >PULMONARY HYPERTENSION DUE TO LUNG DISEASES AND/OR HYPOXIA|INTERSTITIAL LUNG DISEASE
   </td>
   <td>697912009
   </td>
   <td>Pulmonary hypertension due to interstitial lung disease
   </td>
  </tr>
  <tr>
   <td colspan="2" >PULMONARY HYPERTENSION DUE TO LEFT HEART DISEASE|LEFT VENTRICULAR SYSTOLIC DYSFUNCTION
   </td>
   <td>697925001
   </td>
   <td>Pulmonary hypertension due to systolic systemic ventricular dysfunction
   </td>
  </tr>
  <tr>
   <td colspan="2" >PULMONARY ARTERIAL HYPERTENSION|PAH ASSOCIATED WITH...||PORTAL HYPERTENSION
   </td>
   <td>445237003
   </td>
   <td>Pulmonary arterial hypertension associated with portal hypertension
   </td>
  </tr>
</table>


<h1>Summary </h1>


<p>
The coverage of the PH terms, used in the variety of the sources, by the OMOP Standard vocabulary is around 80% (1-to-1 match). The remaining terms can be mapped in 1-to-many fashion that doesn’t substantially affect cohort building in OMOP CDM. The coverage may be further improved by creating new concepts and/or using mapping strategies as:
</p>
<ul>

<li><a href="https://github.com/OHDSI/Vocabulary-v5.0/wiki/Pre--and-Post-coordination-Modeling">Post-coordination</a> of several standard terms to be picked using the “at the same day” criterion in cohorts.

<li>Introduction of relationships between database entities (fact_relationship or modifier of event such as meas_event_field_concept_id and obs_event_field_concept_id fields).
</li>
</ul>
<p>
In order to store the grouping variable originating from the source (e.g. WHO Classification) we may recommend to map the source terms to the measurement_concept_id and specific value_as_concept_id in the<a href="https://loinc.org/"> LOINC vocabulary</a> (Table 4). The approach still has some limitations as LOINC terms are identical to WHO Classification only and don’t support any other classifications, but it’s still a powerful method to ease the querying of patients.
</p>
<p>
<strong>Table 4 - LOINC terms to be used for mapping of PH grouping variables</strong>
</p>

<table>
  <tr>
   <td><strong>LOINC event description</strong>
   </td>
   <td><strong>LOINC event code</strong>
   </td>
   <td><strong>LOINC value description</strong>
   </td>
   <td><strong>LOINC value code</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="5" ><a href="https://athena.ohdsi.org/search-terms/terms/36031389">Pulmonary hypertension [Class]</a>
   </td>
   <td rowspan="5" >95932-0
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/36032546">Group 1: Pulmonary arterial hypertension (PAH)</a>
   </td>
   <td>LA31114-4
   </td>
  </tr>
  <tr>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/36032503">Group 2: Pulmonary Hypertension due to left heart disease</a>
   </td>
   <td>LA31115-1
   </td>
  </tr>
  <tr>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/36032666">Group 3: Pulmonary Hypertension due to chronic lung disease and hypoxemia</a>
   </td>
   <td>LA31116-9
   </td>
  </tr>
  <tr>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/36032554">Group 4: Chronic Thromboembolic Pulmonary Hypertension (CTEPH)</a>
   </td>
   <td>LA31117-7
   </td>
  </tr>
  <tr>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/36032806">Group 5: Pulmonary hypertension due to unclear multifactorial mechanisms</a>
   </td>
   <td>LA31118-5
   </td>
  </tr>
</table>


<h1>Appendix</h1>


<h2>Appendix 1 - WSCC Clinical PH diagnosis and its representation in SNOMED</h2>



<table>
  <tr>
   <td><strong>Source code description</strong>
   </td>
   <td><strong>SNOMED code</strong>
   </td>
   <td><strong>SNOMED description</strong>
   </td>
   <td><strong>Comment</strong>
   </td>
  </tr>
  <tr>
   <td><strong>1 PAH</strong>
   </td>
   <td colspan="3" >
   </td>
  </tr>
  <tr>
   <td>1.1 Idiopathic PAH
   </td>
   <td>697898008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44782560">Idiopathic pulmonary arterial hypertension</a>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>1.2 Heritable PAH
   </td>
   <td>697897003
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44783618">Heritable pulmonary arterial hypertension</a>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td rowspan="3" >1.3 Drug- and toxin-induced PAH
   </td>
   <td>233945002
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4121620">Pulmonary arterial hypertension induced by drug</a>
   </td>
   <td>The exact causation may be specified as Condition/Drug exposure linked with fact_relationship
<p>
<strong>OR</strong>
<p>
new concept : Drug or toxin induced pulmonary arterial hypertension	OMOP5160885 OMOP Extension
   </td>
  </tr>
  <tr>
   <td colspan="3" ><strong>OR</strong>
   </td>
  </tr>
  <tr>
   <td>	697901009
   </td>
   <td>Pulmonary arterial hypertension induced by toxin
   </td>
   <td>The exact causation may be specified as Condition/Drug exposure linked with fact_relationship
<p>
<strong>OR</strong>
<p>
new concept: Drug or toxin induced pulmonary arterial hypertension	OMOP5160885 OMOP Extension
   </td>
  </tr>
  <tr>
   <td>1.4 PAH associated with:
   </td>
   <td colspan="3" >
   </td>
  </tr>
  <tr>
   <td>1.4.1 Connective tissue disease
   </td>
   <td>697903007 
   </td>
   <td>Pulmonary arterial hypertension associated with connective tissue disease
   </td>
   <td>The exact causation may be specified as Condition/Observation linked with fact_relationship
   </td>
  </tr>
  <tr>
   <td>1.4.2 HIV infection
   </td>
   <td>697904001
   </td>
   <td>Pulmonary arterial hypertension associated with HIV infection
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>1.4.3 Portal hypertension
   </td>
   <td>445237003
   </td>
   <td>Pulmonary arterial hypertension associated with portal hypertension
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>1.4.4 Congenital heart disease
   </td>
   <td>697905000
   </td>
   <td>Pulmonary arterial hypertension associated with congenital heart disease
   </td>
   <td>The exact causation may be specified as Condition/Observation linked with fact_relationship
<p>
<strong>OR</strong>
<p>
new concept to be added on demand
   </td>
  </tr>
  <tr>
   <td>1.4.5 Schistosomiasis
   </td>
   <td>697907008
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44783625">Pulmonary arterial hypertension associated with schistosomiasis</a>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>1.5 PAH long-term responders to calcium channel blockers
   </td>
   <td colspan="2" >Not covered by SNOMED
   </td>
   <td>May be stored in OMOP as hierarchical parent + separate record in Condition/Observation
   </td>
  </tr>
  <tr>
   <td>1.6 PAH with overt features of venous/capillaries (PVOD/PCH) involvement
   </td>
   <td colspan="2" >Not covered by SNOMED
   </td>
   <td>May be stored in OMOP as hierarchical parent + separate record in Condition/Observation
   </td>
  </tr>
  <tr>
   <td>1.7 Persistent PH of the newborn syndrome
   </td>
   <td>233815004
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/4121462">Persistent pulmonary hypertension of the newborn</a>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>2 PH due to left heart disease</strong>
   </td>
   <td>472790001	
   </td>
   <td>Pulmonary hypertension due to left heart disease
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>2.1 PH due to heart failure with preserved LVEF
   </td>
   <td>697926000
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/44783641">Pulmonary hypertension due to diastolic systemic ventricular dysfunction</a>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>2.2 PH due to heart failure with reduced LVEF
   </td>
   <td>	697925001	
   </td>
   <td>Pulmonary hypertension due to systolic systemic ventricular dysfunction
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>2.3 Valvular heart disease
   </td>
   <td>697927009
   </td>
   <td>Pulmonary hypertension due to left-sided valvular heart disease
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>2.4 Congenital/acquired cardiovascular conditions leading to post-capillary PH
   </td>
   <td colspan="2" >Not covered by SNOMED
   </td>
   <td>May be stored in OMOP as hierarchical parent + separate record in Condition/Observation
   </td>
  </tr>
  <tr>
   <td><strong>3 PH due to lung disease and</strong>/<strong>or hypox</strong>ia
   </td>
   <td>	697910001	
   </td>
   <td>Pulmonary hypertension due to lung disease and/or hypoxia
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>3.1 Obstructive lung disease
   </td>
   <td>OMOP5160883
   </td>
   <td>Pulmonary hypertension due to lung disease
   </td>
   <td>May be stored in OMOP as hierarchical parent + separate record in Condition/Observation
   </td>
  </tr>
  <tr>
   <td>3.2 Restrictive lung disease
   </td>
   <td>OMOP5160883
   </td>
   <td>Pulmonary hypertension due to lung disease
   </td>
   <td>May be stored in OMOP as hierarchical parent + separate record in Condition/Observation
   </td>
  </tr>
  <tr>
   <td>3.3 Other lung disease with mixed restrictive/obstructive pattern
   </td>
   <td>697913004
   </td>
   <td>Pulmonary hypertension due to pulmonary disease with mixed restrictive and obstructive pattern
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>3.4 Hypoxia without lung disease
   </td>
   <td>OMOP5160884
   </td>
   <td>Pulmonary hypertension due to hypoxia
   </td>
   <td>To be stored as hierarchical parent
   </td>
  </tr>
  <tr>
   <td>3.5 Developmental lung disorders
   </td>
   <td>697916007
   </td>
   <td>Pulmonary hypertension due to developmental abnormality of the lung
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>4 PH due to pulmonary artery obstructions</strong>
   </td>
   <td colspan="3" >Not covered by SNOMED
   </td>
  </tr>
  <tr>
   <td>4.1 Chronic thromboembolic PH
   </td>
   <td>233947005
   </td>
   <td>Chronic thromboembolic pulmonary hypertension
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>4.2 Other pulmonary artery obstructions
   </td>
   <td>233946001
   </td>
   <td>Large vessel pulmonary hypertension
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>5 PH with unclear and/or multifactorial mechanisms </strong>
   </td>
   <td colspan="3" >Not covered by SNOMED
   </td>
  </tr>
  <tr>
   <td>5.1 Hematologic disorders
   </td>
   <td>697917003
   </td>
   <td>Pulmonary hypertension due to hematological disorder
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>5.2 Systemic and metabolic disorders
   </td>
   <td colspan="2" >Not covered by SNOMED
   </td>
   <td>May be stored in OMOP as hierarchical parent (generic) + separate record in Condition/Observation
   </td>
  </tr>
  <tr>
   <td>5.3 Others
   </td>
   <td colspan="3" >Stored in OMOP as hierarchical parent
   </td>
  </tr>
  <tr>
   <td>5.4 Complex congenital heart disease
   </td>
   <td colspan="2" >Not covered by SNOMED
   </td>
   <td>May be stored in OMOP as hierarchical parent (generic) + separate record in Condition/Observation
   </td>
  </tr>
</table>


<h2>Appendix 2 - MedDRA PH codes and mapping to OMOP Standard terms</h2>


<p>
* - MedDRA codes and concept classes are not shown here due to the license restrictions (<a href="https://www.meddra.org/subscription/process">link</a>).
</p>

<table>
  <tr>
   <td><strong>MedDRA description</strong>
   </td>
   <td><strong>Concept code</strong>
   </td>
   <td><strong>Concept name</strong>
   </td>
   <td><strong>PH branch in SNOMED</strong>
   </td>
   <td><strong>Found in the RWD</strong>
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension aggravated
   </td>
   <td>10964002
   </td>
   <td>Progressive pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Hypertension pulmonary aggravated
   </td>
   <td>10964002
   </td>
   <td>Progressive pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary arterial hypertension
   </td>
   <td>11399002
   </td>
   <td>Pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary arterial hypertension WHO functional class III
   </td>
   <td>11399002
   </td>
   <td>Pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary arterial hypertension WHO functional class IV
   </td>
   <td>11399002
   </td>
   <td>Pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary arterial hypertension WHO functional class I
   </td>
   <td>11399002
   </td>
   <td>Pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary arterial hypertension WHO functional class II
   </td>
   <td>11399002
   </td>
   <td>Pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension WHO functional class IV
   </td>
   <td>70995007
   </td>
   <td>Pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension WHO functional class III
   </td>
   <td>70995007
   </td>
   <td>Pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension WHO functional class II
   </td>
   <td>70995007
   </td>
   <td>Pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension WHO functional class I
   </td>
   <td>70995007
   </td>
   <td>Pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Hypertension pulmonary
   </td>
   <td>70995007
   </td>
   <td>Pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension
   </td>
   <td>70995007
   </td>
   <td>Pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension NOS
   </td>
   <td>70995007
   </td>
   <td>Pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension NOS aggravated
   </td>
   <td>70995007
   </td>
   <td>Pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension secondary
   </td>
   <td>88223008
   </td>
   <td>Secondary pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Secondary pulmonary arterial hypertension
   </td>
   <td>88223008
   </td>
   <td>Secondary pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Newborn persistent pulmonary hypertension
   </td>
   <td>233815004
   </td>
   <td>Persistent pulmonary hypertension of the newborn
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Persistent pulmonary hypertension of the newborn
   </td>
   <td>233815004
   </td>
   <td>Persistent pulmonary hypertension of the newborn
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Chronic thromboembolic pulmonary hypertension
   </td>
   <td>233947005
   </td>
   <td>Chronic thromboembolic pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>CTEPH
   </td>
   <td>233947005
   </td>
   <td>Chronic thromboembolic pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Portopulmonary hypertension
   </td>
   <td>445237003
   </td>
   <td>Pulmonary arterial hypertension associated with portal hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Eisenmenger's syndrome
   </td>
   <td>445928005
   </td>
   <td>Eisenmenger's syndrome
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Familial (FPAH)
   </td>
   <td>697897003
   </td>
   <td>Heritable pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Familial pulmonary arterial hypertension
   </td>
   <td>697897003
   </td>
   <td>Heritable pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Primary pulmonary hypertension
   </td>
   <td>697898008
   </td>
   <td>Idiopathic pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension primary
   </td>
   <td>697898008
   </td>
   <td>Idiopathic pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Idiopathic (IPAH)
   </td>
   <td>697898008
   </td>
   <td>Idiopathic pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Idiopathic pulmonary arterial hypertension
   </td>
   <td>697898008
   </td>
   <td>Idiopathic pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Associated with (APAH)
   </td>
   <td>697902002
   </td>
   <td>Associated pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Associated with pulmonary arterial hypertension
   </td>
   <td>697902002
   </td>
   <td>Associated pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary arterial hypertension WHO functional class I
   </td>
   <td>OMOP5160879
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/715985">Pulmonary hypertension WHO (World Health Organization) functional class: I</a>
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary arterial hypertension WHO functional class II
   </td>
   <td>OMOP5160880
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/715986">Pulmonary hypertension WHO (World Health Organization) functional class: II</a>
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary arterial hypertension WHO functional class III
   </td>
   <td>OMOP5160881
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/715987">Pulmonary hypertension WHO (World Health Organization) functional class: III</a>
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary arterial hypertension WHO functional class IV
   </td>
   <td>OMOP5160882
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/715988">Pulmonary hypertension WHO (World Health Organization) functional class: IV</a>
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension WHO functional class I
   </td>
   <td>OMOP5160879
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/715985">Pulmonary hypertension WHO (World Health Organization) functional class: I</a>
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension WHO functional class II
   </td>
   <td>OMOP5160880
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/715986">Pulmonary hypertension WHO (World Health Organization) functional class: II</a>
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension WHO functional class III
   </td>
   <td>OMOP5160881
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/715987">Pulmonary hypertension WHO (World Health Organization) functional class: III</a>
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertension WHO functional class IV
   </td>
   <td>OMOP5160882
   </td>
   <td><a href="https://athena.ohdsi.org/search-terms/terms/715988">Pulmonary hypertension WHO (World Health Organization) functional class: IV</a>
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Acute cor pulmonale
   </td>
   <td>49584005
   </td>
   <td>Acute cor pulmonale
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Cor pulmonale acute
   </td>
   <td>49584005
   </td>
   <td>Acute cor pulmonale
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Chronic cor pulmonale
   </td>
   <td>79955004
   </td>
   <td>Chronic cor pulmonale
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Cor pulmonale chronic
   </td>
   <td>79955004
   </td>
   <td>Chronic cor pulmonale
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Cor pulmonale
   </td>
   <td>83291003
   </td>
   <td>Cor pulmonale
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Chronic pulmonary heart disease
   </td>
   <td>87837008
   </td>
   <td>Chronic pulmonary heart disease
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Chronic pulmonary heart disease unspecified
   </td>
   <td>87837008
   </td>
   <td>Chronic pulmonary heart disease
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Right-to-left cardiac shunt
   </td>
   <td>441826000
   </td>
   <td>Right to left cardiac shunt
   </td>
   <td>
   </td>
   <td>+
   </td>
  </tr>
  <tr>
   <td>Acute pulmonary heart disease
   </td>
   <td>67189007
   </td>
   <td>Acute pulmonary heart disease
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Chronic pulmonary heart disease, unspecified
   </td>
   <td>87837008
   </td>
   <td>Chronic pulmonary heart disease
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Cor pulmonale NOS
   </td>
   <td>83291003
   </td>
   <td>Cor pulmonale
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Disease heart pulmonary
   </td>
   <td>274096000
   </td>
   <td>Pulmonary heart disease
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Heart disease pulmonary
   </td>
   <td>274096000
   </td>
   <td>Pulmonary heart disease
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertensions
   </td>
   <td>70995007
   </td>
   <td>Pulmonary hypertension
   </td>
   <td>+
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Congenital pulmonary hypertension
   </td>
   <td>	697897003
   </td>
   <td>Heritable pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pulmonary artery wall hypertrophy
   </td>
   <td>251039005
   </td>
   <td>Pulmonary artery finding
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Pulmonary hypertensive crisis
   </td>
   <td>11399002
   </td>
   <td>Pulmonary arterial hypertension
   </td>
   <td>+
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Right ventricular hypertension
   </td>
   <td>	461321006
   </td>
   <td>Right ventricular hypertension
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Right-to-left atrial shunt
   </td>
   <td>	441826000
   </td>
   <td>Right to left cardiac shunt
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Right-to-left ventricular shunt
   </td>
   <td>441826000
   </td>
   <td>Right to left cardiac shunt
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Alveolar capillary dysplasia
   </td>
   <td>708028001
   </td>
   <td>Congenital pulmonary alveolar capillary dysplasia
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Coronary sinus dilatation
   </td>
   <td>253323000
   </td>
   <td>Coronary sinus abnormality
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Alveolar capillary dysplasia with misalignment of pulmonary veins
   </td>
   <td>	447275002
   </td>
   <td>Alveolar capillary dysplasia with pulmonary venous misalignment
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


<h2>Appendix 3 - ICD10 (WHO version) representation and its mapping to SNOMED</h2>



<table>
  <tr>
   <td><strong>ICD10 code</strong>
   </td>
   <td><strong>ICD10 description</strong>
   </td>
   <td><strong>SNOMED code</strong>
   </td>
   <td><strong>SNOMED description</strong>
   </td>
  </tr>
  <tr>
   <td>I27.0
   </td>
   <td>Primary pulmonary hypertension
   </td>
   <td>11399002
   </td>
   <td>Pulmonary arterial hypertension
   </td>
  </tr>
  <tr>
   <td>I27.2
   </td>
   <td>Other secondary pulmonary hypertension
   </td>
   <td>88223008
   </td>
   <td>Secondary pulmonary hypertension
   </td>
  </tr>
  <tr>
   <td>P29.3
   </td>
   <td>Persistent fetal circulation
   </td>
   <td>233815004
   </td>
   <td>Persistent pulmonary hypertension of the newborn
   </td>
  </tr>
</table>


<h2>Appendix 4 - ICD10CM representation and its mapping to SNOMED</h2>



<table>
  <tr>
   <td><strong>ICD10CM code</strong>
   </td>
   <td><strong>ICD10CM description</strong>
   </td>
   <td><strong>Diagnostic category related to the ICD10CM code</strong>
   </td>
   <td><strong>SNOMED code</strong>
   </td>
   <td><strong>SNOMED description</strong>
   </td>
  </tr>
  <tr>
   <td>I27.0
   </td>
   <td>
    Primary pulmonary hypertension
   </td>
   <td>Primary pulmonary hypertension
   </td>
   <td>11399002
   </td>
   <td>Pulmonary arterial hypertension
   </td>
  </tr>
  <tr>
   <td>I27.2
   </td>
   <td>
    Other secondary pulmonary hypertension	
   </td>
   <td>Other secondary pulmonary hypertension
   </td>
   <td>88223008
   </td>
   <td>Secondary pulmonary hypertension
   </td>
  </tr>
  <tr>
   <td>I27.20
   </td>
   <td>
    Pulmonary hypertension, unspecified
   </td>
   <td>Pulmonary hypertension, unspecified
<p>
Pulmonary hypertension NOS
   </td>
   <td>70995007
   </td>
   <td>PHT - Pulmonary hypertension
   </td>
  </tr>
  <tr>
   <td>I27.21
   </td>
   <td>
    Secondary pulmonary arterial hypertension
   </td>
   <td>Secondary pulmonary arterial hypertension (Associated) (drug-induced) (toxin-induced) 
<p>
pulmonary arterial hypertension NOS (Associated) drug-induced) (toxin-induced) (secondary) 
<p>
group 1 pulmonary hypertension
   </td>
   <td>88223008
   </td>
   <td>Secondary pulmonary hypertension
   </td>
  </tr>
  <tr>
   <td>I27.22
   </td>
   <td>
    Pulmonary hypertension due to left heart disease
   </td>
   <td>Pulmonary hypertension due to left heart disease
<p>
Group 2 pulmonary hypertension
   </td>
   <td>472790001
   </td>
   <td>	
<p>
Pulmonary hypertension due to left heart disease
   </td>
  </tr>
  <tr>
   <td>I27.23
   </td>
   <td>
    Pulmonary hypertension due to lung diseases and hypoxia
   </td>
   <td>Pulmonary hypertension due to lung diseases and hypoxia
<p>
Group 3 pulmonary hypertension
   </td>
   <td>697910001
   </td>
   <td>Pulmonary hypertension due to lung disease and/or hypoxia
   </td>
  </tr>
  <tr>
   <td>I27.24
   </td>
   <td>
    Chronic thromboembolic pulmonary hypertension
   </td>
   <td>Chronic thromboembolic pulmonary hypertension
<p>
Group 4 pulmonary hypertension
   </td>
   <td>233947005
   </td>
   <td>Chronic thromboembolic pulmonary hypertension
   </td>
  </tr>
  <tr>
   <td>I27.29
   </td>
   <td>
    Other secondary pulmonary hypertension
   </td>
   <td>Other secondary pulmonary hypertension
<p>
Group 5 pulmonary hypertension
   </td>
   <td>88223008
   </td>
   <td>Secondary pulmonary hypertension
   </td>
  </tr>
  <tr>
   <td>I27.83
   </td>
   <td>
    Eisenmenger's syndrome
   </td>
   <td>Eisenmenger's syndrome
   </td>
   <td>445928005
   </td>
   <td>Eisenmenger's syndrome
   </td>
  </tr>
  <tr>
   <td>P29.3
   </td>
   <td>
    Persistent fetal circulation
   </td>
   <td>Persistent fetal circulation
   </td>
   <td>233815004
   </td>
   <td>Persistent pulmonary hypertension of the newborn
   </td>
  </tr>
  <tr>
   <td>P29.30
   </td>
   <td>
    Pulmonary hypertension of newborn
   </td>
   <td>Pulmonary hypertension of newborn
   </td>
   <td>233815004
   </td>
   <td>Persistent pulmonary hypertension of the newborn
   </td>
  </tr>
  <tr>
   <td>P29.38
   </td>
   <td>
    Other persistent fetal circulation
   </td>
   <td>Other persistent fetal circulation
   </td>
   <td>233815004
   </td>
   <td>Persistent pulmonary hypertension of the newborn
   </td>
  </tr>
</table>
