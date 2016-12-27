# Welcome

This page will be used to showcase the clinical models developed for this project. The project team is continuously developing new applications and this page will be updated regularly with links to fully executable applications. The models are available in English and Swedish and no credentials are needed to test them.  

**Feel free to give them a try!**
<br></br>

### <b>Applications</b>
----------
<b>ABCD2 Score</b>
####Description
- The ABCD2 Score is a risk prediction tool developed to aid clinical assessment in determining the risk of subsequent stroke in patients presenting with TIA. It is based on five parameters including age, blood pressure, clinical features of the TIA, symptom duration and diabetes mellitus.

####Archetype dependency
- openEHR-EHR-EVALUATION.abcd2_score.v1 (NEW)
- openEHR-EHR-EVALUATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)


####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ABCD2.v1.dsv?token=41424344322e7631:1546300799000:29d369f63178b61a114751bf08656db9&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ABCD2.v1.dsv?token=41424344322e7631:1546300799000:29d369f63178b61a114751bf08656db9&language=sv))
----------
<b>ACR/EULAR Rheumatoid Arthritis</b>
####Description
- Criteria developed by the ACR (American College of Rheumatology)/EULAR (European League Against Rheumatism) working groups in 2010 used to identify early signs that would make a high likelihood of “definite RA” (Rheumatoid Arthritis) of otherwise undiagnosed patients with undifferentiated synovitis.

####Archetype dependency
- openEHR-EHR-OBSERVATION.acr_eular_ra_classification.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ACR-EULAR.v1.dsv?token=4143522d45554c41522e7631:1546300799000:bc317e8e201f225676a018d70a525273&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ACR-EULAR.v1.dsv?token=4143522d45554c41522e7631:1546300799000:bc317e8e201f225676a018d70a525273&language=sv))
----------
<b>AIR Score</b> (Appendicitis Inflammatory Response Score)
####Description
- Scale used to determine the prognosis of patients presenting with suspected acute appendicitis. 

####Archetype dependency
- openEHR-EHR-OBSERVATION.air_score.v1 (NEW)
- openEHR-EHR-EVALUATION.air_score_assessment.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_c_reactive_protein.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/AIR.v1.dsv?token=4149522e7631:1546300799000:27cdcc885a8436693c42856b4d44a1f2&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/AIR.v1.dsv?token=4149522e7631:1546300799000:27cdcc885a8436693c42856b4d44a1f2&language=sv))

----------
<b>Albumin Creatinine Ratio</b>
####Description
- Calculates urinary albumin:creatinine ratio (ACR). The ACR is a surrogate for microalbuminuria and can be used for screening and monitoring individuals with conditions such as diabetes and hypertension which put them at higher risk of developing kidney disease. ACR is typically used for staging and monitoring the progression of kidney disease.

####Archetype dependency
- openEHR-EHR-OBSERVATION.lab_test-microalbumin.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.acr_assessment_kdigo.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ACR.v1.dsv?token=4143522e7631:1546300799000:bdb8cfdc3f63a4868933dd208a31114b&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ACR.v1.dsv?token=4143522e7631:1546300799000:bdb8cfdc3f63a4868933dd208a31114b&language=sv))
----------
<b>Apgar Score</b>
####Description
- Calculation of the Apgar score as a simple, repeatable method to document the state of the newborn infant immediately after birth. The clinical score is derived from assessment of respiratory effort, heart rate, reflex irritability, muscle tone and skin colour.

####Archetype dependency
- openEHR-EHR-OBSERVATION.apgar.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/Apgar.v1.dsv?token=41706761722e7631:1514678400000:00feb8aef9ac627d547ff33dfb53eb1e&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/Apgar.v1.dsv?token=41706761722e7631:1514678400000:00feb8aef9ac627d547ff33dfb53eb1e&language=sv))
----------
<b>AS-18</b>
####Description
- AS-18 is a self-administered tool for screening and assessment of affective disorders. A score above 10 indicates presence of depression and/or hypomania/mania.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.as_18.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/AS-18.v1.dsv?token=41532d31382e7631:1546300799000:95cabf5da9db2abd32698652e07c49cf&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/AS-18.v1.dsv?token=41532d31382e7631:1546300799000:95cabf5da9db2abd32698652e07c49cf&language=sv))
----------
<b>ASRS-ADHD</b>
####Description
- The ASRS - adult ADHD Self-reporting scale (v1.1) has been adopted by the World Health Organization, and is also used in the large National Comorbidity Survey-Replication study (NCS-R). The scale is based on the DSM-IV current symptom traits and used to help differentiate individuals with and without ADHD.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.asrs_for_adhd.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ASRS.v1.dsv?token=415352532e7631:1546300799000:09d486687c501bf1ecf8483064fbd19b&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ASRS.v1.dsv?token=415352532e7631:1546300799000:09d486687c501bf1ecf8483064fbd19b&language=sv))
----------
<b>ASSIGN Score</b>
####Description
- The ASSIGN score was developed in 2006 at the University of Dundee, Scotland based on the SIGN (Scottish Intercollegiate Guidelines Network) method of ascertaining cardiovascular risk estimation. The term ASSIGN is derived from "ASSessing cardiovascular risk using SIGN" guidelines.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.assign_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_lipids.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ASSIGN.v1.dsv?token=41535349474e2e7631:1546300799000:b2e8159eb4e8dc235e52107a5fe2af73&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ASSIGN.v1.dsv?token=41535349474e2e7631:1546300799000:b2e8159eb4e8dc235e52107a5fe2af73&language=sv))
----------
<b>AUDIT-C</b>
####Description
- AUDIT-C is a three-item questionnaire used to screen for alcohol abuse. It is derived from the full Alcohol Use Disorders Identification Test (AUDIT). A score of ≥3 points for females and ≥4 points for males indicates alcohol misuse, whereas a score of 5 points or more is consistent with alcohol abuse and possible liver damage.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.audit-C.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/AUDIT-C.v1.dsv?token=41554449542d432e7631:1546300799000:e6dcb32d0cb05c0992a549e0572f062b&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/AUDIT-C.v1.dsv?token=41554449542d432e7631:1546300799000:e6dcb32d0cb05c0992a549e0572f062b&language=sv))
----------
<b>Body Mass Index</b> (BMI)
####Description
- Body Mass Index is a calculated ratio describing how an individual's body weight relates to the weight that is regarded as normal, or desirable, for the individual's height.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.body_mass_index.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)


####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/BMI.v1.dsv?token=424d492e7631:1546300799000:f9d8373aef9a0e001982a857d67500f8&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/BMI.v1.dsv?token=424d492e7631:1546300799000:f9d8373aef9a0e001982a857d67500f8&language=sv))

----------
<b>Body Surface Area (Dubois)</b> (BSA)
####Description
- The measured or calculated surface area of a human body, commonly referred to as BSA. Dubois' formula.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.body_surface_area.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/BSA_Dubois.v1.dsv?token=4253415f4475626f69732e7631:1546300799000:9e36d0093e20a698404d34acb6a954a7&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/BSA_Dubois.v1.dsv?token=4253415f4475626f69732e7631:1546300799000:9e36d0093e20a698404d34acb6a954a7&language=sv))

----------
<b>Body Surface Area (Mosteller)</b> (BSA)
####Description
- The measured or calculated surface area of a human body, commonly referred to as BSA. Mosteller's formula.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.body_surface_area.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/BSA_Mosteller.v1.dsv?token=4253415f4d6f7374656c6c65722e7631:1546300799000:b2011016fcc122ef331c7c10d7aefedb&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/BSA_Mosteller.v1.dsv?token=4253415f4d6f7374656c6c65722e7631:1546300799000:b2011016fcc122ef331c7c10d7aefedb&language=sv))
----------
<b>CAGE</b>
####Description
- CAGE is one of the most widely used screening instruments for detection of alcohol misuse and potential dependency. It consists of four questions related to alcohol use. A score of 2p or more indicates alcohol misuse, and should result in further investigation.

####Archetype dependency
- openEHR-EHR-OBSERVATION.cage.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/CAGE.v1.dsv?token=434147452e7631:1483477145668:bbc681ec4bef4f2c7c50521d4f4d5f03&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/CAGE.v1.dsv?token=434147452e7631:1483477145668:bbc681ec4bef4f2c7c50521d4f4d5f03&language=sv))
----------
<b>CDAI</b>
####Description
- Clinical disease activity index (CDAI) is a composite score for assessing disease activity in individuals with rheumatoid arthritis (RA). It is the numerical sum of four parameters: the number of tender (0 - 28) and swollen (0 - 28) joints the patient has, and the visual analogue scale scores for patient (0 - 10) and physician (0 - 10) global assessments of the level of disease activity [0.0 = low disease activity/patient doing very well; 10.0 = high disease activity/patient doing very poor].

####Archetype dependency
- openEHR-EHR-OBSERVATION.clinical_disease_activity_index.v1 (NEW)
- openEHR-EHR-OBSERVATION.provider_global_assessment_arthritis_activity.v1 (NEW)
- openEHR-EHR-OBSERVATION.patient_global_assessment_arthritis_activity.v1 (NEW)
- openEHR-EHR-OBSERVATION.disease_activity_index_joint_score.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/CDAI.v1.dsv?token=434441492e7631:1546300799000:4bfc296cf78e6bbaa2d3be1823bf06cb&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/CDAI.v1.dsv?token=434441492e7631:1546300799000:4bfc296cf78e6bbaa2d3be1823bf06cb&language=sv))
----------
<b>Centor Criteria</b>
####Description
- The Centor Criteria is a scoring system used to aid clinical assessment in determining value of testing and treatment in patients presenting with a sore throat. It consists of several factors, each contributing points to the total score generating a recommendation; (absence of) Cough (0-1), Swollen/tender anterior cervical nodes (0-1), Temperature >38° (0-1), Tonsillar exudate or swelling and  Age range (0-1), 45+ (-1), 15-44 (0), 3-14 (1)

####Archetype dependency
- openEHR-EHR-OBSERVATION.centor_criteria.v1 (NEW)
- openEHR-EHR-EVALUATION.centor_criteria.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/Centor_Criteria.v1.dsv?token=43656e746f725f43726974657269612e7631:1483477191992:708fe6bcdce7234987072b584c8908dc&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/Centor_Criteria.v1.dsv?token=43656e746f725f43726974657269612e7631:1483477191992:708fe6bcdce7234987072b584c8908dc&language=sv))
----------
<b>CHA2DS2-VASc Score</b>
####Description
- Risk stratification for stroke based on the CHA2DS2-VASc score defined by the European Society of Cardiology (ESC) guidelines for management of atrial fibrillation. The result is interpreted as 0p - low risk, 1p - intermediate risk, 2p or more - high risk. For specific risk rates, please view model description or reference [4].

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1
- openEHR-EHR-OBSERVATION.chadsvasc_score.v1

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/CHA2DS2-VASc.v1.dsv?token=434841324453322d564153632e7631:1546300799000:ae41a8cdd978eae9c92992f0dc10b9ff&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/CHA2DS2-VASc.v1.dsv?token=434841324453322d564153632e7631:1546300799000:ae41a8cdd978eae9c92992f0dc10b9ff&language=sv))
----------
<b>CIWA-Ar</b>
####Description
- Scale used to assess severity of alcohol withdrawal. The revised Clinical Institute Withdrawal Assessment for alcohol scale (CIWA-Ar) is a 10-item scale based on the following parameters: 	Use to assess severity of alcohol withdrawal. The revised Clinical Institute Withdrawal Assessment for alcohol scale (CIWA-Ar) is a 10-item scale based on the following parameters:Nausea and vomiting (0-7p, Tremor (0-7p), Paroxysmal sweats (0-7p), Anxiety (0-7p), Agitation (0-7p), Tactile disturbances (0-7p), Auditory disturbances (0-7p), Visual disturbances (0-7p), Headache, fullness in head (0-7p), and Orientation and clouding of sensorium (0-4p).

####Archetype dependencies
- openEHR-EHR-OBSERVATION.ciwa_ar_questionnaire.v1

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/CIWA-Ar.v1.dsv?token=434957412d41722e7631:1546300799000:d25e67d64339165612363b6a61559b91&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/CIWA-Ar.v1.dsv?token=434957412d41722e7631:1546300799000:d25e67d64339165612363b6a61559b91&language=sv))
----------
<b>Corrected Calcium</b>
####Description
- Calculates the corrected calcium level in individuals with hypoalbuminaemia.

####Archetype dependency
- openEHR-EHR-OBSERVATION.lab_test-calcium_phosphate.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-liver_function.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/Corrected_Calcium.v1.dsv?token=436f727265637465645f43616c6369756d2e7631:1546300799000:6c67ba2385202a2b81ee7b85b2ebb8a5&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/Corrected_Calcium.v1.dsv?token=436f727265637465645f43616c6369756d2e7631:1546300799000:6c67ba2385202a2b81ee7b85b2ebb8a5&language=sv))
----------
<b>CRB-65</b>
####Description
- Clinical scoring system used to predict severity of community-acquired pneumonia, measured in 30-day mortality. CRB-65 is an acronym for Confusion, Respiratory rate, Blood pressure and age (over or equal to) 65.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.crb_65.v1 (NEW)
- openEHR-EHR-EVALUATION.crb_65_assessment.v1 (NEW)
- openEHR-EHR-OBSERVATION.crb_65_questionnaire.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/CRB-65.v1.dsv?token=4352422d36352e7631:1546300799000:b3269e368f69903d9272f0edc2c6c7a9&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/CRB-65.v1.dsv?token=4352422d36352e7631:1546300799000:b3269e368f69903d9272f0edc2c6c7a9&language=sv))

----------
<b>CURB-65</b>
####Description
- Scoring system used to predict severity of community-acquired pneumonia, measured in 30-day mortality. CRB-65 is an acronym for Confusion, blood Urea nitrogen level, Respiratory rate, Blood pressure and age (over or equal to) 65.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.curb_65.v1 (NEW)
- openEHR-EHR-EVALUATION.curb_65_assessment.v1 (NEW)
- openEHR-EHR-OBSERVATION.curb_65_questionnaire.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/CURB-65.v1.dsv?token=435552422d36352e7631:1546300799000:9cca3638674d879c4523e21e77c9e042&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/CURB-65.v1.dsv?token=435552422d36352e7631:1546300799000:9cca3638674d879c4523e21e77c9e042&language=sv))
----------
<b>DAS28-CRP</b> 
####Description
- Disease activity score 28-CRP (DAS28-CRP) is a calculated score for assessing disease activity in individuals with rheumatoid arthritis (RA). It is calculated from a formula using four parameters: the number of tender Disease activity score 28-CRP (DAS28-CRP) is a calculated score for assessing disease activity in individuals with rheumatoid arthritis (RA). It is calculated from a formula using four parameters: the number of tender (0 - 28) and swollen (0 - 28) joints the patient has, the patient global assessment of disease activity (on a visual analogue scale 0.0 -100.0), and the patient's circulating level of the inflammatory biomarker C-reactive protein (CRP).

####Archetype dependencies
- openEHR-EHR-OBSERVATION.disease_activity_score_28_crp.v1 (NEW)
- openEHR-EHR-OBSERVATION.patient_global_assessment_arthritis_activity.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_c_reactive_protein.v1 (NEW)
- openEHR-EHR-OBSERVATION.disease_activity_index_joint_score.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/DAS28-CRP.v1.dsv?token=44415332382d4352502e7631:1546300799000:9f143b5250337fc1ff5a38c4de7d2cf1&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/DAS28-CRP.v1.dsv?token=44415332382d4352502e7631:1546300799000:9f143b5250337fc1ff5a38c4de7d2cf1&language=sv))
----------
<b>DAS28-ESR</b> 
####Description
- Disease activity score 28-ESR (DAS28-ESR) is a calculated score for assessing disease activity in individuals with rheumatoid arthritis (RA). It is calculated from a formula using four parameters: the number of tender (0 - 28) and swollen (0 - 28) joints the patient has, the patient global assessment of disease activity (on a visual analogue scale 0.0 -100.0), and the patient's erythrocyte sedimentation rate (ESR).

####Archetype dependencies
- openEHR-EHR-OBSERVATION.disease_activity_score_28_esr.v1 (NEW)
- openEHR-EHR-OBSERVATION.patient_global_assessment_arthritis_activity.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-esr.v1 (NEW)
- openEHR-EHR-OBSERVATION.disease_activity_index_joint_score.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/DAS28-ESR.v1.dsv?token=44415332382d4553522e7631:1546300799000:c560a70d375ca02abf1ef59ec1d568aa&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/DAS28-ESR.v1.dsv?token=44415332382d4553522e7631:1546300799000:c560a70d375ca02abf1ef59ec1d568aa&language=sv))
----------
<b>DASH for recurrent VTE</b> 
####Description
- The DASH Prediction Score is an instrument for risk assessment of recurring venous thromboembolism (VTE) in patients with first time unprovoked VTE, and thereby aid in evaluating the need for continous anticoagulant therapy. For specific risk rates, please see the detailed description.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.dash_for_recurrent_vte.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/DASH_VTE.v1.dsv?token=444153485f5654452e7631:1546300799000:996a78952adc51ebdb054ebeba18be49&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/DASH_VTE.v1.dsv?token=444153485f5654452e7631:1546300799000:996a78952adc51ebdb054ebeba18be49&language=sv))
----------
<b>Downton Fall Risk Index</b> (DFRI)
####Description
- Downton Fall Risk Index is an established instrument that has been used for a long time and in different types of care. It is important to not only focus on the total score. Points in different areas provide important information about risk areas where appropriate actions should be taken. The risk factors are added together for a total of 0-11, where three or more points indicate a high risk of falling.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.downton_fall_risk_index.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/DFRI.v1.dsv?token=444652492e7631:1546300799000:1d7108e5135325ae75ac78a658210499&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/DFRI.v1.dsv?token=444652492e7631:1546300799000:1d7108e5135325ae75ac78a658210499&language=sv))
----------
<b>Epworth Sleepiness Scale</b>
####Description
- The Epworth sleepiness scale is a self-administered questionnaire developed to measure daytime sleepiness, and can be used to identify a possible sleep disorder. A score ≤9p rates as normal. 10p or more indicates possible presence of sleep apnea or narcolepsy, which is rated by severity of condition; 10-15p mild, and ≥16p severe.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.epworth_sleepiness_scale.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ESS.v1.dsv?token=4553532e7631:1546300799000:c9a859d9cbb453b5d54dfcdca9b4a0b4&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ESS.v1.dsv?token=4553532e7631:1546300799000:c9a859d9cbb453b5d54dfcdca9b4a0b4&language=sv))
----------
<b>Estimated Average Glucose</b>
####Description
- Conversion of HbA1c to Estimated Average Glucose (eAG).

####Archetype dependencies
- openEHR-EHR-OBSERVATION.estimated_average_glucose.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/eAG.v1.dsv?token=6541472e7631:1546300799000:c3472ac935fa472ad7ec284e724c5cac&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/eAG.v1.dsv?token=6541472e7631:1546300799000:c3472ac935fa472ad7ec284e724c5cac&language=sv))
----------
<b>GAD-7</b> (Generalized Anxiety Disorder)
####Description
- This protocol is used to identify individuals with generalized anxiety disorder (GAD) and assess the severity of anxiety symptoms using a 7-item self-reported questionnaire (GAD-7).

####Archetype dependencies
- openEHR-EHR-OBSERVATION.generalized_anxiety_disorder_7.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/GAD-7.v1.dsv?token=4741442d372e7631:1546300799000:7cd11f1bf4e076a974f41396a03345b8&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/GAD-7.v1.dsv?token=4741442d372e7631:1546300799000:7cd11f1bf4e076a974f41396a03345b8&language=sv))

----------
<b>Glasgow Coma Scale</b> (GCS)
####Description
- Fifteen point scale used to assess impairment of consciousness in response to defined stimuli.

####Archetype dependency
- openEHR-EHR-OBSERVATION.glasgow_coma_scale.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/GCS.v1.dsv?token=4743532e7631:1546300799000:a13f234ff0cce0b9b3bd2b619fd380f3&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/GCS.v1.dsv?token=4743532e7631:1546300799000:a13f234ff0cce0b9b3bd2b619fd380f3&language=sv))

----------
<b>Glomerular Filtration Rate (CKD-EPI)</b>
####Description
- Calculation of glomerular filtration rate (GFR) to asssess renal function using the CKD-EPI equation.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.estimated_glomerular_filtration_rate.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.stages_chronic_kidney_disease.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/GFR_CKD-EPI.v1.dsv?token=4746525f434b442d4550492e7631:1546300799000:72fbba6d7307d85d33e95f973bc404fe&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/GFR_CKD-EPI.v1.dsv?token=4746525f434b442d4550492e7631:1546300799000:72fbba6d7307d85d33e95f973bc404fe&language=sv))

----------
<b>Glomerular Filtration Rate (Cockcroft-Gault)</b>
####Description
- Calculation of the estimated glomerular filtration rate based on serum creatine lab test result according to the Cockcroft-Gault formula.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.estimated_glomerular_filtration_rate.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.stages_chronic_kidney_disease.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/GFR_Cockcroft-Gault.v1.dsv?token=4746525f436f636b63726f66742d4761756c742e7631:1546300799000:5d298492c807cf1a54fb1622954b7e2a&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/GFR_Cockcroft-Gault.v1.dsv?token=4746525f436f636b63726f66742d4761756c742e7631:1546300799000:5d298492c807cf1a54fb1622954b7e2a&language=sv))
----------
<b>HAD</b> (The Hospital Anxiety and Depression Scale)
####Description
- The Hospital Anxiety and Depression Scale is used to measure levels of anxiety and/or depression in the setting of non-psychiatric hospital clinics. The scale is intended for screening and is not to be considered a diagnostic tool in itself. 

####Archetype dependencies
- openEHR-EHR-OBSERVATION.hospital_anxiety_and_depression_scale.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/HAD.v1.dsv?token=4841442e7631:1546300799000:c26d257cdf77254eef10e369c54e2a2c&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/HAD.v1.dsv?token=4841442e7631:1546300799000:c26d257cdf77254eef10e369c54e2a2c&language=sv))
----------
<b>Ideal Body Weight</b> (IBW)
####Description
- Ideal Body Weight (IBW) can be calculated in many ways and for varying purposes. This guideline relates to the Devine formula for calculating IBW as would be needed in order to assess medication doses appropriately and in cases when actual body weight must not be used. It is calculated from the height and weight with separate formulas for men and women.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.ideal_body_weight.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/IBW.v1.dsv?token=4942572e7631:1546300799000:9546ca74e9e710d599008c55763d8ef9&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/IBW.v1.dsv?token=4942572e7631:1546300799000:9546ca74e9e710d599008c55763d8ef9&language=sv))
----------
<b>Injury Severity Score</b> (ISS)
####Description
- Anatomical based scoring system for numerical description of the severity of injury in persons who have sustained trauma to mutiple body regions. ISS = A*A + B*B + C*C, where A, B and C are the AIS (abbreviated injury scale) scores assigned to the most severe injuries in the three most severely injured body regions (head/neck, face, chest, abdomen, extremities and skin). Possible AIS scores range from 0 = no injury to 5 = critical injury, while possible ISS ranges from 0 - 75. An unsurvivable injury (AIS score of 6) in any body region results in the individual automatically assigned an ISS of 75 - an injury incompatible with life. ISS shows linear correlation with hospitalisation, morbidity and mortality following trauma.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.injury_severity_score.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ISS.v1.dsv?token=4953532e7631:1546300799000:2c055844543615831795d634d86099ed&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ISS.v1.dsv?token=4953532e7631:1546300799000:2c055844543615831795d634d86099ed&language=sv))
----------
<b>International Prostate Symptom Score</b> (IPSS)
####Description
- The International Prostate Symptom Score (IPSS) is used to assist in the rapid diagnosis of BPH (Benign Prostatic Hyperplasia), as well as monitor the symptoms over time. A score of ≤7p indicates mild, 8-19 moderate and 20-35 severe symptoms.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.ipss_questionnaire.v1 (NEW)
- openEHR-EHR-EVALUATION.ipss_assessment.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/IPSS.v1.dsv?token=495053532e7631:1546300799000:00ddcdb6c789fb5233d99517d696cef8&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/IPSS.v1.dsv?token=495053532e7631:1546300799000:00ddcdb6c789fb5233d99517d696cef8&language=sv))
----------
<b>LDL Calculated</b>
####Description
- This application calculates LDL cholesterol, which is part of a full lipid profile. Calculated LDL cholesterol concentration is used for risk stratification of coronary heart disease (CHD) events. Furthermore, it is used to set goals for therapy (reduction of LDL cholesterol levels), to determine need for therapeutic lifestyle changes (TLC), and to determine whether cholesterol lowering drug therapy should be considered.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test-lipids.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/LDL.v1.dsv?token=4c444c2e7631:1546300799000:514f76df40e6fc2c0bfc3c4b6360f1dc&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/LDL.v1.dsv?token=4c444c2e7631:1546300799000:514f76df40e6fc2c0bfc3c4b6360f1dc&language=sv))
----------
<b>MADRS</b> (Montgomery Åsberg Depression Rating Scale)
####Description
- The purpose of the test is to give a detailed assessment of a patients current state of mind, that can be used as a tool to evaluate depression and suicidal tendencies. The rating should be based on a clinical interview moving from broadly phrased questions about symptoms to more detailed ones which allow a precise rating of severity. The interviewer must decide whether the rating lies on the defined scale steps (0, 2, 4, 6) or between them (1, 3, 5) and then report the appropriate number. The items should be rated with regards to how the patient has done over the past week.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.madrs.v1 (NEW)
- openEHR-EHR-EVALUATION.madrs_s_depression_assessment.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MADRS.v1.dsv?token=4d414452532e7631:1546300799000:441848f468a6b960bb0b321c873054af&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MADRS.v1.dsv?token=4d414452532e7631:1546300799000:441848f468a6b960bb0b321c873054af&language=sv))

----------
<b>MADRS-S</b> (Montgomery Åsberg Depression Rating Scale) (Self rated version)
####Description
- The purpose of this form is to give a detailed picture of your current state of mind. You should try to rate how you felt during the past three days. The form contains a variety of statements about how you can feel in different respects. The statements expressing varying degrees of discomfort, from the absence of discomfort to a maximum expressed discomfort. Choose the answer that you think best describes how you felt during the past three days. Do not think too long, try to work quickly.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.madrs.v1 (NEW)
- openEHR-EHR-OBSERVATION.madrs_s.v1 (NEW)
- openEHR-EHR-EVALUATION.madrs_s_depression_assessment.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MADRS-S.v1.dsv?token=4d414452532d532e7631:1546300799000:4f6294a58ce23a5c158ed966ff38acfc&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MADRS-S.v1.dsv?token=4d414452532d532e7631:1546300799000:4f6294a58ce23a5c158ed966ff38acfc&language=sv))
----------
<b>Mini Nutrional Assessment</b> (MNA) 
####Description
- The Mini Nutritional Assessment (MNA) is a risk assessment tool for malnutrition. The tool is validated to help detect geriatric patients age 65 and above who are malnourished or at risk of developing malnutrition.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.mini_nutritional_assessment.v1 (NEW)
- openEHR-EHR-OBSERVATION.body_weight.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.body_mass_index.v1 (OpenEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MNA.v1.dsv?token=4d4e412e7631:1546300799000:282684a5ba5df3f862bf759b18858364&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MNA.v1.dsv?token=4d4e412e7631:1546300799000:282684a5ba5df3f862bf759b18858364&language=sv))

----------
<b>Modified Early Warning Score</b> (MEWS)
####Description
- MEWS acts as a 'track and trigger' system (reaction system) that is used to provide an objective indication of the degree of disease in a patient, so that actions can be put in at the right time.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.avpu.v1 (Norwegian CKM)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_temperature.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.urine_output.v1 (NEW)
- openEHR-EHR-OBSERVATION.mews.v1 (NEW)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MEWS.v1.dsv?token=4d4557532e7631:1514678400000:1db139a03127b80da688132bd3091c1b&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MEWS.v1.dsv?token=4d4557532e7631:1514678400000:1db139a03127b80da688132bd3091c1b&language=sv))

----------
<b>Mini Nutritional Assessment</b> (MNA)
####Description
- The Mini Nutritional Assessment (MNA) is a risk assessment tool for malnutrition. The tool is validated to help detect geriatric patients age 65 and above who are malnourished or at risk of developing malnutrition.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.body_mass_index.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.mini_nutritional_assessment.v1 (NEW)


####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MNA.v1.dsv?token=4d4e412e7631:1514678400000:302800f32aa7d78781f2e76214df0c07&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MNA.v1.dsv?token=4d4e412e7631:1514678400000:302800f32aa7d78781f2e76214df0c07&language=sv))

----------
<b>Modified Norton Scale</b> (MNS)
####Description
- The Norton scale was devised in 1960 as an additive scale to facilitate the prediction and prevention of pressure sore development.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.modified_norton_scale.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MNS.v1.dsv?token=4d4e532e7631:1514678400000:6dbd82de6280e5642de702443c0c4471&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MNS.v1.dsv?token=4d4e532e7631:1514678400000:6dbd82de6280e5642de702443c0c4471&language=sv))

----------
<b>Obsessive-Compulsive Inventory - Revised</b> (OCI-R)
####Description
- This application is a self-report scale for assessing symptoms of Obsessive-Compulsive Disorder (OCD). It calculates the revised obsessive-compulsive inventory (OCI-R) score which indicates the level of distress symptoms experienced by an individual during the past month.


####Archetype dependencies
- openEHR-EHR-OBSERVATION.obsessive-compulsive_inventory_revised.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/OCI-R.v1.dsv?token=4f43492d522e7631:1514768400000:b35c8d36978c9e7aa569833e96b8e0e4&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/OCI-R.v1.dsv?token=4f43492d522e7631:1514768400000:b35c8d36978c9e7aa569833e96b8e0e4&language=sv))
----------
<b>Patient Health Questionnaire</b> (PHQ-9)
####Description
- The PHQ-9 relates to the 9 MDD (Major Depressive Disorder) module of the full PHQ and helps to assess the patient's degree of depression. The tool has an additional question which is not scored, but which helps the clinician get a sense of how impactful these symptoms are on their patient's life.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.patient_health_questionnaire_9.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/PHQ-9.v1.dsv?token=5048512d392e7631:1514764800000:ef13c777321f64dd87046da066a9ecd7&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/PHQ-9.v1.dsv?token=5048512d392e7631:1514764800000:ef13c777321f64dd87046da066a9ecd7&language=sv))
----------
<b>Quick Inventory of Depressive Symptomology</b> (QIDS)
####Description
- A self-reporting method to quantify depressive symptoms from patients across 16 multiple choice questions which relate to 9 depression symptoms. This assessment can aid patients and providers to measure depressive symptoms over time for monitoring purposes.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.quick_inventory_of_depressive_symptomology.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/QIDS.v1.dsv?token=514944532e7631:1514764800000:33ce5ebe96200c800286bba39cf789a5&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/QIDS.v1.dsv?token=514944532e7631:1514764800000:33ce5ebe96200c800286bba39cf789a5&language=sv))

----------
<b>quick Sepsis Organ Failure Assessment</b> (qSOFA)
####Description
- qSOFA is an acronym for quick Sepsis Related Organ Failure Assessment. It is used to identify patients with suspected infection who have a greater risk of poor outcome outside of the intensive care unit. qSOFA consists of three criteria: altered mental state (GCS<15), fast respiratory rate (≥22 breaths per min), and low blood pressure (SBP≤100 mmHg). Each criteria is worth one point.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.qsofa.v1 (NEW)
- openEHR-EHR-EVALUATION.qsofa_assessment.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/qSOFA.v1.dsv?token=71534f46412e7631:1514678400000:50094ad208b82300f369ba74f2f217bf&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/qSOFA.v1.dsv?token=71534f46412e7631:1514678400000:50094ad208b82300f369ba74f2f217bf&language=sv))

----------
<b>Risk Assessment Pressure Sore</b> (RAPS)
####Description
- The RAPS scale is a risk assessment scale for predicting pressure sore development. The RAPS scale may be useful in clinical practice for patients undergoing treatment in medical wards and wards for infectious diseases.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.raps_scale.v1 (NEW)
- openEHR-EHR-EVALUATION.raps_scale_assessment.v1 (NEW)


####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/RAPS.v1.dsv?token=524150532e7631:1514678400000:cc4eb02f5a09d46caa79168f20fa192e&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/RAPS.v1.dsv?token=524150532e7631:1514678400000:cc4eb02f5a09d46caa79168f20fa192e&language=sv))

----------
<b>Revised Oral Assessment Guide</b> (ROAG)
####Description
- ROAG is used to document oral health in nine areas: voice, lips, oral mucosa, tongue, gums, teeth, saliva, swallowing, and presence of any prostheses or implants.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.roag.v1 (NEW)
- openEHR-EHR-EVALUATION.roag_assessment.v1 (NEW)


####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ROAG.v1.dsv?token=524f41472e7631:1514678400000:b0b87f5ad25a1699b3b70c8ce3f0c1e3&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ROAG.v1.dsv?token=524f41472e7631:1514678400000:b0b87f5ad25a1699b3b70c8ce3f0c1e3&language=sv))
----------
<b>Social Phobia Inventory</b> (SPIN)
####Description
- The Social Phobia Inventory was derived by Duke University's Behavioural Science Department. It is used to measure and screen for the extent of social phobia and anxiety disorder through 17 questions that require self-assessment around the three important aspects of fear, avoidance and psychological discomfort.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.social_phobia_inventory.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/SPIN.v1.dsv?token=5350494e2e7631:1514764800000:9a43e63f161befb574f8afb32e706a4b&language=en.))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/SPIN.v1.dsv?token=5350494e2e7631:1514764800000:9a43e63f161befb574f8afb32e706a4b&language=sv))

----------
<b>Thrombolysis in Myocardial Infarction Risk Index</b> (TIMI)
####Description
- The thrombolysis in myocardial infarction risk index: TIMI Risk Index (TRI) is a simple bedside score that predicts 30-day mortality in ST-elevation myocardial infarction (STEMI) patients. The index provides a mortality estimate in patients with ACS (Acute Coronary Syndrome) using only blood pressure, heart rate, and age.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (Norwegian CKM)
- openEHR-EHR-OBSERVATION.timi_risk_index.v1 (NEW)


####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/TRI.v1.dsv?token=5452492e7631:1514768400000:17bb02e0b333d7b9a4f57dd74387a62a&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/TRI.v1.dsv?token=5452492e7631:1514768400000:17bb02e0b333d7b9a4f57dd74387a62a&language=sv))

----------
<b>Wells’ Criteria for DVT</b>
####Description
- The Wells’ DVT criteria can be used in the outpatient and emergency department setting. With a low risk (Wells’ Score <2) and a negative d-dimer the clinician can exclude the need for ultrasound to rule out DVT. 


####Archetype dependency
- openEHR-EHR-OBSERVATION.wells_criteria_dvt.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/Wells_DVT.v1.dsv?token=57656c6c735f4456542e7631:1514678400000:ac786fd99ac33814364e7e7d41580d58&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/Wells_DVT.v1.dsv?token=57656c6c735f4456542e7631:1514678400000:ac786fd99ac33814364e7e7d41580d58&language=sv))

----------