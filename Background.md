# Background

The data available on PH subgroups are limited; databases of patients with PH and its subgroups are often small and come from disparate regions, without the possibility of readily pooling the data. Here are some thoughts on why raw PH data should be converted from the original data structure to OMOP CDM.

First of all, the ultimate goal for a researcher is to get more robust conclusions on real-world data. As the law of large numbers suggests, the larger the sample size, the more likely its characteristics will be close to the population ones. In other words, it is worth expanding the data. A cost-effective way to achieve this is to combine all available data sources [[1](#1)].

However, it is difficult to merge data without losing information since each dataset has its original purpose, objectives, structure, and terminology. A logical solution to address this problem would be to store data in some standardized format.

Moreover, data harmonization and federation have become a new paradigm for the analysis of health data and are considered as the future for research collaboration and real-world evidence generation in rare diseases. A successful example of such a federated data network is the European Health Data Evidence Network (EHDEN) [[2](#2)], which adopted the OMOP CDM as a core data model.

Among the advantages of standardizing to the OMOP CDM are:
* OMOP CDM is data agnostic, so users do not need to understand all database-specific schema details
* it relies on firmly controlled terminology that makes datasets comparable and concepts accessible for researchers
* its fixed structure simplifies application development (in a replication analysis, it has been reported that up to 80% less programming time was required in OMOP CDM than in the raw data [[3](#3)])

Therefore, the mapping of PH registry databases to the OMOP CDM allows researchers to use a broader base to generate more robust conclusions, as they can perform analyses across the many disparate real-world data assets available in OMOP CDM format [[4](#4)].



## References

<a id="1">[1]</a>
[Cheng HG, Phillips MR. Secondary analysis of existing data: opportunities and implementation. Shanghai Arch Psychiatry. 2014 Dec;26(6):371-5. doi: 10.11919/j.issn.1002-0829.214171. PMID: 25642115; PMCID: PMC4311114.](https://pubmed.ncbi.nlm.nih.gov/25642115/)

<a id="2">[2]</a>
[European Health Data Evidence Network](https://www.ehden.eu/)

<a id="3">[3]</a>
[Matcho A, Ryan P, Fife D, Reich C. Fidelity assessment of a clinical practice research datalink conversion to the OMOP common data model. Drug Saf. 2014 Nov;37(11):945-59. doi: 10.1007/s40264-014-0214-3. PMID: 25187016; PMCID: PMC4206771.](https://pubmed.ncbi.nlm.nih.gov/25187016/)

<a id="4">[4]</a>
[Biedermann P, Ong R, Davydov A, Orlova A, Solovyev P, Sun H, Wetherill G, Brand M, Didden EM. Standardizing registry data to the OMOP Common Data Model: experience from three pulmonary hypertension databases. BMC Med Res Methodol. 2021 Nov 2;21(1):238. doi: 10.1186/s12874-021-01434-3. PMID: 34727871; PMCID: PMC8565035.](https://pubmed.ncbi.nlm.nih.gov/34727871/)
