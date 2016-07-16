# Welcome

This page will be used to showcase the clinical models developed for this project. The project team is continuously developing new applications and this page will be updated regularly with links to fully executable applications. The models are available in English and Swedish and no credentials are needed to test them.  

**Feel free to give them a try!**
<br></br>

### <b>Applications</b>
----------
<b>Apgar Score</b>
####Description
- Calculation of the Apgar score as a simple, repeatable method to document the state of the newborn infant immediately after birth. The clinical score is derived from assessment of respiratory effort, heart rate, reflex irritability, muscle tone and skin colour.

####Archetype dependency
- openEHR-EHR-OBSERVATION.apgar.v1 (openEHR CKM)


####Launch ([ENG](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=en))/([SWE](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=sv))

----------
<b>BMI</b> (Body Mass Index)
####Description
- Body Mass Index is a calculated ratio describing how an individual's body weight relates to the weight that is regarded as normal, or desirable, for the individual's height.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.body_mass_index.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)


####Launch ([ENG](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=en))/([SWE](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=sv))

----------
<b>BSA (Dubois)</b> (Body Surface Area)
####Description
- The measured or calculated surface area of a human body, commonly referred to as BSA. Dubois' formula.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.body_surface_area.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)

####Launch ([ENG](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=en))/([SWE](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=sv))

----------
<b>BSA (Mosteller)</b> (Body Surface Area)
####Description
- The measured or calculated surface area of a human body, commonly referred to as BSA. Mosteller's formula.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.body_surface_area.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.body_weight.v1 (openEHR CKM)
- openEHR-EHR-OBSERVATION.height.v1 (openEHR CKM)

####Launch ([ENG](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=en))/([SWE](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=sv))

----------
<b>CRB-65</b>
####Description
- Clinical scoring system used to predict severity of community-acquired pneumonia, measured in 30-day mortality. CRB-65 is an acronym for Confusion, Respiratory rate, Blood pressure and age (over or equal to) 65.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.crb_65.v1 (NEW)
- openEHR-EHR-EVALUATION.crb_65_assessment.v1 (NEW)
- openEHR-EHR-OBSERVATION.crb_65_questionnaire.v1 (NEW)

####Launch ([ENG](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=en))/([SWE](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=sv))

----------
<b>CURB-65</b>
####Description
- Scoring system used to predict severity of community-acquired pneumonia, measured in 30-day mortality. CRB-65 is an acronym for Confusion, blood Urea nitrogen level, Respiratory rate, Blood pressure and age (over or equal to) 65.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.curb_65.v1 (NEW)
- openEHR-EHR-EVALUATION.curb_65_assessment.v1 (NEW)
- openEHR-EHR-OBSERVATION.curb_65_questionnaire.v1 (NEW)

####Launch ([ENG](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=en))/([SWE](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=sv))

----------
<b>qSOFA</b> (quick Sepsis Organ Failure Assessment)
####Description
- qSOFA is an acronym for quick Sepsis Related Organ Failure Assessment. It is used to identify patients with suspected infection who have a greater risk of poor outcome outside of the intensive care unit. qSOFA consists of three criteria: altered mental state (GCS\u003c15), fast respiratory rate (≥22 breaths per min), and low blood pressure (SBP≤100 mmHg). Each criteria is worth one point.

####Archetype dependencies
- openEHR-EHR-OBSERVATION.qsofa.v1 (NEW)
- openEHR-EHR-EVALUATION.qsofa_assessment.v1 (NEW)


####Launch ([ENG](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=en))/([SWE](http://104.155.103.229:8080/km/views/execution/qSofa.v1.dsv?token=71536f66612e7631:1469035730833:a35c38901dbca28dc4cd26e4f428aeaf&language=sv))

----------