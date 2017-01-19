# Welcome

This page will be used to showcase the clinical models developed for this project. The project team is continuously developing new applications and this page will be updated regularly with links to fully executable applications. The models are available in English and Swedish and no credentials are needed to test them.  

**Feel free to give them a try!**
<br></br>

### <b>Applications</b>
----------
## Cardiology

<b>ATRIA Stroke Risk Score</b>
####Description
- ATRIA (anticoagulation and risk factors in atrial fibrillation) stroke risk score is used to determine the risk of stroke in patients with atrial fibrillation. It is the sum of points assigned for the presence (or absence) of certain risk factors: previous stroke, age, sex, comorbidities (diabetes, congestive heart failure, hypertension), proteinuria, and eGFR < 45ml/min (or end stage renal disease) in the patient. The ATRIA stroke risk score takes a value between 0 - 15, and it is from this score that ATRIA stroke risk is predicted. A score between 0 - 5 predicts a risk of ischaemic stroke/TE less than 1%; a score of 6 predicts 1 - <2% risk; and a score >6 predicts ≥2% risk.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.ATRIA_stroke_risk_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.estimated_glomerular_filtration_rate.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.history_prior_medical_diagnosis.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_microalbumin.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ATRIA.v1.dsv?token=41545249412e7631:1546300799000:3dcf54b91961160aebb39860f3c22805&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ATRIA.v1.dsv?token=41545249412e7631:1546300799000:3dcf54b91961160aebb39860f3c22805&language=sv))
----------
<b>CHA2DS2-VASc Score</b>
####Description
- Risk stratification for stroke based on the CHA2DS2-VASc score defined by the European Society of Cardiology (ESC) guidelines for management of atrial fibrillation. The result is interpreted as 0p - low risk, 1p - intermediate risk, 2p or more - high risk. For specific risk rates, please view model description or reference [4].

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1
- openEHR-EHR-OBSERVATION.chadsvasc_score.v1

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/CHA2DS2-VASc.v1.dsv?token=434841324453322d564153632e7631:1546300799000:ae41a8cdd978eae9c92992f0dc10b9ff&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/CHA2DS2-VASc.v1.dsv?token=434841324453322d564153632e7631:1546300799000:ae41a8cdd978eae9c92992f0dc10b9ff&language=sv))
----------
<b>NYHA - New York Heart Association Functional Classification</b>
####Description
- The NYHA: New York Heart Association Functional Classification allocates patients with heart failure into one of 4 categories across patient symptoms and objective assessment via a questionnaire format related to their limitations, if any, during physical activity.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.nyha_questionnaire.v1 (NEW)
- openEHR-EHR-EVALUATION.nyha_classification.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/NYHA.v1.dsv?token=4e5948412e7631:1546300799000:8e910d27ef38dbcf65bd85dfc4988777&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/NYHA.v1.dsv?token=4e5948412e7631:1546300799000:8e910d27ef38dbcf65bd85dfc4988777&language=sv))
----------
<b>Thrombolysis in Myocardial Infarction Risk Index</b> (TRI)
####Description
- The thrombolysis in myocardial infarction risk index: TIMI Risk Index (TRI) is a simple bedside score that predicts 30-day mortality in ST-elevation myocardial infarction (STEMI) patients. The index provides a mortality estimate in patients with ACS (Acute Coronary Syndrome) using only blood pressure, heart rate, and age.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (Norwegian CKM)
- openEHR-EHR-OBSERVATION.timi_risk_index.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/TRI.v1.dsv?token=5452492e7631:1546300799000:80214541910854b64cabcd81cf3f197b&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/TRI.v1.dsv?token=5452492e7631:1546300799000:80214541910854b64cabcd81cf3f197b&language=sv))
----------
<b>TIMI for STEMI</b>
####Description
- The TIMI Score for STEMI (The Thrombolysis in Myocardial Infarction risk score for STEMI) derives from the InTIME II trial of 15,000 STEMI patients in a study which included the use of thrombolytics. 

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (Norwegian CKM)
- openEHR-EHR-OBSERVATION.timi_risk_for_stemi.v1 (NEW)
- openEHR-EHR-EVALUATION.killip_categorisation.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/TIMI_STEMI.v1.dsv?token=54494d495f5354454d492e7631:1546300799000:b09ce69af0d1c9a4f12a6c1cfcb4beb2&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/TIMI_STEMI.v1.dsv?token=54494d495f5354454d492e7631:1546300799000:b09ce69af0d1c9a4f12a6c1cfcb4beb2&language=sv))
----------
## Critical Care
<b>Modified Early Warning Score</b> (MEWS)
####Description
- MEWS acts as a 'track and trigger' system (reaction system) that is used to provide an objective indication of the degree of disease in a patient, so that actions can be put in at the right time.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.avpu.v1 (Norwegian CKM)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_temperature.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.mews.v1 (NEW)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.urine_output.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MEWS.v1.dsv?token=4d4557532e7631:1546300799000:95f3a5d781a0b2423b8a64558678ea17&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MEWS.v1.dsv?token=4d4557532e7631:1546300799000:95f3a5d781a0b2423b8a64558678ea17&language=sv))
///
<b>Alternative version</b>
####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MEWS_alt.v1.dsv?token=4d4557535f616c742e7631:1546300799000:8469438b213e200f31b6befe6a8c4615&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MEWS_alt.v1.dsv?token=4d4557535f616c742e7631:1546300799000:8469438b213e200f31b6befe6a8c4615&language=sv))
----------
<b>National Early Warning Score</b> (NEWS)
####Description
- NEWS (National Early Warning Score) is a clinical score developed to standardize an objective method used to indicate a patient's degree of clinical deterioration. The current version is issued by the UK Royal College of Physicians.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.avpu.v1 (Norwegian CKM)
- openEHR-EHR-OBSERVATION.blood pressure.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.body_temperature.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (OpenEHR CKM)
- openEHR-EHR-EVALUTAION.news_assessment.v1 (NEW)
- openEHR-EHR-OBSERVATION.news_uk_rcp.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.oxygen_therapy.v1 (NEW)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/NEWS.v1.dsv?token=4e4557532e7631:1546300799000:f952c2bcf75022bc22ebb9cecdd2ed7f&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/NEWS.v1.dsv?token=4e4557532e7631:1546300799000:f952c2bcf75022bc22ebb9cecdd2ed7f&language=sv))
----------
<b>Parkland Formula</b> 
####Description
- The Parkland formula for burns is used to estimate fluid requirements during the first 24 hours in burn patients. The formula: TBSA (%) x Wt (kg) x 4mL.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.body_weight.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.parkland_formula_for_burns.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/Parkland_Formula.v1.dsv?token=5061726b6c616e645f466f726d756c612e7631:1546300799000:1005ea78071e50f94b7887d096b1d122&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/Parkland_Formula.v1.dsv?token=5061726b6c616e645f466f726d756c612e7631:1546300799000:1005ea78071e50f94b7887d096b1d122&language=sv))
----------
## Elderly Care
<b>Downton Fall Risk Index</b> (DFRI)
####Description
- Downton Fall Risk Index is an established instrument that has been used for a long time and in different types of care. It is important to not only focus on the total score. Points in different areas provide important information about risk areas where appropriate actions should be taken. The risk factors are added together for a total of 0-11, where three or more points indicate a high risk of falling.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.downton_fall_risk_index.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/DFRI.v1.dsv?token=444652492e7631:1546300799000:1d7108e5135325ae75ac78a658210499&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/DFRI.v1.dsv?token=444652492e7631:1546300799000:1d7108e5135325ae75ac78a658210499&language=sv))
----------
<b>Mini Nutritional Assessment</b> (MNA) 
####Description
- The Mini Nutritional Assessment (MNA) is a risk assessment tool for malnutrition. The tool is validated to help detect geriatric patients age 65 and above who are malnourished or at risk of developing malnutrition.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.body_mass_index.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.mini_nutritional_assessment.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MNA.v1.dsv?token=4d4e412e7631:1546300799000:282684a5ba5df3f862bf759b18858364&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MNA.v1.dsv?token=4d4e412e7631:1546300799000:282684a5ba5df3f862bf759b18858364&language=sv))
----------
<b>Modified Norton Scale</b> (MNS)
####Description
- The Norton scale was devised in 1960 as an additive scale to facilitate the prediction and prevention of pressure sore development.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.modified_norton_scale.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MNS.v1.dsv?token=4d4e532e7631:1546300799000:80fbe9d0f75e231e8f6c99f59a752879&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MNS.v1.dsv?token=4d4e532e7631:1546300799000:80fbe9d0f75e231e8f6c99f59a752879&language=sv))
----------
<b>Risk Assessment Pressure Sore</b> (RAPS)
####Description
- The RAPS scale is a risk assessment scale for predicting pressure sore development. The RAPS scale may be useful in clinical practice for patients undergoing treatment in medical wards and wards for infectious diseases.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.raps_scale.v1 (NEW)
- openEHR-EHR-EVALUATION.raps_scale_assessment.v1 (NEW)


####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/RAPS.v1.dsv?token=524150532e7631:1546300799000:197c310251907fe2df3e539994d19606&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/RAPS.v1.dsv?token=524150532e7631:1546300799000:197c310251907fe2df3e539994d19606&language=sv))
----------
## Emergency Medicine
<b>ABC Score for massive transfusion</b>
####Description
- Assessment of Blood Consumption (ABC) Score is used for early and rapid estimation of the need for massive transfusion in acutely injured patients, using four simple clinical and bedside criteria: penetrating mechanism of injury, arrival systolic blood pressure of 90 mmHg or less, arrival heart rate of 120 bpm or greater, and positive FAST (focused assessment with sonography in trauma). The presence of any variable contributes one point to the total score giving a minimum score of 0 and a maximum possible score of 4. A score of 2 or greater is likely to require massive transfusion.
ABC score was the simplest and the quickest, but least accurate (13.1%), in an efficiency assessment of massive transfusion scoring systems, when compared with trauma associated severe haemorrhage (TASH) and emergency transfusion score (ETS).

####Archetype dependency
- openEHR-EHR-OBSERVATION.abc_score_massive_transfusion.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.imaging_exam-FAST.v1 (NEW)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ABC_massive_transfusion.v1.dsv?token=4142435f6d6173736976655f7472616e73667573696f6e2e7631:1546300799000:f116ac3223887878f943dbf44215e021&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ABC_massive_transfusion.v1.dsv?token=4142435f6d6173736976655f7472616e73667573696f6e2e7631:1546300799000:f116ac3223887878f943dbf44215e021&language=sv))
----------
<b>Alvarado Score</b>
####Description
- The Alvarado score was developed to assist in diagnosing appendicitis. A score ≤3p indicates low probability of appendicitis, whereas a CT scan is recommended for scores 4-6p. ≥7 warrants surgical consultation.

####Archetype dependency
- openEHR-EHR-OBSERVATION.alvarado_score.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/Alvarado.v1.dsv?token=416c76617261646f2e7631:1546300799000:a38bf2377f5a62ad421edfd193f8a924&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/Alvarado.v1.dsv?token=416c76617261646f2e7631:1546300799000:a38bf2377f5a62ad421edfd193f8a924&language=sv))
----------
<b> Appendicitis Inflammatory Response Score </b> (AIR Score)
####Description
- Scale used to determine the prognosis of patients presenting with suspected acute appendicitis. 

####Archetype dependency
- openEHR-EHR-OBSERVATION.air_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_c_reactive_protein.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.air_score_assessment.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/AIR.v1.dsv?token=4149522e7631:1546300799000:27cdcc885a8436693c42856b4d44a1f2&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/AIR.v1.dsv?token=4149522e7631:1546300799000:27cdcc885a8436693c42856b4d44a1f2&language=sv))
----------
<b>CRB-65</b>
####Description
- Clinical scoring system used to predict severity of community-acquired pneumonia, measured in 30-day mortality. CRB-65 is an acronym for Confusion, Respiratory rate, Blood pressure and age (over or equal to) 65.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.crb_65.v1 (NEW)
- openEHR-EHR-OBSERVATION.crb_65_questionnaire.v1 (NEW)
- openEHR-EHR-EVALUATION.crb_65_assessment.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/CRB-65.v1.dsv?token=4352422d36352e7631:1546300799000:b3269e368f69903d9272f0edc2c6c7a9&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/CRB-65.v1.dsv?token=4352422d36352e7631:1546300799000:b3269e368f69903d9272f0edc2c6c7a9&language=sv))
----------
<b>CURB-65</b>
####Description
- Scoring system used to predict severity of community-acquired pneumonia, measured in 30-day mortality. CRB-65 is an acronym for Confusion, blood Urea nitrogen level, Respiratory rate, Blood pressure and age (over or equal to) 65.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.curb_65.v1 (NEW)
- openEHR-EHR-OBSERVATION.curb_65_questionnaire.v1 (NEW)
- openEHR-EHR-EVALUATION.curb_65_assessment.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/CURB-65.v1.dsv?token=435552422d36352e7631:1546300799000:9cca3638674d879c4523e21e77c9e042&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/CURB-65.v1.dsv?token=435552422d36352e7631:1546300799000:9cca3638674d879c4523e21e77c9e042&language=sv))
----------
<b>Emergency Transfusion Score</b> (ETS)
####Description
- Emergency Transfusion Score (ETS) helps towards the prediction of Massive Transfusion (MT) risk in emergency admission patients - those requring PRBC (Packed red blood cells) and helps to avoid unnecessary cross-matching and transport of those with a low associated risk.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.ets.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/ETS.v1.dsv?token=4554532e7631:1546300799000:2e4d9699c5e3065ca65c8281b776341d&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/ETS.v1.dsv?token=4554532e7631:1546300799000:2e4d9699c5e3065ca65c8281b776341d&language=sv))
----------
<b>Glasgow Coma Scale</b> (GCS)
####Description
- Fifteen point scale used to assess impairment of consciousness in response to defined stimuli.

####Archetype dependency
- openEHR-EHR-OBSERVATION.glasgow_coma_scale.v1 (openEHR CKM)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/GCS.v1.dsv?token=4743532e7631:1546300799000:a13f234ff0cce0b9b3bd2b619fd380f3&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/GCS.v1.dsv?token=4743532e7631:1546300799000:a13f234ff0cce0b9b3bd2b619fd380f3&language=sv))
----------
<b>quick Sepsis Organ Failure Assessment</b> (qSOFA)
####Description
- qSOFA is an acronym for quick Sepsis Related Organ Failure Assessment. It is used to identify patients with suspected infection who have a greater risk of poor outcome outside of the intensive care unit. qSOFA consists of three criteria: altered mental state (GCS<15), fast respiratory rate (≥22 breaths per min), and low blood pressure (SBP≤100 mmHg). Each criteria is worth one point.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.qsofa.v1 (NEW)
- openEHR-EHR-EVALUATION.qsofa_assessment.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/qSOFA.v1.dsv?token=71534f46412e7631:1546300799000:01ab4f9ed555a4fe0ee7555fc017d713&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/qSOFA.v1.dsv?token=71534f46412e7631:1546300799000:01ab4f9ed555a4fe0ee7555fc017d713&language=sv))
----------
<b>Wells’ Criteria for DVT</b>
####Description
- The Wells’ DVT criteria can be used in the outpatient and emergency department setting. With a low risk (Wells’ Score <2) and a negative d-dimer the clinician can exclude the need for ultrasound to rule out DVT. 


####Archetype dependency
- openEHR-EHR-OBSERVATION.wells_criteria_dvt.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/Wells_DVT.v1.dsv?token=57656c6c735f4456542e7631:1546300799000:52c403343e4dfdd2502b7106b4976dbd&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/Wells_DVT.v1.dsv?token=57656c6c735f4456542e7631:1546300799000:52c403343e4dfdd2502b7106b4976dbd&language=sv))
----------
## Nephrology
<b>Charlson Comorbidity Index (CCI)</b>
####Description
- Charlson Comorbidity Index (CCI) Scoring System for use in estimating the prognosis for dialysis patients with comorbid conditions.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.cci_scoring_system.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/CCI.v1.dsv?token=4343492e7631:1546300799000:c06d112b9082ee9626f2f6ffaadb4fc7&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/CCI.v1.dsv?token=4343492e7631:1546300799000:c06d112b9082ee9626f2f6ffaadb4fc7&language=sv))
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
## Neurology
<b>Modified Fatigue Impact Scale</b> (MFIS) 
####Description
- The Modified Fatigue Impact Scale is used to rate and register the impact of fatigue on daily functioning in patients with multiple sclerosis. The instrument is useful for longterm tracking of current condition. It consists of 21 items which provides subscale assessment of the effects of fatigue in terms of physical, cognitive and psychosocial functioning. 

####Archetype dependencies
- openEHR-EHR-OBSERVATION.modified_fatigue_impact_scale.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MFIS.v1.dsv?token=4d4649532e7631:1546300799000:c1491ad71b4a3d5ea98ce7ff7fb39eaf&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MFIS.v1.dsv?token=4d4649532e7631:1546300799000:c1491ad71b4a3d5ea98ce7ff7fb39eaf&language=sv))
----------
<b>Modified Fatigue Impact Scale - shortened version</b> 
####Description
- The Modified Fatigue Impact Scale is used to rate and register the impact of fatigue on daily functioning in patients with multiple sclerosis. The instrument is useful for longterm tracking of current condition. This is the shortened version.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.modified_fatigue_impact_scale.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MFIS_shortened.v1.dsv?token=4d4649535f73686f7274656e65642e7631:1546300799000:6a3b71889ae63abbe38aaacb38a556a5&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MFIS_shortened.v1.dsv?token=4d4649535f73686f7274656e65642e7631:1546300799000:6a3b71889ae63abbe38aaacb38a556a5&language=sv))
----------
## Primary care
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
<b>Ideal Body Weight</b> (IBW)
####Description
- Ideal Body Weight (IBW) can be calculated in many ways and for varying purposes. This guideline relates to the Devine formula for calculating IBW as would be needed in order to assess medication doses appropriately and in cases when actual body weight must not be used. It is calculated from the height and weight with separate formulas for men and women.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.ideal_body_weight.v1 (NEW)

####Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/IBW.v1.dsv?token=4942572e7631:1546300799000:9546ca74e9e710d599008c55763d8ef9&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/IBW.v1.dsv?token=4942572e7631:1546300799000:9546ca74e9e710d599008c55763d8ef9&language=sv))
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
## Psychiatry


## Rheumatology


## Trauma Care

