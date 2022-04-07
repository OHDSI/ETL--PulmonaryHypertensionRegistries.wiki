<!-- Typical Lab Tests for PH
6-Min walk test and its attributes like 'before/after exercise' and how to store them in OMOP CDM -->

Though the mapping of the lab tests with numeric or text results might look like a trivial task, it may cause difficulties when it comes to linked qualifiers. These tests nave potency to describe the disease in brand new fashion and help to evaluate meaningful clinical parameters for disease management update. The example of such a case is an event on event modification: the type of [precoordination](https://github.com/OHDSI/ETL--PulmonaryHypertensionRegistries/wiki/Terminology-Mapping#pre--and-post-coordination) used in source to define the unique circumstances of the test.

Let us take a six-minute walk test associated measurements. For example, blood pressure or heart rate can be measured before or after the test. So an appropriate standard target concept should be taken, i.e., '6 Min WT diastolic blood pressure (resting)' should be mapped to the ordinary [diastolic blood pressure](https://athena.ohdsi.org/search-terms/terms/4154790) while '6 Min WT diastolic blood pressure (end of walk)' to the [blood pressure--post exercise](https://athena.ohdsi.org/search-terms/terms/36305114). The same goes for the heart rate, '6 Min WT heart rate (resting)' should be mapped to the just [heart rate](https://athena.ohdsi.org/search-terms/terms/4239408) and '6 Min WT heart rate (end of walk)' to the post-exercise version of that test - [3042292](https://athena.ohdsi.org/search-terms/terms/3042292).  

If a test has some attributes, they should be stored in the CDM using one of the techniques suggested in the [How To Link Facts](https://github.com/OHDSI/ETL--PulmonaryHypertensionRegistries/wiki/How-to-link-facts).

For example, a six-minute test can be performed with a breathing assistance device like a face mask or a nasal cannula. In this case, besides the six-minute walk test itself that additional information should also be stored in the CDM. Here a record in the Observation table is created with the [use of supplemental oxygen](https://athena.ohdsi.org/search-terms/terms/36304401) concept as observation concept id and the [Oxygen administration by mask](https://athena.ohdsi.org/search-terms/terms/4162736) or the [Oxygen administration by nasal cannula (procedure)](https://athena.ohdsi.org/search-terms/terms/4155151) as value as concept id.

Another examples of such tests used in OMOP converted data are:


<table>
  <tr>
   <td>Source_code
   </td>
   <td>Event 1
   </td>
   <td>Logic relationship
   </td>
   <td>Event 2
   </td>
  </tr>
  <tr>
   <td>“Arterial O2 (SA pO2) while patient on supplemental oxygen|% “
   </td>
   <td>“Arterial O2 (SA pO2)|% “
   </td>
   <td>Has circumstances
   </td>
   <td>supplemental oxygen
   </td>
  </tr>
  <tr>
   <td>“Mean PCWP (during exercise)|mmHg”
   </td>
   <td>“Mean PCWP|mmHg”
   </td>
   <td>Has time context
   </td>
   <td>during exercise
   </td>
  </tr>
  <tr>
   <td>“Six min walk test: SBP (end of walk)|mmHg”
   </td>
   <td>“SBP|mmHg”
   </td>
   <td>Has time context
   </td>
   <td>end of walk
   </td>
  </tr>
  <tr>
   <td>“Six min walk test: SBP (end of walk)|mmHg”
   </td>
   <td>“SBP|mmHg”
   </td>
   <td>Part of test panel
   </td>
   <td>Six min walk test
   </td>
  </tr>
</table>
