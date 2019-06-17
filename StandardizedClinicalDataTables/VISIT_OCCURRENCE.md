The VISIT_OCCURRENCE table contains the spans of time a Person continuously receives medical services from one or more providers at a Care Site in a given setting within the health care system. Visits are classified into 4 settings: outpatient care, inpatient confinement, emergency room, and long-term care. Persons may transition between these settings over the course of an episode of care (for example, treatment of a disease onset). 

Field|Required|Type|Description
:------------------------|:--------|:-----|:-------------------------------------------------
|visit_occurrence_id|Yes|integer|A unique identifier for each Person's visit or encounter at a healthcare provider.|
|person_id|Yes|integer|A foreign key identifier to the Person for whom the visit is recorded. The demographic details of that Person are stored in the PERSON table.|
|visit_concept_id|Yes|integer|A foreign key that refers to a Concept identifier in the Standardized Vocabularies belonging to the 'Visit' Domain.|
|visit_start_date|No|date|The start date of the visit.|
|visit_start_datetime|Yes|datetime|The date and time when the visit started.|
|visit_end_date|No|date|The end date of the visit. If this is a one-day visit the end date should match the start date.|
|visit_end_datetime|Yes|datetime|The date and time when the visit ended.|
|visit_type_concept_id|Yes|Integer|A foreign key to the predefined Concept identifier in the Standardized Vocabularies reflecting the type of source data from which the visit record is derived from belonging to the 'Visit Type' vocabulary.|
|provider_id|No|integer|A foreign key to the provider in the provider table who was associated with the visit.|
|care_site_id|No|integer|A foreign key to the care site in the care site table that was visited.|
|visit_source_value|No|varchar(50)|The source code for the visit as it appears in the source data.|
|visit_source_concept_id|Yes|integer|A foreign key to a Concept that refers to the code used in the source.|
|admitted_from_concept_id|Yes|integer|A foreign key to the predefined concept in the Visit Domain reflecting where the patient was admitted from.|
|admitted_from_source_value|No|varchar(50)|The source code for where the patient was admitted from as it appears in the source data.|
|discharge_to_concept_id|Yes|integer|A foreign key to the predefined Concept in the Visit Domain reflecting where the patient was discharged to (discharge disposition).|
|discharge_to_source_value|No|varchar(50)|The source code for the discharge disposition as it appears in the source data.|
|preceding_visit_occurrence_id|No|integer|A foreign key to the VISIT_OCCURRENCE table of the visit immediately preceding this visit|

### Conventions 

No.|Convention Description
:--------|:------------------------------------   
| 1  | A Visit Occurrence is recorded for each engagement of a patient with the healthcare system. It reflects the constellation of such engagement, not an actual concrete healthcare institution.|
| 2  | Valid Visit Concepts belong to the 'Visit' domain.|
| 3  | Standard Visit Concepts are defined hierarchically, rolling up into 12 top concepts:<br><ul><li>581478 "Ambulance Visit"</li><li>38004193 "Case Management Visit"</li><li>262 "Emergency Room and Inpatient Visit"</li><li>9203 "Emergency Room Visit"</li><li>581476 "Home Visit"</li><li>38004311 "Inpatient Hospice"</li><li>9201 "Inpatient Visit"</li><li>32036 "Laboratory Visit"</li><li>42898160 "Non-hospital institution Visit"</li><li>9202 "Outpatient Visit"</li></ul>Note that there is a combined "ER and Inpatient Visit" because it is close to impossible to separate the two in many EHR system. |
| 4  | Handling of death: Visits are not used to indicate a patient's death. If the source data contains death information in a visit context the date should be derived (admission or discharge) and placed into the death_datetime field of the PERSON table. For details, see [there](https://github.com/OHDSI/CommonDataModel/wiki/VISIT_OCCURRENCE/_edit).|
| 5  | Source Concepts from a number of vocabularies are mapped into Standard Visit Concepts. Visit Concepts form a hierarchy. Therefore, the most detailed Visit Concept should be picked or mapped to during ETL. It is no longer necessary to infer a top Concept from the hierarchy. |
| 6  | At any one day, there could be more than one visit. |
| 7  | One visit may involve multiple providers, in which case the ETL must specify how a single PROVIDER_ID is selected or leave the PROVIDER_ID field null. |
| 8  | One visit may involve multiple Care Sites, in which case the ETL must specify how a single CARE_SITE_ID is selected or leave the CARE_SITE_ID field null. |
| 9 | The discharge disposition (discharge_to_concept_id) should be filled with Visit concept. Death is no longer captured here. In addition to the Standard Visit Concepts the special concept 44814693 "Absent without leave" and 4021968 "Patient self-discharge against medical advice" can be used. |
| 10 | The preceding_visit_id can be used to link a visit immediately preceding the current visit. Note this is not symmetrical, and there is no such thing as a "following_visit_id". |
| 11 | Visit end dates are mandatory. If end dates are not provided in the source there are three ways in which to derive them:<br><ul><li>Outpatient Visit: visit_end_datetime = visit_start_datetime</li><li>Emergency Room Visit: visit_end_datetime = visit_start_datetime</li><li>Inpatient Visit: Usually there is information about discharge. If not, you should be able to derive the end date from the sudden decline of activity or from the absence of inpatient procedures/drugs.</li><li>Non-hospital institution Visits: Particularly for claims data, if end dates are not provided assume the visit is for the duration of month that it occurs.</li><li>For Inpatient Visits ongoing at the date of ETL, put date of processing the data into visit_end_datetime and visit_type_concept_id with 32220 "Still patient" to identify the visit as incomplete.</li><li>All other Visits: visit_end_datetime = visit_start_datetime.</li></ul>([THEMIS issue #13](https://github.com/OHDSI/Themis/issues/13)). |
