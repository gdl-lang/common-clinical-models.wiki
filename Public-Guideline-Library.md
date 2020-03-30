### Introduction

This page contains detailed information about the clinical decision support (CDS) applications - including links to fully executable apps in both English (ENG) and Swedish (SWE). 

Please note that the apps have been published for **demonstration purposes** only and should **NOT** be used to make medical decisions in their current state. 

### *Published Apps: 238*
----------
### <b>Categories by specialty</b>
_Select a medical specialty below to view the available apps._

[Anesthesia](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#anesthesia)

[Cardiology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#cardiology)

[Clinical Chemistry](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#clinical-chemistry)

[Emergency Medicine](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#emergency-medicine)

[Endocrinology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#endocrinology)

[Gastroenterology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#gastroenterology)

[Geriatrics](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#geriatrics)

[Hematology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#hematology)

[Intensive Care](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#intensive-care)

[Neonatology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#neonatology)

[Nephrology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#nephrology)

[Neurology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#neurology)

[Obstetrics](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#obstetrics)

[Oncology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#oncology)

[Orthopedic surgery](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#orthopedic-surgery)

[Pediatrics](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#pediatrics)

[Primary Care](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#primary-care)

[Psychiatry](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#psychiatry)

[Pulmonology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#pulmonology)

[Rheumatology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#rheumatology)

[Surgery](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#surgery)



[Trauma Care](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#trauma-care)

[Urology](https://github.com/gdl-lang/common-clinical-models/wiki/Public-Guideline-Library#urology)


----------
# Anesthesia
### <b>El-Ganzouri Risk Index for Difficult Airway</b> (EGRI)
#### Description
- El-Ganzouri Risk Index (EGRI) is used in patients undergoing general anesthesia to predict the difficult airway for endotracheal intubation. The preoperative prediction of difficult airway for intubation can reduce the incidence of catastrophic complications or unnecessary maneuvers.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.el_ganzouri_risk_index.v1 (NEW)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.el_ganzouri_risk_index_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/EGRI/1?language=en))
----------
# Cardiology
### <b>ABC Stroke Risk Score</b>
#### Description
- ABC-stroke score is a biomarker-based risk score for predicting stroke in individuals with atrial fibrillation. Points between 0.0 - 10.0 plotted on a nomogram are assigned to the individual based on each of A = the age (years), B = the plasma concentration of two biomarkers: cTnT-hs (cardiac troponin-T high-sensitivity) and NT-proBNP (N-terminal fragment B-type natriuretic peptide) both in ng/L, and C = a clinical history of prior stroke or transient ischaemic attack (TIA) answered as yes or no. The sum total of the points assigned for the four predictors is the ABC-stroke score and takes a value minimum = 0.0 and maximum = 30.0, and this score is used in predicting the 1-year and 3-year risk of stroke or systemic embolism (SE) in individuals with atrial fibrillation. An ABC-stroke score less than 4.0 predicts a 3-year risk of stroke/SE less than 1%; while the presence of a prior stroke or TIA implies a minimum score of 5.5 and 3-year risk of stroke/SE greater than 1%.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.history_prior_stroke_tia.v1 (NEW)
- openEHR-EHR-OBSERVATION.abc_stroke_risk_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-cardiac_enzymes.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-cardiac_hormones.v1 (NEW)
- openEHR-EHR-EVALUATION.abc_stroke_risk.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ABC_stroke_risk_score_combined/1?language=en))
----------
### <b>ACC/AHA Heart Failure Staging</b>
#### Description
- Describes stages of heart failure and provides recommendations for therapy by stage.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.acc_aha_heart_failure_staging.v1 (NEW)
- openEHR-EHR-EVALUATION.acc_aha_heart_failure_staging.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ACC-AHA_Heart_Failure_Staging/1?language=en))
----------
### <b>ACEF II Risk Score for Cardiac Surgery</b>
#### Description
- ACEF II Risk score predicts 30-day mortality after elective or emergency cardiac surgery. It is based on 5 variables, Age, Serum creatinine, ejection fraction, need for emergency surgery and hematocrit.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_creatinine.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.acef_ii_risk_score_for_cardiac_surgery.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ACEF-II_Score/1?language=en))
----------
### <b>ADAPT Protocol for Cardiac Event Risk</b>
#### Description
- ADAPT Protocol for Cardiac Event Risk

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.timi_risk_ua_nstemi.v1 (NEW)
- openEHR-EHR-EVALUATION.adapt_assignment.v1 (NEW)
- openEHR-EHR-OBSERVATION.adapt.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ADAPT/1?language=en))
----------
### <b>ATRIA Bleeding Risk Score</b>
#### Description
- A risk stratification score to predict warfarin-associated hemorrhage and guide physician decision-making regarding warfarin use in atrial fibrillation. This hemorrhage risk stratification scheme is based on the ATRIA (Anticoagulation and Risk Factors in Atrial Fibrillation) study and classifies individuals with atrial fibrillation as low, intermediate or high risk of major hemorrhage (fatal OR requiring ≥2 U of packed red blood cells OR hemorrhage into a critical anatomical site e.g intracranial or retroperitoneal). Points are assigned based on the presence of the following 5 easily assessable clinical variables: anemia = 3 points; severe renal disease (estimated glomerular filtration rate <30 ml/min or on dialysis) = 3 points; age ≥75 years = 2 points; prior bleeding = 1 point and hypertension = 1 point, with a minimum = 0 and a maximum = 10. Individuals with total score <4 are at low risk (0.8%) of warfarin-associated hemorrhage, score of 4 is intermediate risk (2.6 %) and score >4 is classified as high risk (5.8%). It has been validated as simple and effective particularly in predicting external hemorrhage risk, but is out-performed by HAS-BLED score, particularly in predicting risk of  internal hemorrhage.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.ATRIA_bleeding_risk_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.estimated_glomerular_filtration_rate.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.history_prior_medical_diagnosis.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.ATRIA_bleeding_risk_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ATRIA_bleeding_risk_score_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ATRIA_bleeding_risk_score_combined/1?language=sv))
----------
### <b>ATRIA Stroke Risk Score</b>
#### Description
- ATRIA (anticoagulation and risk factors in atrial fibrillation) stroke risk score is used to determine the risk of stroke in patients with atrial fibrillation. It is the sum of points assigned for the presence (or absence) of certain risk factors: previous stroke, age, sex, comorbidities (diabetes, congestive heart failure, hypertension), proteinuria, and eGFR < 45ml/min (or end stage renal disease) in the patient. The ATRIA stroke risk score takes a value between 0 - 15, and it is from this score that ATRIA stroke risk is predicted. A score between 0 - 5 predicts a risk of ischaemic stroke/TE less than 1%; a score of 6 predicts 1 - <2% risk; and a score >6 predicts ≥2% risk.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.ATRIA_stroke_risk_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.estimated_glomerular_filtration_rate.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.history_prior_medical_diagnosis.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_microalbumin.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ATRIA_stroke_risk_score_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ATRIA_stroke_risk_score_combined/1?language=sv))
----------
### <b>CHADS2 Score</b>
#### Description
- Risk stratification for stroke based on the CHADS2 score helping to determine the 1 year risk of an ischemic stroke in a non-anticoagulated patient with non-valvular atrial fibrillation. The result is interpreted as 0p - low risk, 1p - 2p - intermediate risk, 3p or more - high risk.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.chads2_score.v1 (NEW)
- openEHR-EHR-EVALUATION.chads2_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CHADS2_combined/1?language=en))
----------
### <b>CHA2DS2-VASc Score</b>
#### Description
- Risk stratification for stroke based on the CHA2DS2-VASc score defined by the European Society of Cardiology (ESC) guidelines for management of atrial fibrillation. The result is interpreted as 0p - low risk, 1p - intermediate risk, 2p or more - high risk. For specific risk rates, please view model description or reference [4].

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.chadsvasc_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/CHA2DS2-VASc_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/CHA2DS2-VASc_combined/1?language=sv))
----------
### <b>Corrected QT Interval (QTc) Calculator</b>
#### Description
- Calculates the corrected QT interval (QTc), which is an estimate of the QT interval at a heart rate of 60 beats per minute (bpm). QTc allows comparison of QT values over time at different heart rates and improves detection of patients at increased risk of arrhythmias. QTc is expressed in milliseconds and is estimated using the heart rate (bpm) and QT interval (milliseconds) as variously expressed by the Bazett, Fredericia, Framingham and Hodges formulae. QTc is prolonged if > 440ms in men or > 460ms in women, and associated with increased risk of torsades de pointes if > 500ms in any sex. QTc is abnormally short if < 350ms.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.ecg.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/QTc_Calculation/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/QTc_Calculation/1?language=sv))
----------
### <b>CRUSADE Score</b>
#### Description
- Crusade score for post MI bleeding risk provides a way to stratify the risk of bleeding for patients after NSTEMI and STEMI.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.creatinine_clearance_cockcroft_gault_equation.v1 (NEW)
- openEHR-EHR-OBSERVATION.crusade_score_for_post_mi_bleeding_risk.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.crusade_bleeding_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/CRUSADE_for_post-MI_bleeding_risk_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/CRUSADE_for_post-MI_bleeding_risk_combined/1?language=sv))
----------
### <b>DASH Prediction Score for Recurrent VTE</b>
#### Description
- The DASH Prediction Score is an instrument for risk assessment of recurring venous thromboembolism (VTE) in patients with first time unprovoked VTE, and thereby aid in evaluating the need for continous anticoagulant therapy. For specific risk rates, please see the detailed model description.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.dash_for_recurrent_vte.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/DASH_for_recurrent_VTE_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/DASH_for_recurrent_VTE_combined/1?language=sv))
----------
### <b>Duke Criteria</b>
#### Description
- Diagnostic criteria for classifying endocarditis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.duke_criteria_for_infective_endocarditis.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Duke_Criteria_for_IE/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Duke_Criteria_for_IE/1?language=sv))
----------
### <b>Emergency Department Assessment of Chest Pain Score</b> (EDACS)
#### Description
- Emergency Department Assessment of Chest Pain Score (EDACS) provides a method to identify patients with a low risk of a major cardiac adverse event.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.emergency_department_assessment_of_chest_pain_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Emergency_department_assessment_of_chest_pain_score/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Emergency_department_assessment_of_chest_pain_score/1?language=sv))
----------
### <b>Emergency Department Assessment of Chest Pain Score</b> (EDACS-ADP)
#### Description
- Emergency Department Assessment of Chest Pain Score (EDACS) provides a method to identify patients with a low risk of a major cardiac adverse event.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.emergency_department_assessment_of_chest_pain_score.v1 (NEW)
- openEHR-EHR-EVALUATION.edacs_adp_evaluation.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/EDACS-ADP/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/EDACS-ADP/1?language=sv))
----------
### <b>Emergency Heart Failure Mortality Risk Grade</b> (EHMRG)
#### Description
- The Emergency Heart Failure Mortality Risk Grade (EHMRG) provides a 7 day estimate of mortality among emergency CHF (Congestive Heart Failure) patients.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.emergency_hf_mortality_risk_grade.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/EHMRG/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/EHMRG/1?language=sv))
----------
### <b>EuroSCORE II</b>
#### Description
- The European System for Cardiac Operative Risk Evaluation (EuroSCORE) II was developed based on a patient database and predicts risk of in-hospital mortality after major cardiac surgery.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.euroscore_ii.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/EuroSCORE_II/1?language=en))
----------
### <b>Framingham CHD Risk Score</b>
#### Description
- The Framingham CHD (Coronary Artery Disease)  Risk Score estimates the risk of heart attack in 10 years.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.framingham_chd_risk_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-lipids.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.framingham_chd_risk_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Framingham_CHD_combined/1?language=en))
----------
### <b>Get With The Guidelines in Heart Failure Risk Score</b> (GWTG-HF)
#### Description
- The GWTG-HF (Get With The Guidelines in Heart failure) Risk Score estimates risk among heart failure patients using routinely collected clinical data.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.gwtg_hf.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/GWTG_HF/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/GWTG_HF/1?language=sv))
----------
### <b>Global Registry of Acute Coronary Events</b> (GRACE)
#### Description
- GRACE [Global Registry of Acute Coronary Events] acute coronary syndrome (ACS) risk estimates admission-6-month mortality for patients with ACS.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.grace_acs_risk.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/GRACE_ACS/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/GRACE_ACS/1?language=sv))
----------
### <b>HAS-BLED Bleeding Risk Score</b> (HAS-BLED)
#### Description
- HAS-BLED bleeding risk score estimates risk of major bleeding for patients on anticoagulation for atrial fibrillation.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.alcohol_use.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.has_bled.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-alp.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-alt.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-ast.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-bilirubin.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_creatinine.v1 (NEW)
- openEHR-EHR-EVALUATION.has_bled_assessment.v1 (NEW)


#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/HAS-BLED.v1.dsv?token=4841532d424c45442e7631:1546300799000:811ed40431829f1ab857157f279143a3&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/HAS-BLED.v1.dsv?token=4841532d424c45442e7631:1546300799000:811ed40431829f1ab857157f279143a3&language=sv))
----------
### <b>HEMORR2HAGES Score</b>
#### Description
- The HEMORR2HAGES score is used to assess and divide patients in terms of risk of bleeding after anticoagulation for atrial fibrillation.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.haemorr2hages_score_for_major_bleeding_risk.v1 (NEW)


#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Haemorr2hages/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Haemorr2hages/1?language=sv))
----------
### <b>Hemorrhage After Thrombolysis</b> (HAT)
#### Description
- HAT (Hemorrhage After Thrombolysis) Score for Predicting Post-tPA Hemorrhage provides an assessment of the risk of hemorrhage after tPA.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.nihss.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_glucose.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.haemorrhage_after_thrombolysis_score.v1 (NEW)
- openEHR-EHR-EVALUATION.haemorrhage_after_thrombolysis_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Hemorrhage_After_Thrombolysis_combined/1?language=en))
----------
### <b>Infective Endocarditis Mortality Risk Score</b>
#### Description
- Provides a 6-month mortality prediction for patients with a diagnosis of infective endocarditis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.nyha_heart_failure_score.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.infective_endocarditis_mortality_risk_score.v1 (NEW)
- openEHR-EHR-EVALUATION.infective_endocarditis_mortality_risk_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Infective_endocarditis_mortality_risk_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Infective_endocarditis_mortality_risk_combined/1?language=sv))
----------
### <b>Mean Arterial Pressure</b> (MAP)
#### Description
- For clinical situations that require adjustment based on MAP rather than systolic blood pressure, as well as for patients with acute conditions where there is a concern for appropriate organ perfusion.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.blood.pressure.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MAP/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MAP/1?language=sv))
----------
### <b>Modified SOAR Score for Stroke</b>
#### Description
- The SOAR Score was originally derived by Myint et al in a UK-based prospectively-collected analysis from 2013 that investigated whether 4 static variables at presentation (stroke type, age, premorbid functional status, and Oxfordshire Community Stroke Project (OCSP) classification) accurately predicted early mortality

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.modified_soar_score_for_stroke.v0 (NEW)
- openEHR-EHR-EVALUATION.modified_soar_score_for_stroke.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Modified_SOAR_Score_for_Stroke/1?language=en))
----------
### <b>New York Heart Association Functional Classification</b> (NYHA)
#### Description
- The NYHA: New York Heart Association Functional Classification allocates patients with heart failure into one of 4 categories across patient symptoms and objective assessment via a questionnaire format related to their limitations, if any, during physical activity.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.nyha_questionnaire.v1 (NEW)
- openEHR-EHR-EVALUATION.nyha_classification.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/NYHA/1?language=en))
----------
### <b>Padua Prediction Score</b>
#### Description
- Determines anticoagulation need in hospitalized patients by risk of VTE.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.body_mass_index.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.padua_prediction_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Padua_prediction_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Padua_prediction_combined/1?language=sv))
----------
### <b>Rapid Arterial oCclusion Evaluation Scale for Stroke</b> (RACE)
#### Description
- RACE score is a rapid quantitative assessment tool to predict Large Vessel Occlusion (LVO) in patients with acute stroke. It is used in prehospital settings, by EMS providers to predict LVO in stroke patients and decide on transferring the patient to comprehensive stroke units.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.rapid_arterial_occlusion_evaluation.v1 (NEW)
- openEHR-EHR-EVALUATION.rapid_arterial_occlusion_evaluation_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/RACE/1?language=en))
----------
### <b>Rated Perceived Exertion Scale</b>
#### Description
- Rated Perceived Exertion (RPE) Scale helps to assess exercise intensity.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.rated_perceived_exertion_scale.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Rated_perceived_exertion_scale/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Rated_perceived_exertion_scale/1?language=sv))
----------
### <b>Revised Cardiac Risk Index (RCRI)</b>
#### Description
- RCRI (Revised Cardiac Risk Index) considers six risk factors to predicted an increased risk for cardiac complications. A patient's risk for perioperative cardiac complications increases with the number of present risk factors.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.rcri.v1 (NEW)
- openEHR-EHR-EVALUATION.rcri_assessment.v1(NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/RCRI/1?language=en))
----------
### <b>THRIVE Score for Stroke Outcome</b>
#### Description
- THRIVE Score for Stroke Outcome provides an estimated prognosis after an acute ischemic stroke.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.nihss.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.thrive_score_for_stroke_outcome.v1 (NEW)
- openEHR-EHR-EVALUATION.thrive_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/THRIVE_for_Stroke_combined/1?language=en))
----------
### <b>TIMI Risk Index (TRI)</b>
#### Description
- The thrombolysis in myocardial infarction risk index: TIMI Risk Index (TRI) is a simple bedside score that predicts 30-day mortality in ST-elevation myocardial infarction (STEMI) patients. The index provides a mortality estimate in patients with ACS (Acute Coronary Syndrome) using only blood pressure, heart rate, and age. For specific risk rates, please see the detailed description.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (Norwegian CKM)
- openEHR-EHR-OBSERVATION.timi_risk_index.v1 (NEW)
- openEHR-EHR-EVALUATION.timi_risk_index_assessment.v1 (NEW)


#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TRI_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TRI_combined/1?language=sv))
----------
### <b>TIMI Risk Score for Unstable Angina and NSTEMI</b>
#### Description
- The TIMI Risk Score for Unstable Angina/NSTEMI is the best known chest pain risk score tool, and is used to grade patients with anginal symptoms.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.timi_risk_ua_nstemi.v1 (NEW)
- openEHR-EHR-EVALUATION.timi_risk_ua_nstemi_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TIMI_UA_NSTEMI_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TIMI_UA_NSTEMI_combined/1?language=sv))
----------
### <b>TIMI Score for STEMI</b>
#### Description
- The TIMI Score for STEMI (The Thrombolysis in Myocardial Infarction risk score for STEMI) derives from the InTIME II trial of 15,000 STEMI patients in a study which included the use of thrombolytics. 

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (Norwegian CKM)
- openEHR-EHR-OBSERVATION.timi_risk_for_stemi.v1 (NEW)
- openEHR-EHR-EVALUATION.killip_categorisation.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TIMI_STEMI_combined/1?language=en))
----------
# Clinical Chemistry
### <b>Anion Gap</b> 
#### Description
- This tool helps to calculate the value of the anion gap, corrected anion gap and delta gap used in assessing an anion-gap metabolic acidosis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.anion_gap.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-serum_albumin.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.anion_gap_delta_ratio_evaluation.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Anion_gap_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Anion_gap_combined/1?language=sv))
----------
### <b>Arterial Blood Gas Analyser (ABG)</b> 
#### Description
- Arterial Blood Gas Analyser (ABG) helps to calculate the acid/base disturbances that can be ascertained from a patient's arterial blood gases/electrolytes and albumin.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.abg_analyser.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-serum_albumin.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ABG/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ABG/1?language=sv))
----------
### <b>Bicarbonate Deficit Calculator</b> 
#### Description
- This tool calculates an estimate of a patient's total body bicarbonate from their weight and bicarbonate level.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.bicarbonate_deficit.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Bicarbonate_Deficit/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Bicarbonate_Deficit/1?language=sv))
----------
### <b>Corrected Calcium</b> 
#### Description
- Corrected calcium is the total calcium concentration in an individual when adjusted for the presence of hypoalbuminaemia in that individual. Because serum calcium (part of total calcium concentration) is principally bound to the plasma protein albumin, when levels of albumin are low it results in a falsely low total calcium concentration. The Payne formula performs the necessary adjustments to determine the actual total calcium concentration in individuals with hypoalbuminaemia: corrected calcium = serum calcium  + 0.8 * [(40 - serum albumin) / 10]. Serum calcium is measured in mg/dl, serum albumin is measured in g/L and 40 in the equation refers to 40 g/L which is the assumed population normal for albumin.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test-calcium_phosphate.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-liver_function.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Calcium_corrected/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Calcium_corrected/1?language=sv))
----------
### <b>Creatinine Clearance Cockcraft-Gault</b> 
#### Description
- This tool provides a method to calculate Creatinine clearance using the Cockcroft-Gault Equation.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.creatinine_clearance_cockcroft_gault_equation.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Creatinine_Clearance_Cockcroft_Gault/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Creatinine_Clearance_Cockcroft_Gault/1?language=sv))
----------
### <b>Estimated Average Glucose</b> (eAG)
#### Description
- Conversion of HbA1c to Estimated Average Glucose (eAG) in accordance with: (eAG = 1,5944 x A1c - 2,5944)

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.estimated_average_glucose.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Estimated_Average_Glucose/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Estimated_Average_Glucose/1?language=sv))
----------
### <b>Sodium correction for Hyperglycemia</b>
#### Description
- This tool calculates the actual sodium level in patients with hyperglycemia which is calculated from the measured level of glucose and sodium.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.sodium_correction_for_hyperglycemia.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_glucose.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-serum_sodium.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Sodium_correction_for_Hyperglycemia/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Sodium_correction_for_Hyperglycemia/1?language=sv))
----------
### <b>Winter Formula</b> 
#### Description
- Winters' Formula for Metabolic Acidosis Compensation helps to calculate the expected respiratory compensation needed for a purely metabolic acidosis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.winters_formula_for_metabolic_acidosis_compensation.v1

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Winters_Metabolic_Acidosis_Compensation/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Winters_Metabolic_Acidosis_Compensation/1?language=sv))

----------
# Emergency Medicine
### <b>Alvarado Score</b>
#### Description
- The Alvarado score was developed to assist in diagnosing appendicitis. A score ≤3p indicates low probability of appendicitis, whereas a CT scan is recommended for scores 4-6p. ≥7 warrants surgical consultation.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.alvarado_score.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/Alvarado.v1.dsv?token=416c76617261646f2e7631:1546300799000:a38bf2377f5a62ad421edfd193f8a924&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/Alvarado.v1.dsv?token=416c76617261646f2e7631:1546300799000:a38bf2377f5a62ad421edfd193f8a924&language=sv))
----------
### <b> Appendicitis Inflammatory Response Score </b> (AIR Score)
#### Description
- Scale used to determine the prognosis of patients presenting with suspected acute appendicitis. 

#### Archetype dependency
- openEHR-EHR-OBSERVATION.air_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_c_reactive_protein.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.air_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/AIR/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/AIR/1?language=sv))
----------
### <b>CRB-65</b>
#### Description
- Clinical scoring system used to predict severity of community-acquired pneumonia, measured in 30-day mortality. CRB-65 is an acronym for Confusion, Respiratory rate, Blood pressure and age (over or equal to) 65.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.crb_65.v1 (NEW)
- openEHR-EHR-OBSERVATION.crb_65_questionnaire.v1 (NEW)
- openEHR-EHR-EVALUATION.crb_65_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CRB-65/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CRB-65/1?language=sv))
----------
### <b>CURB-65</b>
#### Description
- Scoring system used to predict severity of community-acquired pneumonia, measured in 30-day mortality. CRB-65 is an acronym for Confusion, blood Urea nitrogen level, Respiratory rate, Blood pressure and age (over or equal to) 65.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.curb_65.v1 (NEW)
- openEHR-EHR-OBSERVATION.curb_65_questionnaire.v1 (NEW)
- openEHR-EHR-EVALUATION.curb_65_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CURB-65/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CURB-65/1?language=sv))
----------
### <b>Emergency Transfusion Score</b> (ETS)
#### Description
- Emergency Transfusion Score (ETS) helps towards the prediction of Massive Transfusion (MT) risk in emergency admission patients - those requring PRBC (Packed red blood cells) and helps to avoid unnecessary cross-matching and transport of those with a low associated risk.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.ets.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ETS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ETS_combined/1?language=sv))
----------
### <b>Glasgow-Blatchford Bleeding Score</b> 
#### Description
- A risk-stratification system for patients with acute upper-gastrointestinal bleeding (UGIB), to discriminate between patients at high or low risk of dying or rebleeding. The score is calculated based on clinical and laboratory variables only. A score above 0 (zero) implies the patient is at high risk of needing clinical intervention (transfusion, endoscopy or surgery), and correlates well with length of hospital stay and number of units of blood transfused. GBS is more sensitive than clinical and complete Rockall scores for identifying high-risk patients with acute UGIB.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.glasgow_blatchford_bleeding_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.history_prior_medical_diagnosis.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-full_urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/GBS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/GBS_combined/1?language=sv))
----------
### <b>Glasgow Coma Scale</b> (GCS)
#### Description
- Fifteen point scale used to assess impairment of consciousness in response to defined stimuli.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.glasgow_coma_scale.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/GCS/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/GCS/1?language=sv))
----------
### <b>Glasgow-Imrie Criteria</b> 
#### Description
- The Glasgow-Imrie Criteria for severity of acute pancreatitis provides an assessment of the severity of pancreatitis using eight laboratory values.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.glasgow_imrie_criteria_for_severity_of_acute_pancreatitis.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_glucose.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_ldh.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-serum_albumin.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_serum_calcium.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.glasgow_imrie_for_acute_pancreatitis_evaluation.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Glasgow-Imrie_Criteria_for_Acute_Pancreatitis_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Glasgow-Imrie_Criteria_for_Acute_Pancreatitis_combined/1?language=sv))
----------
### <b>HEART Score</b> 
#### Description
- HEART Score for MACE provides a 6-week prediction of the risk of having an adverse major cardiac event.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.heart_score_for_mace.v1 (NEW)
- openEHR-EHR-EVALUATION.heart_score_for_mace_assessment.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/HEART_Score.v1.dsv?token=48454152545f53636f72652e7631:1523836800000:e11a789d1c3cc14afc6ff4d8069bf145&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/HEART_Score.v1.dsv?token=48454152545f53636f72652e7631:1523836800000:e11a789d1c3cc14afc6ff4d8069bf145&language=sv))
----------
### <b>Pittsburgh Knee Rules</b> 
#### Description
- The Pittsburgh Knee Rules provides a method to exclude knee x-rays for patients whom haven't had prior knee surgery or emergency department evaluation, with an acute knee injury in the past 7 days.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.pittsburgh_knee_rules.v1 (NEW)
- openEHR-EHR-EVALUATION.pittsburgh_knee_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Pittsburgh_knee_rules_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Pittsburgh_knee_rules_combined/1?language=sv))
----------
### <b>Pulmonary Embolism Severity Index</b> (PESI)
#### Description
- Pulmonary embolism severity index (PESI) is a risk-scoring system used to predict the 30-day outcome (mortality and long-term morbidity) in individuals with pulmonary embolism (PE) using 11 non-laboratory based characteristics; including 2 demographic (age, male sex), 3 comorbid (cancer, heart failure, chronic lung disease) and 6 clinical (pulse ⩾ 110/min, systolic blood pressure < 100 mmHg, respiratory rate ⩾ 30/min, temperature < 36°C, altered mental status [disorientation, lethargy, stupor, or coma], arterial oxygen saturation < 90%). Points are assigned based on the presence of each characteristic and the sum of the 11 points assigned is used to categorize patients into risk classes: class I (score 0 - 65) is very low risk, class II (66 - 85) is low risk, class III (86 - 105) is intermediate risk, class IV (106 - 125) is high risk and class V (> 125) is very high risk. These classes correspond to 30-day mortality of 0.0-1.6%, 1.7-3.5%, 3.2-7.1%, 4.0-11.4% and 10.0-24.5% respectively. PESI has been internally and externally validated as having high sensitivity for predicting mortality and reliably identifies patients with PE who are at low risk of death and who are potential candidates for outpatient care.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_temperature.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.history_prior_medical_diagnosis.v1 (NEW)
- openEHR-EHR-OBSERVATION.indirect_oximetry.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulmonary_embolism_severity_index.v1 (NEW)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PESI_combined/1?language=en))
----------
### <b>quick Sepsis Organ Failure Assessment</b> (qSOFA)
#### Description
- qSOFA is an acronym for quick Sepsis Related Organ Failure Assessment. It is used to identify patients with suspected infection who have a greater risk of poor outcome outside of the intensive care unit. qSOFA consists of three criteria: altered mental state (GCS<15), fast respiratory rate (≥22 breaths per min), and low blood pressure (SBP≤100 mmHg). Each criteria is worth one point.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.qsofa.v1 (NEW)
- openEHR-EHR-EVALUATION.qsofa_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/qSOFA/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/qSOFA/1?language=sv))
----------
### <b>Revised Geneva Score</b> (rGeneva)
#### Description
- The rGeneva (revised) score for Pulmonary Embolism is a tool that helps to identify at risk groups for PE (Pulmonary Embolism).

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.geneva_score_revised_for_pe.v1 (NEW)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.geneva_score_revised_for_pe_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/rGeneva_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/rGeneva_combined/1?language=sv))
----------
### <b>Rapid emergency medicine score</b> (REMS)
#### Description
- Rapid emergency medicine score (REMS) predicting in-hospital mortality in nonsurgical adult patients presenting to the ED.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.glasgow_coma_scale.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.rems.v0 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.rems_assessment.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/REMS/1?language=en))
----------
### <b>San Francisco Syncope Rule</b> (SFSR)
#### Description
- The SFSR (San Francisco Syncope Rule) identifies patients with high-risk of syncope.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood.pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.san_francisco_syncope_rule.v1 (NEW)
- openEHR-EHR-EVALUATION.san_francisco_syncope_rule.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/SFSR/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/SFSR/1?language=sv))
----------
### <b>Shock Index</b>
#### Description
- Shock index is the ratio of Heart rate to systolic blood pressure and is considered more sensitive in identifying occult shock than individual vitals especially in the event of major trauma associated with severe hemorrhage.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.shock_index.v2 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Shock_Index/1?language=en))
----------
### <b>Simplified Pulmonary Embolism Severity Index</b> (sPESI)
#### Description
- The Simplified Pulmonary Embolism Severity Index predicts 30-day outcome of patients with pulmonary embolism.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood.pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.simplified_pesi.v1 (NEW)
- openEHR-EHR-EVALUATION.simplified_pesi_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Simplified_PESI_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Simplified_PESI_combined/1?language=sv))
----------
### <b>Vancouver Chest Pain Rule</b> (VCPR)
#### Description
- The Vancouver Chest Pain Rule (VCPR) is a fast evaluation tool to ascertain those patients with chest pain who are at low enough risk to allow to be discharged

#### Archetype dependency
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.vancouver_cpr_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Vancouver_CPR/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Vancouver_CPR/1?language=sv))
----------
### <b>Wells’ Criteria for DVT</b>
#### Description
- The Wells’ DVT criteria can be used in the outpatient and emergency department setting. With a low risk (Wells’ Score <2) and a negative d-dimer the clinician can exclude the need for ultrasound to rule out DVT. 

#### Archetype dependency
- openEHR-EHR-OBSERVATION.wells_criteria_dvt.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Wells_DVT_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Wells_DVT_combined/1?language=sv))
----------
### <b>Wells’ Criteria for DVT (D-Dimer)</b>
#### Description
- The Wells’ Criteria for DVT are used for evaluating the pre-test probability for deep vein thrombosis (DVT). Two points or greater indicates high probability of DVT.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.wells_criteria_dvt_d_dimer.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_d_dimer.v0 (NEW)
- openEHR-EHREVALUATION.wells_criteria_for_dvt_d_dimer_assessment.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Wells_DVT_D_Dimer_US_combined/1?language=en))
----------
### <b>Wells’ Criteria for pulmonary embolism</b>
#### Description
- Quantifies the risk of Pulmonary Embolism (PE).

#### Archetype dependency
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.wells_criteria_for_pulmonary_embolism.v1 (NEW)
- openEHR-EHR-EVALUATION.wells_criteria_for_pe_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Wells_Criteria_PE_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Wells_Criteria_PE_combined/1?language=sv))
----------
# Endocrinology
### <b>PEDIS Score for Diabetic Foot Ulcers</b>
#### Description
- The PEDIS Scoring system for diabetic foot ulcer considers five attributes, Perfusion, Extent, Depth, Infection and Sensation (PEDIS). This predicts the risk for adverse outcome, which could be a non-healing ulcer, need for amputation or death at 6 months. This is applied only in hospitalized patients with diabetic foot ulcer.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.pedis_score_for_dibetic_foot_ulcer.v1 (NEW)
- openEHR-EHR-EVALUATION.pedis_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PEDIS_Score/0?language=en))
----------

# Gastroenterology
### <b>ABIC Score for Alcoholic Hepatitis</b>
#### Description
- ABIC Score predicting survival for Alcoholic Hepatitis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test_creatinine.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.inr.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-bilirubin.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.abic_score.v1 (NEW)
- openEHR-EHR-EVALUATION.abic_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ABIC/1?language=en))
----------
### <b>Child Pugh Score for Cirrhosis Mortality</b>
#### Description
- The Child pugh score for cirrhosis mortality score provides an estimate of the severity of cirrhosis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test-bilirubin.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-serum_albumin.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.child_pugh_score_for_cirrhosis_mortality.v1 (NEW)
- openEHR-EHR-EVALUATION.child_pugh_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Child_pugh_score_for_cirrhosis_combined/1?language=en))
----------
### <b>Harmless Acute Pancreatitis Score</b> (HAPS)
#### Description
- Identifies patients who do not require intensive care for their first episode of acute pancreatitis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.harmless_acute_pancreatitis_score.v1 (NEW)
- openEHR-EHR-EVALUATION.harmless_acute_pancreatitis_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Harmless_Acute_Pancreatitis_Score/1?language=en))
----------
### <b>Harvey-Bradshaw Index for Crohn's Disease</b> (HBI)
#### Description
- To register the Harvey-Bradshaw Index (HBI) for Crohn's Disease patients.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.hbi.v1 (NEW)
- openEHR-EHR-EVALUATION.hbi_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/HBI/1?language=en))
----------
### <b>Hepatic encephalopathy grades</b>
#### Description
- The Hepatic encephalopathy grading system uses the West Haven Criteria for staging hepatic encephalopathy.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.hepatic_encephalopathy_grades.v1 (NEW)
- openEHR-EHR-EVALUATION.hepatic_encephalopathy_grades_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Hepatic_encephalopathy_grades_combined/1?language=en))
----------
### <b>Model For End-Stage Liver Disease Score</b> (MELD)
#### Description
- Model For End-Stage Liver Disease (MELD) score is a measure of mortality risk in patients with end-stage liver disease. It is a reliable way of estimating disease severity, determining prognosis, and assigning organ allocation priority in patients with end-stage liver disease. It is the standard used by the Organ Procurement and Transplantation Network (OPTN) and determines who is the highest priority to receive liver transplants in the US. The score is calculated from a regression equation that includes serum sodium, creatinine and total bilirubin concentrations, the International Normalized Ratio for prothrombin time (INR) and whether or not the individual has had at least two dialysis sessions in the last week before serum creatinine was measured. It is based on a previous "Original MELD score" that is calculated using the same equation and the same set of variables, but does not include serum sodium concentration. MELD score is considered as good as the Child-Turcotte-Pugh (CTP) score in predicting short-term mortality in end-stage liver disease, as well as an accurate predictor of survival in patients with variceal bleeding, mortality in patients with cirrhosis who develop infections, mortality in patients with fulminant hepatic failure, alcoholic hepatitis and other forms of chronic liver disease.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test-coagulation_profile.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-liver_function.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.meld_score.v1

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MELD_score_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MELD_score_combined/1?language=sv))
----------
### <b>Ranson's Criteria for Pancreatitis Mortality</b>
#### Description
- The Ranson's criteria for pancreatitis mortality helps to calculate both on admission and at 48 hours after admission, the estimated mortality from pancreatitis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.ransons_criteria_for_pancreatitis_mortality.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-ast.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_ldh.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_serum_calcium.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_glucose.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-EVALUATION.ransons_criteria_pancreatitis_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Ransons_Criteria_Pancreatitis_Mortality_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Ransons_Criteria_Pancreatitis_Mortality_combined/1?language=sv))
----------
### <b>Simplified Autoimmune Hepatitis (AIH) Score</b>
#### Description
- Simplified Autoimmune Hepatitis (AIH) Score will be used for diagnoses autoimmune hepatitis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.simplified_autoimmune_hepatitis_aih_score.v1 (NEW)
- openEHR-EHR-EVALUATION.simplified_autoimmune_hepatitis_aih_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Simplified_Autoimmune_Hepatitis_AIH_Score_guideline/1?language=en))
----------
# Geriatrics
### <b>4A's Test for Delirium Screening</b>
#### Description
- The 4A's Test is used to screen for delirium in older patients. According to the result of a set of questions to the patient, a total score and an interpretation of the cognitive impairment is generated.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.aaaa_test.v1 (NEW)
- openEHR-EHR-EVALUATION.aaaa_test_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/4As_test/1?language=en))
----------
### <b>Abbreviated Mental Test 4</b> (AMT-4)
#### Description
- The Abbreviated Mental Test 4 (AMT-4) score assesses mental impairment in elderly patients. It is easy to use and yields a simple dichotomous outcome. The full AMT (AMT-9) has been shown to be infrequently and incorrectly used in practice. The AMT-4 has been shown to have statistically significant close correlation with the full AMT score throughout its range of values. 

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.abbreviated_mental_test_4.v1 (NEW)
- openEHR-EHR-EVALUATION.abbreviated_mental_test_4_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/amt-4/1?language=en))
----------
### <b>Abbey Pain Scale</b> (APS)
#### Description
- The Abbey pain scale for dementia patients (APS) is a tool to help grade the severity of pain in patients with advanced dementia.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.abbey_pain_scale_for_dementia_patients.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/APS.v1.dsv?token=4150532e7631:1546214400000:6fbae25e6c9c3fd58878a8d6290a8cfa&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/APS.v1.dsv?token=4150532e7631:1546214400000:6fbae25e6c9c3fd58878a8d6290a8cfa&language=sv))
----------
### <b>Downton Fall Risk Index</b> (DFRI)
#### Description
- Downton Fall Risk Index is an established instrument that has been used for a long time and in different types of care. It is important to not only focus on the total score. Points in different areas provide important information about risk areas where appropriate actions should be taken. The risk factors are added together for a total of 0-11, where three or more points indicate a high risk of falling.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.downton_fall_risk_index.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/DFRI.v1.dsv?token=444652492e7631:1546300799000:1d7108e5135325ae75ac78a658210499&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/DFRI.v1.dsv?token=444652492e7631:1546300799000:1d7108e5135325ae75ac78a658210499&language=sv))
----------
### <b>Modified Norton Scale</b> (MNS)
#### Description
- The Norton scale was devised in 1960 as an additive scale to facilitate the prediction and prevention of pressure sore development.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.modified_norton_scale.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MNS/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MNS/1?language=sv))
----------
### <b>Mini Nutritional Assessment</b> (MNA) 
#### Description
- The Mini Nutritional Assessment (MNA) is a risk assessment tool for malnutrition. The tool is validated to help detect geriatric patients age 65 and above who are malnourished or at risk of developing malnutrition.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.body_mass_index.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.mini_nutritional_assessment.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MNA.v1.dsv?token=4d4e412e7631:1546300799000:282684a5ba5df3f862bf759b18858364&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MNA.v1.dsv?token=4d4e412e7631:1546300799000:282684a5ba5df3f862bf759b18858364&language=sv))
----------
### <b>Risk Assessment Pressure Sore</b> (RAPS)
#### Description
- The RAPS scale is a risk assessment scale for predicting pressure sore development. The RAPS scale may be useful in clinical practice for patients undergoing treatment in medical wards and wards for infectious diseases.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.raps_scale.v1 (NEW)
- openEHR-EHR-EVALUATION.raps_scale_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/RAPS_Scale_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/RAPS_Scale_combined/1?language=sv))
----------
# Hematology
### <b>4 Ts for Heparin Inducerad Thrombocytopenia</b> (4Ts for HIT)
#### Description
- 4 Ts score for heparin induced thrombocytopenia (HIT). Differentiates patients with HIT from those with other causes of thrombocytopenia.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.four_ts_heparin_induced_thrombocytopenia.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/4TS_HIT_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/4TS_HIT_combined/1?language=sv))
----------
### <b>Absolute Lymphocyte Count</b> (ALC)
#### Description
- Serves as a surrogate for CD4 count in HIV patients who are naive to antiretroviral therapy in resource-limited areas.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.absolute_lymphocyte_count.v0 (NEW)
- openEHR-EHR-EVALUATION.absolute_lymphocyte_count.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Absolute_Lymphocyte_Count/1?language=en))
----------
### <b>Absolute Neutrophil Count</b> (ANC)
#### Description
- Absolute Neutrophil Count (ANC), used to assess neutropenic fever in chemotherapy patients.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count_anc.v1 (NEW)
- openEHR-EHR-EVALUATION.anc_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ANC/1?language=en))
----------
### <b>Ganzoni Equation for Iron Deficiency Anemia</b>
#### Description
- Absolute Neutrophil Count (ANC), used to assess neutropenic fever in chemotherapy patients.The equation to calculate total iron deficit in iron deficiency anemia.
#### Archetype dependencies
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.ganzoni_equation_for_iron_deficiency_anemia.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Ganzoni_equation_for_iron_deficiency_anemia/1?language=en))
----------
# Intensive Care
### <b>APACHE II Score</b>
#### Description
- APACHE II is a severity of disease classification system. It calculates a score based upon values of 12 routine physiologic measurements, age, and previous health status to provide a mortality prediction.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.apache_ii.v1 (NEW)
- openEHR-EHR-OBSERVATION.body_temperature.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-serum_sodium.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_serum_potassium.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_creatinine.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.apache_ii_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/APACHE_II/1?language=en))
----------
### <b>Apfel Score for Postoperative Nausea and Vomiting</b>
#### Description
- Predicts risk of postoperative nausea and vomiting (PONV).

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.apfel_score_for_postoperative_nausea_and_vomiting.v0 (NEW)
- openEHR-EHR-EVALUATION.apfel_score_for_postoperative_nausea_and_vomiting.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Apfel_Score_for_Postoperative_Nausea_and_Vomiting/1?language=en))
----------
### <b>AVPU</b>
#### Description
- Simple scale used as part of an assessment to measure and record a patient's responsiveness, indicating their level of consciousness. AVPU is an acronym for 'Alert', 'Voice', 'Pain', 'Unresponsive'.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.avpu_questionnaire.v1 (NEW)
- openEHR-EHR-OBSERVATION.avpu.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/AVPU/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/AVPU/1?language=sv))
----------
### <b>Basal Metabolic Rate Calculator</b> (BMR)
#### Description
- Basal metabolic rate (BMR) is the amount of energy (kcal/day) that a person needs to keep the body functioning at rest. It is estimated from different equations using weight (kg), height (cm), age (years) and gender (male vs female). The Harris–Benedict, revised Harris–Benedict, and Mifflin St Jeor equations use weight, height, age and gender; the Schofield equations use weight, age and gender; while the Katch-McArdle/Cunningham equation uses lean body mass (LBM) only.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basal_metabolic_rate.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lean_body_mass.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BMR_Calculation/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BMR_Calculation/1?language=sv))
----------
### <b>Behavioral Pain Scale</b> (BPS)
#### Description
- BPS: Behavioral Pain Scale (BPS) for Pain Assessment in Intubated Patients is a tool to help assess the severity of pain among intubated patients.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.behavioural_pain_scale_for_intubated_patients.v1 (NEW)
- openEHR-EHR-EVALUATION.behavioural_pain_scale_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BPS_combined/1?language=en))
----------
### <b>Cardiac Arrest Risk Triage Score</b> (CART)
#### Description
- The tool to predict the risk of cardiac arrest during hospitalisation.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-EVALUATION.cart_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CART_score_cardiac_arrest_risk/1?language=en))
----------
### <b>Critical Care Pain Observation Tool</b> (CPOT)
#### Description
- The Critical Care Pain Observation Tool (CPOT) provides a method to rate pain among critically ill patients using clinical observations alone.
#### Archetype dependencies
- openEHR-EHR-OBSERVATION.critical_care_pain_observation_tool.v1 (NEW)
- openEHR-EHR-EVALUATION.critical_care_pain_observation_tool_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CPOT_combined/1?language=en))
----------
### <b>Modified Early Warning Score</b> (MEWS)
#### Description
- MEWS acts as a 'track and trigger' system (reaction system) that is used to provide an objective indication of the degree of disease in a patient, so that actions can be put in at the right time.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.avpu.v1 (Norwegian CKM)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_temperature.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.mews.v1 (NEW)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.urine_output.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MEWS.v1/1.1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MEWS.v1/1.1?language=sv))
///
<b>Alternative version</b>
#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/MEWS_alt.v1.dsv?token=4d4557535f616c742e7631:1546300799000:8469438b213e200f31b6befe6a8c4615&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/MEWS_alt.v1.dsv?token=4d4557535f616c742e7631:1546300799000:8469438b213e200f31b6befe6a8c4615&language=sv))
----------
### <b>National Early Warning Score</b> (NEWS)
#### Description
- NEWS (National Early Warning Score) is a clinical score developed to standardize an objective method used to indicate a patient's degree of clinical deterioration. The current version is issued by the UK Royal College of Physicians.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.avpu.v1 (Norwegian CKM)
- openEHR-EHR-OBSERVATION.blood pressure.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.body_temperature.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.news_uk_rcp.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.oxygen_therapy.v1 (NEW)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.news_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/NEWS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/NEWS_combined/1?language=sv))
----------
### <b>National Early Warning Score 2</b> (NEWS2)
#### Description
- National Early Warning Score (NEWS) 2

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.indirect_oximetry.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_temperature.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.news2.v1 (NEW)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.news2_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/NEWS2/1?language=en))
----------
### <b>Nonverbal Pain Scale</b> (NVPS)
#### Description
- Quantifies pain in patients unable to speak (due to intubation, dementia, etc).

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.nonverbal_pain_scale_nvps_for_nonverbal_patients.v0 (NEW)
- openEHR-EHR-EVALUATION.nonverbal_pain_scale_nvps_for_nonverbal_patients.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Nonverbal_Pain_Scale_NVPS_for_Nonverbal_Patients_guideline/1?language=en))
----------
### <b>Parkland Formula</b> 
#### Description
- The Parkland formula for burns is used to estimate fluid requirements during the first 24 hours in burn patients. The formula: TBSA (%) x Wt (kg) x 4mL.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.body_weight.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.parkland_formula_for_burns.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Parkland_formula/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Parkland_formula/1?language=sv))
----------
### <b>Richmond Agitation Sedation Scale</b> (RASS)
#### Description
- The Richmond Agitation and Sedation Scale (RASS) is a validated and reliable method to assess patients’ level of sedation in the intensive care unit.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.richmond_agitation_sedation_scale.v1 (NEW)
- openEHR-EHR-EVALUATION.richmond_agitation_sedation_scale.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Richmond_Agitation_Sedation_Scale/1?language=en))
----------
### <b>Sequential Organ Failure Assessment</b> (SOFA)
#### Description
- SOFA: Sequential Organ Failure Assessment - A scoring system developed by the European Society of Intensive Care Medicine that provides an indicator of mortality and morbidity prognosis among ICU patients.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.calculated_urine_output.v1 (NEW)
- openEHR-EHR-OBSERVATION.glasgow_coma_scale.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-bilirubin.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (OpenEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_creatinine.v1 (NEW)
- openEHR-EHR-OBSERVATION.sequential_organ_failure_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SOFA_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SOFA_combined/1?language=sv))
----------
# Neonatology
### <b>Apgar Score</b>
#### Description
- Apgar is an acronym for Appearance, Pulse, Grimace, Activity, Respiration. The Apgar score is used as a simple, repeatable method to document the state of the newborn infant immediately after birth. The clinical score is derived from assessment of respiratory effort, heart rate, reflex irritability, muscle tone and skin colour.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.apgar.v1 (openEHR CKM)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/Apgar.v1.dsv?token=41706761722e7631:1546300799000:31b1ecb5bc62d452374acffc78d48321&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/Apgar.v1.dsv?token=41706761722e7631:1546300799000:31b1ecb5bc62d452374acffc78d48321&language=sv))
----------
# Nephrology
### <b>Albumin-Creatinine Ratio</b> (ACR)
#### Description
- Calculates urinary albumin:creatinine ratio (ACR). The ACR is a surrogate for microalbuminuria and can be used for screening and monitoring individuals with conditions such as diabetes and hypertension which put them at higher risk of developing kidney disease. ACR is typically used for staging and monitoring the progression of kidney disease.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.acr_assessment_kdigo.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-microalbumin.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ACR_Calculation_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ACR_Calculation_combined/1?language=sv))
----------
### <b>Charlson Comorbidity Index</b> (CCI)
#### Description
- Charlson Comorbidity Index (CCI) Scoring System for use in estimating the prognosis for dialysis patients with comorbid conditions.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.cci_scoring_system.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CCI/1?language=en))
----------
### <b>CKD Classification</b>
#### Description
- Classifies chronic kidney disease (CKD) using GFR and ACR categories as set by the KDIGO Work Group, prognosticates on the risk of adverse outcome of CKD and gives recommendations on the frequency of monitoring of GFR and ACR annually in individuals with CKD.

#### Archetype dependencies
- openEHR-EHR-EVALUATION.gfr_assessment_kdigo.v1 (NEW)
- openEHR-EHR-EVALUATION.acr_assessment_kdigo.v1 (NEW)
- openEHR-EHR-EVALUATION.ckd_classification_kdigo.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/CKD_classification/1?language=en))
----------
### <b>Fractional Excretion of Sodium</b> (FENa)
#### Description
- Calculates the fractional excretion of sodium (FENa) which is the percentage of the sodium filtered by the kidney which is excreted in the urine. FENa helps distinguish between prerenal, intrinsic renal and postrenal causes of renal failure, and is widely used to differentiate prerenal disease (decreased renal perfusion) from acute tubular necrosis (ATN) as the cause of acute kidney injury (AKI). The calculation requires serum (sNa) and urine (uNa) sodium concentrations (mmol/L), and serum (sCr) and urine (uCr) creatinine concentrations (umol/L or mg/dl). FENa < 1% and uNa < 20mmol/L suggests kidney injury of prerenal etiology; FENa > 1% and uNa > 40mmol/L suggests an intrinsic renal etiology; while FENa > 4% and uNa > 40mmol/L suggests a postrenal etiology.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test-fractional_sodium_excretion.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Fractional_sodium_excretion_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Fractional_sodium_excretion_combined/1?language=sv))
----------
### <b>Fractional Excretion of Urea</b> (FEUrea)
#### Description
- Fractional excretion of urea (FEUrea) is the percentage of blood urea nitrogen filtered by the kidney which is excreted in the urine. FEUrea helps distinguish between prerenal and intrinsic renal causes of acute renal failure, specifically prerenal azotemia and acute tubular nerosis (ATN). Though less common than fractional excretion of sodium (FENa), it is more specific and sensitive and potentially more useful because urea excretion (unlike sodium) is not significantly affected by diuretics. The calculation requires blood urea nitrogen (BUN) and urine urea (uUrea) concentrations (mmol/L or mg/dl), and serum (sCr) and urine (uCr) creatinine concentrations (umol/L or mg/dl). FEUrea <= 35% suggests kidney injury of prerenal etiology while FEUrea > 50% suggests an intrinsic renal etiology.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test-fractional_urea_excretion.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Fractional_urea_excretion_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Fractional_urea_excretion_combined/1?language=sv))
----------
### <b>Glomerular Filtration Rate (CKD-EPI)</b>
#### Description
- Calculation of glomerular filtration rate (GFR) to asssess renal function using the CKD-EPI equation.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.estimated_glomerular_filtration_rate.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.stages_chronic_kidney_disease.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CKD-EPI_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CKD-EPI_combined/1?language=sv))
----------
### <b>Glomerular Filtration Rate (Cockcroft-Gault)</b> 
#### Description
- Calculation of the estimated glomerular filtration rate based on serum creatine lab test result according to the Cockcroft-Gault formula.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.estimated_glomerular_filtration_rate.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.stages_chronic_kidney_disease.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Estimated_GFR_Cockcroft_Gault_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Estimated_GFR_Cockcroft_Gault_combined/1?language=sv))
----------
### <b>MDRD GFR Equation</b> 
#### Description
- MDRD GFR equation is the equation to calculate the glomerular filtration rate (GFR) on stable chronic kidney disease (CKD) patient.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic_mdrd_gfr.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_creatinine.v1 (NEW)
- openEHR-EHR-OBSERVATION.mdrd_gfr_equation.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MDRD_GFR_equation/1?language=en))
----------
### <b>Revised Lund-Malmö eGFR</b> 
#### Description
- Revised Lund-Malmö eGFR calculates the relative glomerular filtration rate (GFR) in adults ≥ 18 years and provides a superior estimate of the GFR compared with the MDRD, CKD-EPI and original LM equations. Input variables include gender, age (in years) and plasma creatinine value. GFR is calculated as ml/min/1.73m2.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.estimated_glomerular_filtration_rate.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/LM_Revised_eGFR/0?language=en))
----------
# Neurology
### <b>ABCD2 Score</b> 
#### Description
- The ABCD2 Score is a risk prediction tool developed to aid clinical assessment in determining the risk of subsequent stroke in patients presenting with TIA. It is based on five parameters including age, blood pressure, clinical features of the TIA, symptom duration and diabetes mellitus. A score of 4-5p indicates moderate risk whereas 6-7p indicates high risk.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.abcd2_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ABCD2_score_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ABCD2_score_combined/1?language=sv))
----------
### <b>ABC/2 Formula for Intracerebral Hemorrhage Volume</b> 
#### Description
- ABC/2 can be used when a patient has intracerebral hemorrhage on CT and a clinician wants a fast and accurate method to estimate its size.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.abc2_for_intracerebral_hemorrhage_volume.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ABC_div_2/1?language=en))
----------
### <b>ASTRAL Score for Ischemic Stroke</b> 
#### Description
- ASTRAL Score can provide additional information on medium-term functional outcome in patients that have suffered acute ischemic stroke, in addition to clinical judgment based on relevant clinical and laboratory variables. Does not need neuro-imaging data to calculate.Can be used to adjust for functional outcome in multivariate models in acute stroke-related research studies.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.nihss.v1 (NEW)
- openEHR-EHR-OBSERVATION.astral_score_for_ischemic_stroke.v0 (NEW)
- openEHR-EHR-EVALUATION.astral_score_for_ischemic_stroke.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ASTRAL_Score_for_Ischemic_Stroke_guideline/1?language=en))
----------
### <b>Bacterial Meningitis Score for Children</b>
#### Description
- Score to asses risk of bacterial meningitis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.bacterial_meningitis_score_for_children.v0 (NEW)
- openEHR-EHR-EVALUATION.bacterial_meningitis_score_for_children.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Bacterial_Meningitis_Score_for_Children/1?language=en))
----------
### <b>Douleur Neuropathique 4 Questions</b> (DN4)
#### Description
- The Douleur Neuropathique 4 Questions (DN4) is a tool constructed to aid diagnosing of neuropathic pain. A score of 4p or more indicates neuropathic pain with >90% specificity.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.dn4.v1 (NEW)
- openEHR-EHR-EVALUATION.dn4.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/DN4.v1.dsv?token=444e342e7631:1523836800000:3b3b634a720c72b3c1b66d7450864437&language=en))
----------
### <b>DRAGON Score for Post-TPA Stroke Outcome</b>
#### Description
- The Dragon score for post-tPA stroke outcome provides a 3 month outcome prediction in patients with ischemic stroke whilst receiving tPA.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.dragon_score_for_post_tpa_stroke_outcome.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_glucose.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.nihss.v1 (NEW)
- openEHR-EHR-OBSERVATION.modified_rankin_scale_for_neurologic_disability.v1 (NEW)
- openEHR-EHR-EVALUATION.dragon_score_stroke_evaluation.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Dragon_tPA_Score_combined/1?language=en))
----------
### <b>Functional Outcome in Patients With Primary Intracerebral Hemorrhage Score</b> (FUNC)
#### Description
- Functional Outcome in Patients With Primary Intracerebral Hemorrhage (FUNC) Score, helps to inform clinical decision-making for patients who show promising signs of independance after an ICH.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.glasgow_coma_scale.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.functional_outcome_in_patients_with_primary_ich_score.v1 (NEW)
- openEHR-EHR-EVALUATION.func_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/FUNC_ICH_Score_combined/1?language=en))
----------
### <b>Hunt & Hess Classification of Subarachnoid Hemorrhage</b>
#### Description
- The Hunt & Hess Classification of Subarachnoid Hemorrhage (SAH), predicts mortality by classifying the grade or severity of patients with aneurysmal subarachnoid haemorrhage.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.hunt_and_hess_classification_of_subarachnoid_haemorrhage.v1 (NEW)
- openEHR-EHR-EVALUATION.hunt_and_hess_for_sah_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Hunt_and_Hess_Classification_SAH_combined/1?language=en))
----------
### <b>Intracerebral Haemorrhage Risk Tool</b> (ICH) 
#### Description
- The Intracerebral haemorrhage risk tool (ICH) enables clinicians to assess the adequate amount of care needed for patients admitted for ICH based on age and CT findings and give estimates of mortality.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.glasgow_coma_scale.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.intracerebral_haemorrhage_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ICH_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ICH_combined/1?language=sv))
----------
### <b>Modified Fatigue Impact Scale</b> (MFIS) 
#### Description
- The Modified Fatigue Impact Scale is used to rate and register the impact of fatigue on daily functioning in patients with multiple sclerosis. The instrument is useful for longterm tracking of current condition. It consists of 21 items which provides subscale assessment of the effects of fatigue in terms of physical, cognitive and psychosocial functioning. 

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.modified_fatigue_impact_scale.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MFIS/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MFIS/1?language=sv))
----------
### <b>Modified Fatigue Impact Scale - shortened version</b> 
#### Description
- The Modified Fatigue Impact Scale is used to rate and register the impact of fatigue on daily functioning in patients with multiple sclerosis. The instrument is useful for longterm tracking of current condition. This is the shortened version.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.modified_fatigue_impact_scale.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MFIS_shortened/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MFIS_shortened/1?language=sv))
----------
### <b>Modified Fisher Scale for SAH</b> 
#### Description
- The Modified Fischer scale for SAH (Subarachnoid Haemorrhage) provides a grade of SAH based on amount and type of blood on CT with associated vasospasm risk.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.modified_fisher_grading_scale_for_sah.v1 (NEW)
- openEHR-EHR-EVALUATION.modified_fisher_for_sah_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Modified_Fisher_Scale_SAH_combined/1?language=en))
----------
### <b>Modified National Institutes of Health Stroke Scale</b> (mNIHSS)
#### Description
- The Modified National Institutes of Health Stroke Scale (mNIHSS) is an instrument used to measure and evaluate the neurological severity of a stroke. It is derived from the original NIHSS and was constructed to create a more efficient tool, excluding items that had poor interrater reliability. It consists of eleven parameters obtained through clinical neurological assessment.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.mnihss.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/mNIHSS/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/mNIHSS/1?language=sv))
----------
### <b>National Institutes of Health Stroke Scale</b> (NIHSS)
#### Description
- The National Institutes of Health Stroke Scale (NIHSS) is an evaluation tool used to measure and assess the neurological severity of a stroke. It consists of fifteen parameters obtained through clinical neurological assessment.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.nihss.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/NIHSS/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/NIHSS/1?language=sv))
----------
### <b>Neuropathy Pain Scale</b> (NPS)
#### Description
- The Neuropathy Pain Scale (NPS) allows for standardized pain assessment in neuropathy patients.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.neuropathy_pain_scale.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Neuropathy_pain_scale/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Neuropathy_pain_scale/1?language=sv))
----------
### <b>Webster Rating Scale for Parkinson’s Disease</b>
#### Description
- Webster Rating Scales is a quantitative scale for clinical state assessment in Parkinson's disease.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.webster_rating_scale_for_parkinsons_disease.v0 (NEW)
- openEHR-EHR-EVALUATION.webster_rating_scale_for_parkinsons_disease.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Webster_Rating_Scale_for_Parkinsons_Disease_guideline/1?language=en))
----------
# Obstetrics
### <b>Bishop Score</b>
#### Description
- The Bishop Score is used to predict need for induction of labor.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.bishop_score.v1 (NEW)
- openEHR-EHR-EVALUATION.bishop_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Bishop-score_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Bishop-score_combined/1?language=sv))
----------
### <b>Pregnancy Due Date</b>
#### Description
- A calculator used to calculate EDD (Expected Date of Delivery), LMP (Last Menstrual Period), Gestational age or EDC (Expected Date of Conception) using one of the other 4 dates or durations.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.pregnancy_due_date.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/Pregnancy_due_date.v1.dsv?token=507265676e616e63795f6475655f646174652e7631:1523836800000:64c3dd9b7eb7aeb65a370b81e0b3b3cd&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/Pregnancy_due_date.v1.dsv?token=507265676e616e63795f6475655f646174652e7631:1523836800000:64c3dd9b7eb7aeb65a370b81e0b3b3cd&language=sv))
----------
### <b>VBAC Risk Score for Successful Vaginal Delivery</b> (VBAC)
#### Description
- VBAC Risk Score for Successful Vaginal Delivery (Flamm Model) is used to assess women in labor with history of caesarean section delivery for the likelihood of a successful vaginal delivery.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.vbac.v1 (NEW)
- openEHR-EHR-EVALUATION.vbac_risk_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/VBAC_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/VBAC_combined/1?language=sv))
----------
# Oncology
### <b>Asymptomatic Myeloma Prognosis</b>
#### Description
- Predicts risk of progression of asymptomatic (smoldering) multiple myeloma to active myeloma or amyloidosis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.asymptomatic_myeloma_prognosis.v1 (NEW)
- openEHR-EHR-EVALUATION.asymptomatic_myeloma_prognosis.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Asymptomatic_Myeloma_Prognosis/1?language=en))
----------
### <b>Dynamic International Prognostic Scoring System for Myelofibrosis</b> (DIPSS)
#### Description
- Dynamic international prognostic scoring system for myelofibrosis

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.dynamic_international_prognostic_scoring_system_for_myelofibrosis.v0 (NEW)
- openEHR-EHR-EVALUATION.dynamic_international_prognostic_scoring_system_for_myelofibrosis.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Dynamic_International_Prognostic_Scoring_System_for_Myelofibrosis/1?language=en))
----------
### <b>ECOG Performance Status</b>
#### Description
- The Eastern Cooperative Oncology Group (ECOG) Scale of Performance Status is an ordinal assessment scale for measuring how cancer impacts a patient’s ability to perform activities of daily living - ability to care for themself, daily activity, and physical ability. Graded from zero (0 = fully active and able to carry on all pre-disease performance without restriction) to five (5 = dead), it provides a standardized way for clinicians and researchers to classify patients according to their level of functioning, for comparing effectiveness/appropriateness of therapies, assessing disease progression and assessing patient prognosis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.ecog_performance_status.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ECOG_performance_status/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ECOG_performance_status/1?language=sv))
----------
### <b>ECOG Zubrod Performance Status</b>
#### Description
- Eastern Cooperative Oncology Group (ECOG) / Zubrod Score, provides a simple method to describe the functional capacity of a patient undergoing treatment for cancer, such as chemotherapy.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.eastern_cooperative_oncology_group_zubrod_score.v1 (NEW)
- openEHR-EHR-EVALUATION.ecog_zubrod_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/ECOG_zubrod_combined/1?language=en))
----------
### <b>EORTC QLQ C30</b>
#### Description
- The EORTC QLQ-C30 (version 3) quality of life questionnaire (QLQ) is an integrated system for assessing the health-related quality of life (QoL) of cancer patients participating in international clinical trials.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.eortc_qlq_c30.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/EORTC_QLQ_C30_Version3/1?language=en))
----------
### <b>Follicular Lymphoma International Prognostic Index</b> (FLIPI)
#### Description
- Follicular Lymphoma International Prognostic Index (FLIPI) provides an overall estimate of survival among lymphoma patients based on clinical information.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.follicular_lymphoma_international_prognostic_index.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.follicular_lymphoma_index_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/FLIPI_combined/1?language=en))
----------
### <b>Fuhrman Nuclear Grade for Clear Cell Renal Cell Carcinoma</b>
#### Description
- The Fuhrman Nuclear Grade for Clear Cell Renal Cell Carcinoma (ccRCC) tool uses the physical appearance of cells in renal tissue to provide a prognostic assessment of tumour cells.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.fuhrman_nuclear_grade_for_cc_renal_cell_carcinoma.v1 (NEW)
- openEHR-EHR-EVALUATION.fuhrman_nuclear_grade_ccrcc_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Fuhrman_Nuclear_Grade_ccRCC_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Fuhrman_Nuclear_Grade_ccRCC_combined/1?language=sv))
----------
### <b>Gleason Score</b>
#### Description
- Provides prognostic information on prostate cancer based on microscopic tumor appearance.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.gleason_score_for_prostate_cancer.v1 (NEW)
- openEHR-EHR-EVALUATION.gleason_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Gleason_score_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Gleason_score_combined/1?language=sv))
----------
### <b>Heng Score for metastatic renal cell carcinoma prognosis</b>
#### Description
- Provides a prognostic assessment of overall survival in mRCC (metastatic renal cell carcinoma) patients treated with VEGF (vascular endothelial growth factor)–targeted therapy.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.heng_score_for_metastatic_rcc_prognosis.v1 (NEW)
- openEHR-EHR-OBSERVATION.karnofsky_performance_status_scale.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_serum_calcium.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.heng_score_for_mrcc_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Heng_mRCC_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Heng_mRCC_combined/1?language=sv))
----------
### <b>Karnofsky Performance Status Scale</b>
#### Description
- The Karnofsky performance status scale helps to track disease progression in chronic illnesses, cancer and frailty in the elderly.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.karnofsky_performance_status_scale.v1 (NEW)
- openEHR-EHR-EVALUATION.karnofsky_performance_status_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Karnofsky_performance_status_combined/1?language=en))
----------
### <b>SSIGN Score for Clear Cell Renal Cell Carcinoma</b>
#### Description
- The SSIGN score provides a prediction of the progression of clear cell renal cell carcinoma after radical nephrectomy.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.fuhrman_nuclear_grade_for_cc_renal_cell_carcinoma.v1 (NEW)
- openEHR-EHR-OBSERVATION.ssign_cc_renal_cell_carcinoma.v1 (NEW)
- openEHR-EHR-OBSERVATION.tnm_renal_cell_carcinoma_staging.v1 (NEW)
- openEHR-EHR-EVALUATION.ssign_ccrcc_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SSIGN_ccRCC_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SSIGN_ccRCC_combined/1?language=sv))
----------
### <b>TNM for Breast Cancer</b>
#### Description
- The American Joint Committee on Cancer (AJCC) TNM staging system reports on the severity of breast cancer based on tumor, lymph node and metastasis characteristics.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.tnm_breast_cancer_staging.v1 (NEW)
- openEHR-EHR-EVALUATION.tnm_breast_cancer_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TNM_Breast_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TNM_Breast_combined/1?language=sv))
----------
### <b>TNM for Pancreatic Cancer</b>
#### Description
- The American Joint Committee on Cancer (AJCC) TNM staging system reports on the severity of pancreatic cancer based on tumor, lymph node and metastasis characteristics.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.tnm_pancreas_staging.v1 (NEW)
- openEHR-EHR-EVALUATION.tnm_pancreas_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TNM_Pancreas_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TNM_Pancreas_combined/1?language=sv))
----------
### <b>TNM for Renal Cell Carcinoma</b>
#### Description
- The American Joint Committee on Cancer (AJCC) TNM staging system reports on the severity of renal cell cancer based on tumor, lymph node and metastasis characteristics.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.tnm_renal_cell_carcinoma_staging.v1 (NEW)
- openEHR-EHR-EVALUATION.tnm_rcc_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TNM_RCC_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TNM_RCC_combined/1?language=sv))
----------
### <b>UCSF-CAPRA Score for Prostate Cancer Risk</b>
#### Description
- The UCSF CAPRA score for prostate cancer risk provides an outcome prediction for patients with prostate cancer, post treatment.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_psa.v1 (NEW)
- openEHR-EHR-OBSERVATION.gleason_score_for_prostate_cancer.v1 (NEW)
- openEHR-EHR-OBSERVATION.prostate_cancer_tnm_staging.v1 (NEW)
- openEHR-EHR-OBSERVATION.ucsf_capra_for_prostate_cancer_risk.v1 (NEW)
- openEHR-EHR-EVALUATION.ucsf_capra_for_prostate_cancer_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/UCSF_CAPRA_prostate_cancer_risk_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/UCSF_CAPRA_prostate_cancer_risk_combined/1?language=sv))
----------
# Orthopedic surgery
### <b>Kocher Criteria</b>
#### Description
- The Kocher Criteria is a guideline used to differentiate septic arthritis from transient synovitis in children with an acutely irritable hip.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.body_temperature.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.kocher_criteria.v1 (NEW)
- openEHR-EHR-EVALUATION.kocher_criteria_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Kocher_Criteria_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Kocher_Criteria_combined/1?language=sv))
----------
# Pediatrics
### <b>Asthma Predictive Index</b> (API)
#### Description
- Asthma predictive index (API) applies to children/infants ≤3 years old and is a method for predicting likelihood of a later diagnosis of childhood asthma. It is based on the presence of at least one of 2 major criteria and at least two of 3 minor criteria, plus the number of wheezing episodes per year. Major criteria are: parent with asthma/patient with eczema; minor criteria are: patient with allergic rhinitis/wheezing apart from colds/eosinophilia (≥ 4% on FBC). A positive API is fulfilled by either 'strict index' (≥3 episodes of wheezing per year, AND ≥1 major criteria OR ≥2 minor criteria) or 'loose index' (<3 episodes of wheezing per year, AND ≥1 major criteria OR ≥2 minor criteria), and they each provide >95% specificity, and 80% specificity respectively. It has good specificity but is not a good screening tool and does not detect many patients who will later be diagnosed with asthma. It allows for more aggressive trials of asthma medications in patients who are likely to be diagnosed with asthma later in life.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.asthma_predictive_index.v1 (NEW)
- openEHR-EHR-OBSERVATION.history_prior_medical_diagnosis.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.asthma_predictive_index.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Asthma_predictive_index_combined/1?language=en))
----------
### <b>Behavioral Observational Pain Scale</b> (BOPS)
#### Description
- Behavioral Observational Pain Scale (BOPS) for Post-Op Pediatric Pain. Quantifies post-operative pain for children aged 1-7 years.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.behavioral_observational_pain_scale_pediatric.v1 (NEW)
- openEHR-EHR-EVALUATION.behavioral_observational_pain_scale_pediatric_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BOPS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BOPS_combined/1?language=sv))
----------
### <b>Children's Hospital of Eastern Ontario Pain Scale</b> (CHEOPS)
#### Description
- Children's Hospital of Eastern Ontario Pain Scale (CHEOPS) for Post-Op Pediatric Pain is used with children between the age of 1 and 5 years to assess post-op pain.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.cheops_for_post_op_pediatric_pain.v1 (NEW)
- openEHR-EHR-EVALUATION.cheops_for_pediatric_pain_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Cheops_for_post_op_pediatric_pain_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Cheops_for_post_op_pediatric_pain_combined/1?language=sv))
----------
### <b>Height Potential</b> 
#### Description
- Height Potential Prediction by Mid-parental Height is based on adjusting the calculation of the potential height of a child for their gender and the height of the mother and father.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.height.v1 (NEW)
- openEHR-EHR-OBSERVATION.parental_demographics.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Height_potential/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Height_potential/1?language=sv))
----------
### <b>Lansky Play-Performance Scale</b> 
#### Description
- The Lansky Play-Performance Scale for Pediatric Functional Status captures a parental assessment of their child's ability and response to treatment.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.pediatric_functional_status_lansky_play_performance.v1 (NEW)
- openEHR-EHR-EVALUATION.lansky_play_performance_scale_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Lansky_play_performance_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Lansky_play_performance_combined/1?language=sv))
----------
### <b>Pediatric Asthma Score</b> (PAS) 
#### Description
- Pediatric Asthma Score (PAS) to stratify asthma severity in children

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.pediatric_asthma_score.v0 (NEW)
- openEHR-EHR-EVALUATION.pas_assessment.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PAS/1?language=en))
----------
### <b>Pediatric Crohn's Disease Activity Index</b> (PCDAI)
#### Description
- The Pediatric Crohn's Disease Activity Index helps to assess the severity of Crohn’s disease in pediatric patients.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR)
- openEHR-EHR-OBSERVATION.lab_test-serum_albumin.v1 (openEHR)
- openEHR-EHR-OBSERVATION.pediatric_crohns_activity_index_score.v1 (NEW)
- openEHR-EHR-EVALUATION.pcdai_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PCDAI_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PCDAI_combined/1?language=sv))
----------
### <b>Pediatric Early Warning Score</b> (PEWS)
#### Description
- Pediatric Early Warning Score (PEWS) is an objective method for early identification of pediatric patients at risk of clinical deterioration. 

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.PEWS.v1 (NEW)
- openEHR-EHR-EVALUATION.PEWS.assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PEWS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PEWS_combined/1?language=sv))
----------
### <b>Pediatric Glasgow Coma Scale</b> (pGCS)
#### Description
- The Pediatric Glasgow Coma Scale (pGCS) helps to evaluate the current mental state of pediatric patients.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.pediatric_glasgow_coma_scale.v1 (NEW)
- openEHR-EHR-EVALUATION.pediatric_glasgow_coma_scale_evaluation.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Pediatric_glasgow_coma_scale_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Pediatric_glasgow_coma_scale_combined/1?language=sv))
----------
### <b>Pediatric ins and outs</b>
#### Description
- Calculates pediatric fluid status in volume per weight & volume per weight per time.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.pediatric_ins_and_outs.v1 (NEW)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Pediatric_ins_and_outs/1?language=en))
----------
### <b>STRONGkids Nutritional Risk Screening</b>
#### Description
- The STRONGkids form is a nutritional screening tool for hospitalized children, designed to find children in need of nutrition support. This simple form generates a total score, along with an assessment of risk and recommendations on intervention and follow-up.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.strongkids.v1 (NEW)
- openEHR-EHR-EVALUATION.strongkids.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/STRONGkids_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/STRONGkids_combined/1?language=sv))
----------
# Primary care
### <b>ACR EULAR Gout</b>
#### Description
- The ACR EULAR Gout Classification Criteria provides a formal diagnostic criteria for gout.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.acr_eular_gout_classification.v1 (NEW)
- openEHR-EHR-EVALUATION.acr_eular_gout_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ACR_EULAR_Gout_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ACR_EULAR_Gout_combined/1?language=sv))
----------
### <b>ASSIGN Score</b>
#### Description
- The ASSIGN score was developed in 2006 at the University of Dundee, Scotland based on the SIGN (Scottish Intercollegiate Guidelines Network) method of ascertaining cardiovascular risk estimation. The term ASSIGN is derived from "ASSessing cardiovascular risk using SIGN" guidelines.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.assign_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test_lipids.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/ASSIGN_original/1?language=en))
----------
### <b>Body Mass Index</b> (BMI)
#### Description
- Body Mass Index is a calculated ratio describing how an individual's body weight relates to the weight that is regarded as normal, or desirable, for the individual's height.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.body_mass_index.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)


#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BMI_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BMI_combined/1?language=sv))
----------
### <b>Body Surface Area (Dubois)</b> (BSA-Dubois)
#### Description
- The measured or calculated surface area of a human body, commonly referred to as BSA. Dubois' formula.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.body_surface_area.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BSA_Dubois/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BSA_Dubois/1?language=sv))
----------
### <b>Body Surface Area (Mosteller)</b> (BSA-Mosteller)
#### Description
- The measured or calculated surface area of a human body, commonly referred to as BSA. Mosteller's formula.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.body_surface_area.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BSA_Mosteller/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/BSA_Mosteller/1?language=sv))
----------
### <b>Centor Criteria</b>
#### Description
- The Centor Criteria is a scoring system used to aid clinical assessment in determining value of testing and treatment in patients presenting with a sore throat. It consists of several factors, each contributing points to the total score generating a recommendation; (absence of) Cough (0-1), Swollen/tender anterior cervical nodes (0-1), Temperature >38° (0-1), Tonsillar exudate or swelling and  Age range (0-1), 45+ (-1), 15-44 (0), 3-14 (1)

#### Archetype dependency
- openEHR-EHR-OBSERVATION.centor_criteria.v1 (NEW)
- openEHR-EHR-EVALUATION.centor_criteria.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Centor_Criteria/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Centor_Criteria/1?language=sv))
----------
### <b>Denver HIV Risk Score</b>
#### Description
- Predicts probability of undiagnosed HIV infection.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.denver_hiv_risk_score.v1 (NEW)
- openEHR-EHR-EVALUATION.denver_hiv_risk_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Denver_HIV_Risk_Score_guideline/1?language=en))
----------
### <b>Dutch Lipid Clinic Network Criteria</b> (DLCN)
#### Description
- The Dutch Lipid Clinic Network (DLCN) criteria are a set of 10 questions recommended by the European Atherosclerosis Society (EAS) for aiding the diagnosis of heterozygous Familial Hypercholesterolaemia (FH) in adults. The questions fall into 5 groups: family history (first degree relative with premature coronary heart disease, tendon xanthoma, corneal arcus, or LDL cholesterol >95th percentile); clinical history (premature coronary heart disease, or premature cerebral or peripheral vascular disease); physical examination (tendon xanthoma, or corneal arcus); biochemical results (LDL cholesterol); and molecular genetic testing (DNA analysis). Presence of each criterion carries a specific number of points, but only the highest scoring criterion present is selected from each group to contribute to the final DLCN score; minimum score = 0 and maximum score = 26. DLCN score >8 is ‘definite FH’, score 6 - 8 is ‘probable FH', score 3 - 5 is ‘possible FH’ and score 0 - 2 is ‘unlikely FH’.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.dutch_lipid_clinic_network_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-lipids.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.history_prior_medical_diagnosis.v1 (NEW)
- openEHR-EHR-EVALUATION.dutch_lipid_clinic_network_score.v1 (NEW)


#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/DLCN.v1.dsv?token=444c434e2e7631:1546214400000:aa6a6de9664be5a3f1251ed978376fe3&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/DLCN.v1.dsv?token=444c434e2e7631:1546214400000:aa6a6de9664be5a3f1251ed978376fe3&language=sv))
----------
### <b>Electronic Frailty Index (eFI)</b>
#### Description
- The Electronic Frailty Index: (eFI) helps to provide a prediction of adverse outcomes for older patients within a primary care setting helping to plan management.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.electronic_frailty_index.v1 (NEW)
- openEHR-EHR-EVALUATION.electronic_frailty_index_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Electronic_Frailty_Index_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Electronic_Frailty_Index_combined/1?language=sv))
----------
### <b>Epworth Sleepiness Scale</b>
#### Description
- The Epworth sleepiness scale is a self-administered questionnaire developed to measure daytime sleepiness, and can be used to identify a possible sleep disorder. A score ≤9p rates as normal. 10p or more indicates possible presence of sleep apnea or narcolepsy, which is rated by severity of condition; 10-15p mild, and ≥16p severe.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.epworth_sleepiness_scale.v1 (NEW)
- openEHR-EHR-EVALUATION.epworth_sleepiness_scale_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ESS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ESS_combined/1?language=sv))
----------
### <b>Estimated PEF-value</b>
#### Description
- Peak expiratory flow (peak expiratory flow rate, PEFR) is the maximum flow rate of air generated during forceful exhalation from fully inflated lungs. It is a measure of flow through large airways and though traditionally measured by a portable peak flow meter or by spirometry, in their absence a baseline expected value can be estimated using various formulae that generally include the individual's age, height and sex. PEFR is measured in litres per minute (L/min) and is invaluable in assessing and monitoring the degree of airway obstruction in patients with asthma and chronic obstructive pulmonary disease (COPD). 

#### Archetype dependency
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.peak_expiratory_flow_estimated.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PEFR_estimated/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PEFR_estimated/1?language=sv))
----------
### <b>FeverPAIN</b>
#### Description
- Predicts likelihood of strep throat.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.feverpain_for_strep_throat.v1 (NEW)
- openEHR-EHR-EVALUATION.feverpain_strep_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/FeverPAIN_Strep_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/FeverPAIN_Strep_combined/1?language=sv))
----------
### <b>Ideal Body Weight</b> (IBW)
#### Description
- Ideal Body Weight (IBW) can be calculated in many ways and for varying purposes. This guideline relates to the Devine formula for calculating IBW as would be needed in order to assess medication doses appropriately and in cases when actual body weight must not be used. It is calculated from the height and weight with separate formulas for men and women.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.ideal_body_weight.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/IBW/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/IBW/1?language=sv))
----------
### <b>INTERCHEST</b>
#### Description
- INTERCHEST Clinical Prediction Rule for Chest Pain in Primare care

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.interchest.v0 (NEW)
- openEHR-EHR-EVALUATION.interchest_assessment.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/INTERCHEST/1?language=en))
----------
### <b>International Prostate Symptom Score</b> (IPSS)
#### Description
- The International Prostate Symptom Score (IPSS) is used to assist in the rapid diagnosis of BPH (Benign Prostatic Hyperplasia), as well as monitor the symptoms over time. A score of ≤7p indicates mild, 8-19 moderate and 20-35 severe symptoms.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.ipss_questionnaire.v1 (NEW)
- openEHR-EHR-EVALUATION.ipss_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/IPSS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/IPSS_combined/1?language=sv))
----------
### <b>LDL Calculated</b>
#### Description
- This application calculates LDL cholesterol, which is part of a full lipid profile. Calculated LDL cholesterol concentration is used for risk stratification of coronary heart disease (CHD) events. Furthermore, it is used to set goals for therapy (reduction of LDL cholesterol levels), to determine need for therapeutic lifestyle changes (TLC), and to determine whether cholesterol lowering drug therapy should be considered.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.lab_test-lipids.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/LDL/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/LDL/1?language=sv))
----------
### <b>Manning Criteria for IBS</b>
#### Description
- Manning Criteria for Diagnosis of Irritable Bowel Syndrome (IBS)

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.manning_criteria.v0 (NEW)
- openEHR-EHR-EVALUATION.manning_assessment.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Manning_Criteria_for_IBS/1?language=en))
----------
### <b>Marburg Heart Score</b> (MHS)
#### Description
- Marburg heart score Clinical Prediction Rule for Chest Pain in Primare care

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.marburg_heart_score.v0 (NEW)
- openEHR-EHR-EVALUATION.mhs_assessment.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Marburg_Heart_Score/1?language=en))
----------
### <b>Opioid Risk Tool</b> (ORT)
#### Description
- The Opioid Risk Tool (ORT) helps to ascertain the risk of aberrant behaviour of patients who have issues of opioid use or misuse.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.opioid_risk_tool.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ORT_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ORT_combined/1?language=sv))
----------
### <b>Prediction of Alcohol Withdrawal Severity Scale</b>
#### Description
- Prediction of Alcohol Withdrawal Severity Scale screens hospitalized patients for complicated alcohol withdrawal (seizures, delirium tremens).

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.prediction_of_alcohol_withdrawal_severity_scale.v1 (NEW)
- openEHR-EHR-EVALUATION.prediction_of_alcohol_withdrawal_severity_scale.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Prediction_of_Alcohol_Withdrawal_Severity_Scale/1?language=en))
----------
### <b>ROME III for IBS</b> 
#### Description
- ROME III Diagnostic Criteria for Irritable Bowel Syndrome (IBS) is a tool that assesses criteria for the diagnosis of irritable bowel syndrome (IBS) within a 12 week period

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.rome_iii_for_ibs.v1 (NEW)
- openEHR-EHR-EVALUATION.rome_iii_for_ibs_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Rome_III_IBS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Rome_III_IBS_combined/1?language=sv))
----------
### <b>ROME IV for Constipation</b> 
#### Description
- An evaluation tool for diagnosis of functional constipation based on Rome IV criteria.

#### Archetype dependencies
- openEHR-EHR-EVALUATION.rome_iv_diagnostic_criteria_for_constipation.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Rome_IV_constipation/1?language=en))
----------
### <b>ROME IV for Dyspepsia</b> 
#### Description
- An evaluation tool for diagnosis of functional dyspepsia based on Rome IV criteria.

#### Archetype dependencies
- openEHR-EHR-EVALUATION.rome_iv_diagnostic_criteria_for_dyspepsia.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Rome_IV_dyspepsia/1?language=en))
----------
### <b>ROME IV for IBS</b> 
#### Description
- An evaluation tool for diagnosis of Irritable Bowel Syndrome (IBS) based on Rome IV criteria.

#### Archetype dependencies
- openEHR-EHR-EVALUATION.rome_iv_diagnostic_criteria_for_ibs.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Rome_IV_IBS/1?language=en))
----------
### <b>Stress and Crisis Inventory 93</b> (SCI-93)
#### Description
- The Stress and Crisis Inventory is used to measure symptoms related to autonomic dysfunction. The current assessments used in the model are only brief summaries - for full information, please review the references.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.sci_93.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SCI-93_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SCI-93_combined/1?language=sv))
----------
### <b>World Health Organization Disability Assessment Schedule 2.0 - 12 item version</b> (WHODAS 2.0)
#### Description
- World Health Organization Disability Assessment Schedule 2.0 enquires about difficulties or disabilities a patient may experience due to health/mental health issues in adults over 18 yrs. This is the 12 item short version used through self-assessment.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.whodas_2_0.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/WHODAS_2.0_12_item_score_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/WHODAS_2.0_12_item_score_combined/1?language=sv))
----------
### <b>World Health Organization Disability Assessment Schedule 2.0 - full 36 item version</b> (WHODAS 2.0)
#### Description
- World Health Organization Disability Assessment Schedule 2.0 enquires about difficulties or disabilities a patient may experience due to health/mental health issues in adults over 18 yrs. This is the 36 item version used through self-assessment and interview lead with both simple and complex scores (as well as the percentage scores for each domain) are calculated.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.whodas_2_0.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/WHODAS_2.0_36_item_scores_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/WHODAS_2.0_36_item_scores_combined/1?language=sv))
----------
# Psychiatry
### <b>Alcohol Use Disorders Identification Test Consumption</b> (AUDIT-C)
#### Description
- AUDIT-C is a three-item questionnaire used to screen for alcohol abuse. It is derived from the full Alcohol Use Disorders Identification Test (AUDIT). A score of ≥3 points for females and ≥4 points for males indicates alcohol misuse, whereas a score of 5 points or more is consistent with alcohol abuse and possible liver damage.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.audit-C.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/AUDIT-C_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/AUDIT-C_combined/1?language=sv))
----------
### <b>Adult Self Rating Scale for ADHD</b> (ASRS-ADHD)
#### Description
- The ASRS - adult ADHD Self-reporting scale (v1.1) has been adopted by the World Health Organization, and is also used in the large National Comorbidity Survey-Replication study (NCS-R). The scale is based on the DSM-IV current symptom traits and used to help differentiate individuals with and without ADHD.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.asrs_for_adhd.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ASRS_ADHD_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ASRS_ADHD_combined/1?language=sv))
----------
### <b>Affective Self Rating Scale</b> (AS-18)
#### Description
- AS-18 is a self-administered tool for screening and assessment of affective disorders. A score above 10 indicates presence of depression and/or hypomania/mania.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.as_18.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/AS-18_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/AS-18_combined/1?language=sv))
----------
### <b>CAGE</b>
#### Description
- CAGE is one of the most widely used screening instruments for detection of alcohol misuse and potential dependency. It consists of four questions related to alcohol use. A score of 2p or more indicates alcohol misuse, and should result in further investigation.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.cage.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CAGE_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CAGE_combined/1?language=sv))
----------
### <b>Credibility and Expectancy Questionnaire</b> (CEQ)
#### Description
- The Credibility and Expectancy questionnaire (CEQ) is used to measure treatment expectancy and rationale credibility with a simple questionnaire. It is particularly useful in clinical outcome studies, when trying to evaluate the impact of expectation on successful treatment.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.credibility_and_expectancy_questionnaire.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CEQ/1?language=en))
----------
### <b>Clinical Institute Withdrawal Assessment for Alcohol scale - revised</b> (CIWA-Ar)
#### Description
- Scale used to assess severity of alcohol withdrawal. The revised Clinical Institute Withdrawal Assessment for alcohol scale (CIWA-Ar) is a 10-item scale based on the following parameters: 	Use to assess severity of alcohol withdrawal. The revised Clinical Institute Withdrawal Assessment for alcohol scale (CIWA-Ar) is a 10-item scale based on the following parameters:Nausea and vomiting (0-7p, Tremor (0-7p), Paroxysmal sweats (0-7p), Anxiety (0-7p), Agitation (0-7p), Tactile disturbances (0-7p), Auditory disturbances (0-7p), Visual disturbances (0-7p), Headache, fullness in head (0-7p), and Orientation and clouding of sensorium (0-4p).

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.ciwa_ar_questionnaire.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CIWA-Ar_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CIWA-Ar_combined/1?language=sv))
----------
### <b>Clinical Opiate Withdrawal Score</b> (COWS)
#### Description
- The Clinical Opiate Withdrawal Score (COWS) is used to measure the severity of opiate withdrawal.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.cows_score_for_opiate_withdrawal.v1 (NEW)
- openEHR-EHR-OBSERVATION.pulse (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/COWS/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/COWS/1?language=sv))
----------
### <b>Drug Use Disorders Identification Test</b> (DUDIT)
#### Description
- Drug use disorders identification test (DUDIT) is a screening test for identifying individuals with drug-related problems, those in the risk zone, and those who clearly do not have drug-related problems. The test consists of 11 items or psychometric indicators which help assess drug-use patterns and various drug-related problems. The first 9 items are scored 0, 1, 2, 3 or 4, while the 10th and 11th items (assessing "harmful use" and "concern from others" respectively) are scored 0, 2 or 4. Minimum total score = 0 (no drug-related problems) and maximum score = 44 (extremely dependent on multiple drugs).

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.drug_use_disorders_id_test.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/DUDIT_score_combined/1?language=en))
----------
### <b>Generalized Anxiety Disorder Score</b> (GAD-7)
#### Description
- This protocol is used to identify individuals with generalized anxiety disorder (GAD) and assess the severity of anxiety symptoms using a 7-item self-reported questionnaire (GAD-7).

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.generalized_anxiety_disorder_7.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/GAD-7_combined/1?language=en))
----------
### <b>Hamilton Anxiety Scale</b> (HAM-A)
#### Description
- The Hamilton Anxiety Scale is used to rate severity of anxiety in order to assess new patients as well as track severity of condition over time. It consists of 14 items, and the result is rated per severity of condition, where ≤17p indicates mild, 18-24p mild to moderate, 25-30p moderate to severe and >30 severe anxiety.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.hamilton_anxiety_scale.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/HAM-A.v1.dsv?token=48414d2d412e7631:1546300799000:26d86f6e1c260465c9d600b171358327&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/HAM-A.v1.dsv?token=48414d2d412e7631:1546300799000:26d86f6e1c260465c9d600b171358327&language=sv))
----------
### <b>Hospital Anxiety and Depression Scale</b> (HAD)
#### Description
- The Hospital Anxiety and Depression Scale is used to measure levels of anxiety and/or depression in the setting of non-psychiatric hospital clinics. The scale is intended for screening and is not to be considered a diagnostic tool in itself. 

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.hospital_anxiety_and_depression_scale.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/HAD.v1.dsv?token=4841442e7631:1546300799000:c26d257cdf77254eef10e369c54e2a2c&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/HAD.v1.dsv?token=4841442e7631:1546300799000:c26d257cdf77254eef10e369c54e2a2c&language=sv))
----------
### <b>Impact of Event Scale - Revised</b> (IES-R)
#### Description
- The revised Impact of Event Scale (IES-R) is a self-reported questionnaire for assessment of subjective stress caused by traumatic events. 

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.impact_of_event_scale_revised.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/IES-R/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/IES-R/1?language=sv))
----------
### <b>Major Depression Inventory</b> (MDI)
#### Description
- The MDI helps to score and describe the severity of a patient's depressive illness through a series of questions to allow for patients to self-report on their mood over a 2 week period. Developed by the WHO Collaborating Centre in Mental Health.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.major_depression_inventory.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MDI/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MDI/1?language=sv))
----------
### <b>Medical Outcomes Study - Social Support Survey</b> (MOS-SSS)
#### Description
- The Medical Outcomes Study - Social Support Survey was developed for patients with chronic conditions in order to evaluate the dimensionality of their current social support, as this was shown to have substantial impact on ones susceptibility to negative consequences of major illness as well as being a positive contributor to emotional well-being and general health. It consists of eighteen questions divided into four subscales, permitting evaluation of several dimensions of social support.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.medical_outcomes_study_social_support_survey.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MOS-SSS/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MOS-SSS/1?language=sv))

----------
### <b>Montgomery Åsberg Depression Rating Scale</b> (MADRS)
#### Description
- The purpose of the test is to give a detailed assessment of a patients current state of mind, that can be used as a tool to evaluate depression and suicidal tendencies. The rating should be based on a clinical interview moving from broadly phrased questions about symptoms to more detailed ones which allow a precise rating of severity. The interviewer must decide whether the rating lies on the defined scale steps (0, 2, 4, 6) or between them (1, 3, 5) and then report the appropriate number. The items should be rated with regards to how the patient has done over the past week.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.madrs.v1 (NEW)
- openEHR-EHR-EVALUATION.madrs_s_depression_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MADRS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MADRS_combined/1?language=sv))

----------
### <b>Montgomery Åsberg Depression Rating Scale - Self-rated</b> (MADRS-S)
#### Description
- The purpose of this form is to give a detailed picture of your current state of mind. You should try to rate how you felt during the past three days. The form contains a variety of statements about how you can feel in different respects. The statements expressing varying degrees of discomfort, from the absence of discomfort to a maximum expressed discomfort. Choose the answer that you think best describes how you felt during the past three days. Do not think too long, try to work quickly.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.madrs.v1 (NEW)
- openEHR-EHR-OBSERVATION.madrs_s.v1 (NEW)
- openEHR-EHR-EVALUATION.madrs_s_depression_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MADRS-S_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/MADRS-S_combined/1?language=sv))
----------
### <b>Obsessive-Compulsive Inventory - Revised</b> (OCI-R)
#### Description
- This application is a self-report scale for assessing symptoms of Obsessive-Compulsive Disorder (OCD). It calculates the revised obsessive-compulsive inventory (OCI-R) score which indicates the level of distress symptoms experienced by an individual during the past month.


#### Archetype dependencies
- openEHR-EHR-OBSERVATION.obsessive-compulsive_inventory_revised.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/OCI-R_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/OCI-R_combined/1?language=sv))
----------
### <b>Panic Disorder Severity Scale - Self-Rated</b> (PDSS-SR)
#### Description
- The PDSS-SR is the self-reported version of the PDSS which helps to gather an assessment from the patient of their anxiety state and severity of panic attacks during the previous week. For score interpretation, please see detailed model description.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.pdss_sr.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PDSS_SR_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PDSS_SR_combined/1?language=sv))
----------
### <b>Patient Health Questionnaire-9</b> (PHQ-9)
#### Description
- The PHQ-9 relates to the 9 MDD (Major Depressive Disorder) module of the full PHQ and helps to assess the patient's degree of depression. The tool has an additional question which is not scored, but which helps the clinician get a sense of how impactful these symptoms are on their patient's life.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.patient_health_questionnaire_9.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PHQ9_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PHQ9_combined/1?language=sv))
----------
### <b>Quick Inventory of Depressive Symptomology</b> (QIDS)
#### Description
- A self-reporting method to quantify depressive symptoms from patients across 16 multiple choice questions which relate to 9 depression symptoms. This assessment can aid patients and providers to measure depressive symptoms over time for monitoring purposes.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.quick_inventory_of_depressive_symptomology.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/QIDS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/QIDS_combined/1?language=sv))
----------
### <b>Ritvo Autism and Asperger Diagnostic Scale 14</b> (RAADS-14)
#### Description
- This is the shortened version of the 80 item Ritvo Autism and Asperger Diagnostic Scale-Revised (RAADS-R). The score range from a minimum of 0 to a maximum of 42. Three main subdomains are included: Mentalizing deficits, Social anxiety and Sensory reactivity. Three scoring categories are possible: 31 & up - Autism found; 14 – 30 Autism likely; 0 – 13 No autism symptoms.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.raads_14_questionnaire.v1 (NEW)
- openEHR-EHR-OBSERVATION.raads_14_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/RAADS-14/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/RAADS-14/1?language=sv))
----------
### <b>Social Phobia Inventory</b> (SPIN)
#### Description
- The Social Phobia Inventory was derived by Duke University's Behavioural Science Department. It is used to measure and screen for the extent of social phobia and anxiety disorder through 17 questions that require self-assessment around the three important aspects of fear, avoidance and psychological discomfort.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.social_phobia_inventory.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SPIN_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SPIN_combined/1?language=sv))
----------
### <b>Yale-Brown Obsessive Compulsive Scale</b> (Y-BOCS)
#### Description
- Yale-Brown obsessive compulsive scale (Y-BOCS) is a 10-item self-reported questionnaire used to assess the severity of symptoms, as well as monitor treatment improvement in patients with obsessive compulsive disorder (OCD). 5 items measure obsessions and 5 items measure compulsions, all in terms of the time occupied, how much they interfere with functioning, the patient’s degree of distress, and his or her attempts to resist symptoms and the ability to control them successfully. Each item is rated 0 = no symptoms to 4 = extreme symptoms, yielding a minimum possible score  = 0 and a maximum possible score = 40.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.yale_brown_obsessive_compulsive_scale.v1 (NEW)
- openEHR-EHR-EVALUATION.yale_brown_obsessive_compulsive_scale.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/YBOCS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/YBOCS_combined/1?language=sv))
----------
### <b>Young Mania Rating Scale</b> (YMRS)
#### Description
- The Young Mania Rating Scale (YMRS) is used to measure severity of manic episodes. It consists of eleven items which the clinician rates based on the assessment of the patients current condition during the course of the interview.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.ymrs.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/YMRS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/YMRS_combined/1?language=sv))
----------
# Pulmonology
### <b>ARISCAT</b>
#### Description
- ARISCAT Score for Postoperative Pulmonary Complications predicting risk of pulmonary complications after surgery, including respiratory failure.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.ariscat_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-EVALUATION.ariscat_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ARISCAT/1?language=en))
----------
### <b>du Bois Score for Idiopathic Pulmonary Fibrosis (IPF) Mortality</b>
#### Description
- du Bois Score for Idiopathic Pulmonary Fibrosis (IPF) Mortality utilises clinical indicators and PFT to provide prognostic information for those IPF patients needing lung transplant

#### Archetype dependency
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.du_bois_score_for_ipf_mortality.v1 (NEW)
- openEHR-EHR-EVALUATION.du_bois_ipf_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/du_Bois_IPF_combined/1?language=en))
----------
### <b>BODE Index for COPD Survival</b>
#### Description
- The tool to predict the 4-year survival rate in COPD patients.

#### Archetype dependency
- openEHR-EHR-EVALUATION.bode_index_for_copd_survival.v0 (NEW)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_mass_index.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/BODE_Index_COPD_survival/1?language=en))
----------
### <b>Bova Score for Pulmonary Embolism Complications</b>
#### Description
- Bova Score is used to predict the intermediate and high-risk levels of developing pulmonary embolism (PE) related complications and mortality in hemodynamically stable (Systolic BP >=90mmhg) patients. It considers four attributes, namely, heart rate, systolic BP, elevated cardiac troponin levels and Right Ventricular (RV) dysfunction

#### Archetype dependency
- openEHR-EHR-OBSERVATION.bova_score_for_pulmonary_embolism_complications.v1 (NEW)
- openEHR-EHR-EVALUATION.bova_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Bova_Score/1?language=en))
----------
### <b>COPD Assessment Test (CAT)</b>
#### Description
- The scoring tool to assess COPD symptom burden on patients' overall health.

#### Archetype dependency
- openEHR-EHR-EVALUATION.cat_copd_assessment_test.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CAT_COPD_Assessment_Test/1?language=en))
----------
### <b>DECAF Score for Acute Exacerbation of COPD</b>
#### Description
- The interpretation of DECAF score to predict in-hospital mortality risk for patient with acute exacerbation of COPD.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.extended_mrc_emrc_dyspnea_scale.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.decaf_score_copd.v1 (NEW)
- openEHR-EHR-EVALUATION.decaf_score_copd.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/DECAF_score_COPD/1?language=en))
----------
### <b>GAP Index for idiopathic pulmonary fibrosis mortality</b>
#### Description
- The GAP (“Gender, Age, and Physiology”)  index for idiopathic pulmonary fibrosis mortality Score provides 1, 2, and 3-year mortality estimates for patients with IPF (Idiopathic Pulmonary Fibrosis) and needing lung transplantation.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.gap_index_for_idiopathic_pulmonary_fibrosis_mortality.v1 (NEW)
- openEHR-EHR-EVALUATION.gap_index_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Gap_index_for_IPF_mortality_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/Gap_index_for_IPF_mortality_combined/1?language=sv))
----------
### <b>Manchester Score for small cell lung cancer</b>
#### Description
- The Manchester Score for prognosis in small cell lung cancer helps to provide a 2 year prediction of small cell carcinoma of the lung.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.karnofsky_performance_status_scale.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-urea_and_electrolytes.v1 (NEW)
- openEHR-EHR-OBSERVATION.manchester_score_for_prognosis_in_small_cell_lung_cancer.v1 (NEW)
- openEHR-EHR-EVALUATION.manchester_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Manchester_Score_SCC_lung_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Manchester_Score_SCC_lung_combined/1?language=sv))
----------
### <b>PERC Rule for Pulmonary Embolism</b>
#### Description
- A set of eight criteria to rule out PE (Pulmonary Embolism) in patients where PE is considered but the patient is deemed low-risk. PE can be ruled out if the patient is deemed low-risk and does not satisfy any of the PERC criteria.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.perc.v1 (NEW)
- openEHR-EHR-EVALUATION.perc_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PERC/1?language=en))
----------
### <b>PSI/PORT Score</b>
#### Description
- The PSI/PORT Score is the rule and scoring system for risk stratification in patient with community acquired pneumonia.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.psi_port_score.v1 (NEW)
- openEHR-EHR-EVALUATION.psi_port_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/PSI-PORT_Pneumonia_Risk_Stratification/1?language=en))
----------
### <b>RAPID Score for Pleural Infection</b>
#### Description
- The RAPID Score is used to assess the risk levels in the patients with pleural infection. It is based on five attributes, namely, Serum Urea, Age, Purulence of the pleuritic fluid, Infection source and Serum albumin. Each attribute is given points from 0 to 2. This is one of the useful factor in determining the treatment regime in such cases.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.rapid_score_for_pleural_infection.v1 (NEW)
- openEHR-EHR-EVALUATION.rapid_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Rapid_Score/0?language=en))
----------
### <b>Respiratory ECMO Survival Prediction (RESP) Score </b>
#### Description
- RESP (Respiratory ECMO Survival Prediction) Score is a tool to predict in-hospital survival for patients with adult respiratory failure treated with ECMO.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.resp_score.v1 (NEW)
- openEHR-EHR-EVALUATION.resp_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/RESP_score_respiratory_ecmo_survival_prediction/1?language=en))
----------
### <b>SMART-COP Score </b>
#### Description
- SMART-COP Score is used to predict the need for intensive respiratory or vasopressor support (IRVS) in community-acquired pneumonia (CAP)

#### Archetype dependency
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.smart_cop_score_for_pneuminia_severity.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-serum_albumin.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.smart_cop_score_for_pneumonia_severity_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SMART-COP_Score/1?language=en))
----------
# Surgery
### <b>Preoperative Mortality Predictor Score</b> (PMP)
#### Description
- Predicts risk of perioperative mortality in general surgery patients.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.preoperative_mortality_predictor_pmp_score.v0 (NEW)  
- openEHR-EHR-EVALUATION.preoperative_mortality_predictor_pmp_score.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Preoperative_Mortality_Predictor_PMP_Score_guideline/1?language=en))
----------
### <b>Surgical Apgar Score for Postoperative Risk</b> (SAS)
#### Description
- Surgical Apgar Score (SAS) for Postoperative Risk predicts postoperative risk of major complication, including death.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.surgical_apgar_score_sas_for_postoperative_risk.v0 (NEW)
- openEHR-EHR-EVALUATION.surgical_apgar_score_sas_for_postoperative_risk.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Surgical_Apgar_Score_SAS_for_Postoperative_Risk/1?language=en))
----------
# Rheumatology
### <b>ACR/EULAR Rheumatoid Arthritis</b>
#### Description
- Criteria developed by the ACR (American College of Rheumatology)/EULAR (European League Against Rheumatism) working groups in 2010 used to identify early signs that would make a high likelihood of “definite RA” (Rheumatoid Arthritis) of otherwise undiagnosed patients with undifferentiated synovitis.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.acr_eular_ra_classification.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ACR_EULAR_RA_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ACR_EULAR_RA_combined/1?language=sv))
----------
### <b>Acute Gout Diagnosis Rule</b>
#### Description
- An easy to use diagnostic rule for determining whether a patient's symptoms are due to acute gouty arthritis, and if there is need for further laboratory testing. The assessment is a clinical one that is made without joint fluid analysis. Points are assigned for each of 7 variables: sex, previous report of arthritis, onset within 1 day, joint redness, involvement of 1st metatarsophalangeal joint, cardiovascular disease and serum uric acid level. A total score <=4 is unlikely to be gout (gout prevalence 2.2%), score >4 and <8 is indeterminate (gout prevalence 31.2%), and a score >=8 is likely to be gout (gout prevalence 80.4%). Synovial fluid analysis of the affected joint for monosodium urate (MSU) crystals is recommended in the indeterminate group.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.acute_gout_diagnosis_rule.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.history_prior_medical_diagnoses.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-uric_acid.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Acute_gout_diagnosis_rule_combined/1?language=en))
----------
### <b>Clinical Disease Activity Index</b> (CDAI)
#### Description
- Clinical disease activity index (CDAI) is a composite score for assessing disease activity in individuals with rheumatoid arthritis (RA). It is the numerical sum of four parameters: the number of tender (0 - 28) and swollen (0 - 28) joints the patient has, and the visual analogue scale scores for patient (0 - 10) and physician (0 - 10) global assessments of the level of disease activity [0.0 = low disease activity/patient doing very well; 10.0 = high disease activity/patient doing very poor].

#### Archetype dependency
- openEHR-EHR-OBSERVATION.clinical_disease_activity_index.v1 (NEW)
- openEHR-EHR-OBSERVATION.disease_activity_index_joint_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.patient_global_assessment_arthritis_activity.v1 (NEW)
- openEHR-EHR-OBSERVATION.provider_global_assessment_arthritis_activity.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CDAI_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/CDAI_combined/1?language=sv))
----------
### <b>Disease Activity Score 28-CRP</b> (DAS28-CRP)
#### Description
- Disease activity score 28-CRP (DAS28-CRP) is a calculated score for assessing disease activity in individuals with rheumatoid arthritis (RA). It is calculated from a formula using four parameters: the number of tender Disease activity score 28-CRP (DAS28-CRP) is a calculated score for assessing disease activity in individuals with rheumatoid arthritis (RA). It is calculated from a formula using four parameters: the number of tender (0 - 28) and swollen (0 - 28) joints the patient has, the patient global assessment of disease activity (on a visual analogue scale 0.0 -100.0), and the patient's circulating level of the inflammatory biomarker C-reactive protein (CRP).

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.disease_activity_index_joint_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.disease_activity_score_28_crp.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_c_reactive_protein.v1 (NEW)
- openEHR-EHR-OBSERVATION.patient_global_assessment_arthritis_activity.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/DAS28-CRP.v1.dsv?token=44415332382d4352502e7631:1546300799000:9f143b5250337fc1ff5a38c4de7d2cf1&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/DAS28-CRP.v1.dsv?token=44415332382d4352502e7631:1546300799000:9f143b5250337fc1ff5a38c4de7d2cf1&language=sv))
----------
### <b>Disease Activity Score 28-ESR</b> (DAS28-ESR)
#### Description
- Disease activity score 28-ESR (DAS28-ESR) is a calculated score for assessing disease activity in individuals with rheumatoid arthritis (RA). It is calculated from a formula using four parameters: the number of tender (0 - 28) and swollen (0 - 28) joints the patient has, the patient global assessment of disease activity (on a visual analogue scale 0.0 -100.0), and the patient's erythrocyte sedimentation rate (ESR).

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.disease_activity_index_joint_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.disease_activity_score_28_esr.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test-esr.v1 (NEW)
- openEHR-EHR-OBSERVATION.patient_global_assessment_arthritis_activity.v1 (NEW)

#### Launch ([ENG](https://common-clinical-models.cambiocds.com/km/views/execution/DAS28-ESR.v1.dsv?token=44415332382d4553522e7631:1546300799000:c560a70d375ca02abf1ef59ec1d568aa&language=en))/([SWE](https://common-clinical-models.cambiocds.com/km/views/execution/DAS28-ESR.v1.dsv?token=44415332382d4553522e7631:1546300799000:c560a70d375ca02abf1ef59ec1d568aa&language=sv))
----------
### <b>Jones Criteria for Acute Rheumatic Fever Diagnosis</b>
#### Description
- ones Criteria is used to diagnose the initial attacks of Acute Rheumatic Fever (ARF). It consists of 2 Required criteria, 5 Major criteria and 6 Minor criteria ( 2 Clicinal findings and 4 lab findings). The presence of at least 1 Required criteria and 2 Major criteria or 1 major criteria and 2 minor criteria and 1 Required criteria is suggestive of positive ARF diagnosis.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.jones_criteria.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/JonesCriteria/1?language=en))
----------
### <b>Simplified Disease Activity Index</b> (SDAI)
#### Description
- Simplified disease activity index (SDAI) is a composite score for assessing disease activity in individuals with rheumatoid arthritis (RA). It is the numerical sum of five parameters: the number of tender (0 - 28) and swollen (0 - 28) joints the patient has, the visual analogue scale scores for patient (0 - 10) and physician (0 - 10) global assessments of the level of disease activity [0.0 = low disease activity/patient doing very well; 10.0 = high disease activity/patient doing very poor], and the patient's circulating level of the inflammatory biomarker C-reactive protein (CRP).

#### Archetype dependency
- openEHR-EHR-OBSERVATION.disease_activity_index_joint_score.v1 (NEW)
- openEHR-EHR-OBSERVATION.lab_test_c_reactive_protein.v1 (NEW)
- openEHR-EHR-OBSERVATION.patient_global_assessment_arthritis_activity.v1 (NEW)
- openEHR-EHR-OBSERVATION.provider_global_assessment_arthritis_activity.v1 (NEW)
- openEHR-EHR-OBSERVATION.simplified_disease_activity_index.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SDAI_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SDAI_combined/1?language=sv))
----------
# Trauma Care
### <b>ABC Score for massive transfusion</b>
#### Description
- Assessment of Blood Consumption (ABC) Score is used for early and rapid estimation of the need for massive transfusion in acutely injured patients, using four simple clinical and bedside criteria: penetrating mechanism of injury, arrival systolic blood pressure of 90 mmHg or less, arrival heart rate of 120 bpm or greater, and positive FAST (focused assessment with sonography in trauma). The presence of any variable contributes one point to the total score giving a minimum score of 0 and a maximum possible score of 4. A score of 2 or greater is likely to require massive transfusion.
ABC score was the simplest and the quickest, but least accurate (13.1%), in an efficiency assessment of massive transfusion scoring systems, when compared with trauma associated severe haemorrhage (TASH) and emergency transfusion score (ETS).

#### Archetype dependency
- openEHR-EHR-OBSERVATION.abc_score_massive_transfusion.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.imaging_exam-FAST.v1 (NEW)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ABC_score_massive_transfusion_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ABC_score_massive_transfusion_combined/1?language=sv))
----------
### <b>Blast Lung Injury Severity Score</b> (BLI)
#### Description
- Blast lung injury severity score used to Stratify primary blast lung injuries into three categories to guide ventilator treatment.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.blast_lung_injury_severity_score.v0 (NEW)
- openEHR-EHR-EVALUATION.blast_lung_injury_severity_score.v0 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Blast_Lung_Injury_Severity_Score/1?language=en))
----------
### <b>Canadian C-Spine Rule</b> (CCR)
#### Description
- The Canadian C-spine Rule (CCR) helps to safely rule out CSI (Cervical spine injury) in trauma patients who are in a stable and alert condition without needing to resort to taking radiographic images.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.canadian_c_spine_rule.v1 (NEW)
- openEHR-EHR-EVALUATION.canadian_c_spine_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/CCR_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/CCR_combined/1?language=sv))
----------
### <b>Canadian CT Head Injury/Trauma Rule</b> (CCHR)
#### Description
- The Canadian CT Head Injury/Trauma Rule (CCHR) provides clinicians a method to exclude patients with a head injury from having to have unnecessary imaging.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.canadian_ct_head_injury_rule.v1 (NEW)
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.glasgow_coma_scale.v1 (openEHR CKM)
- openEHR-EHR-EVALUATION.canadian_ct_head_injury_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Canadian_CT_head_injury_rule_combined/1?language=en))
----------
### <b>Injury Severity Score</b> (ISS)
#### Description
- Anatomical based scoring system for numerical description of the severity of injury in persons who have sustained trauma to mutiple body regions. ISS = A*A + B*B + C*C, where A, B and C are the AIS (abbreviated injury scale) scores assigned to the most severe injuries in the three most severely injured body regions (head/neck, face, chest, abdomen, extremities and skin). Possible AIS scores range from 0 = no injury to 5 = critical injury, while possible ISS ranges from 0 - 75. An unsurvivable injury (AIS score of 6) in any body region results in the individual automatically assigned an ISS of 75 - an injury incompatible with life. ISS shows linear correlation with hospitalisation, morbidity and mortality following trauma.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.injury_severity_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ISS/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/ISS/1?language=sv))
----------
### <b>Revised Trauma Score</b> (RTS)
#### Description
- Revised Trauma Score (RTS) is a physiologic score of injury severity performed at first patient contact following trauma, and it numerically summarizes assessments of circulatory (Systolic Blood Pressure), respiratory (Respiratory Rate) and central nervous system (Glasgow Coma Scale score) function, using coded and weighted forms of the three physiologic variables. It has high inter-rater ability and is used to quantify the severity of injury, to predict survival/death outcome and (with unweighted forms of the variables) as a triage tool in the pre-hospital setting (Triage-RTS). RTS is scored from 0 - 7.8408 (includes non-integer values), and higher RTS scores are associated with greater probability of survival. T-RTS is scored from 0 - 12 (only integer values), and patients with T-RTS = 1 - 10 (T1) require immediate life-saving intervention; T-RTS = 11 (T2) require urgent intervention within two to four hours, T-RTS = 12 (T3) can have delayed care, while T-RTS = 0 implies a dead patient.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.glasgow_coma_scale.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.respiration.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.revised_trauma_score.v1 (NEW)
- openEHR-EHR-EVALUATION.revised_trauma_score.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/RTS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/RTS_combined/1?language=sv))
----------
### <b>Simplified Motor Score</b> (SMS)
#### Description
- The Simplified Motor Score provides a basic assessment of head trauma patients compared to the GCS (Glasgow Coma Scale).

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.simplified_motor_score.v1 (NEW)
- openEHR-EHR-EVALUATION.simplified_motor_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SMS_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/SMS_combined/1?language=sv))
----------
### <b>Trauma Associated Severe Hemorrhage</b> (TASH.v1)
#### Description
- Trauma Associated Severe Hemorrhage (TASH) score is used in the management of severe haemorrhage and to predict the risk of needing to provide a massive transfusion for a trauma patient.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.basic_demographic.v1 (NEW)
- openEHR-EHR-OBSERVATION.blood_pressure.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-blood_gases.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.lab_test-full_blood_count.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.pulse.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.tash.v1 (NEW)
- openEHR-EHR-EVALUATION.trauma_associated_severe_hemorrhage_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/TASH_combined/1?language=en))/([SWE](https://development.cds-platform.com/ckm/clinical-knowledge-manager/latest/view/TASH_combined/1?language=sv))
----------
### <b>Trauma Associated Severe Hemorrhage</b> (TASH.v2)
#### Description
- TASH Score helps in determining the need for massive transfusion in trauma patients with severe hemorrhage. The score is based on clinical signs and laboratory test results. This score therefore helps in reducing the risk of morbidity and mortality in trauma patients caused either by delaying the initiation of massive transfusion or by transfusing blood products unnecessarily.

#### Archetype dependencies
- openEHR-EHR-OBSERVATION.tash_score.v1 (NEW)
- openEHR-EHR-EVALUATION.tash_score_assessment.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/TASh_Score/2?language=en))
----------
# Urology
### <b>Revised Urinary Incontinence Scale</b> (RUIS)
#### Description
- To assess urinary incontinence and to monitor patient outcomes following treatment.

#### Archetype dependency
- openEHR-EHR-OBSERVATION.revised_urinary_incontinence_scale_ruis.v1 (NEW)
- openEHR-EHR-EVALUATION.revised_urinary_incontinence_scale_ruis.v1 (NEW)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Revised_urinary_incontinence_scale_ruis_guideline/1?language=en))
----------
### <b>Urine output fluid balance</b>
#### Description
- Calculates the urine output rate and fluid balance, based on fluid intake and total urine output under a specified interval of time. Urine output rate {ml/kg/hr} = total urine output {ml} / (weight {kg} x specified interval {hours}); Fluid balance {ml} = fluid intake {ml} - total urine output {ml}. These calculations help identify oliguria, defined as urine output <500 ml in 24 hr (0.5 ml/kg/h) in an adult, and <1 L in 24 hr (1 mL/kg/h) in a child; acute kidney injury (AKI) or acute renal failure (ARF).

#### Archetype dependency
- openEHR-EHR-OBSERVATION.body_weight.v1 (NEW)
- openEHR-EHR-OBSERVATION.urine_output.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.fluid_balance.v1 (openEHR CKM)

#### Launch ([ENG](https://development.cds-platform.com/ckm/clinical-knowledge-manager/demo/view/Urine_output_fluid_balance_Calculation/1?language=en))
----------

### Disclaimer

_The applications presented on this page have been published for **demonstration purposes** only and should **NOT** be used to make medical decisions in their current state. The apps are not intended to replace clinical judgement and all clinical information must be validated by the user prior to use. The User assumes sole responsibility for any decisions made or actions taken based on information generated by the CDS applications. Cambio Healthcare Systems and the individual authors of the published clinical models assume no liability of any kind._