# Source
M. H. Wang et al., "AI-Based Advanced Approaches and Dry Eye Disease Detection Based on Multi-Source Evidence: Cases, Applications, Issues, and Future Directions," in Big Data Mining and Analytics, vol. 7, no. 2, pp. 445-484, June 2024, doi: 10.26599/BDMA.2023.9020024.
keywords: {Ethics;Biomarkers;Predictive models;Eye diseases;Prediction algorithms;Data models;Ophthalmology;Artificial Intelligence (AI);Dry Eye Disease (DED) detection;ophthalmology;multi-source evidence},
# Main contribution
- reserach for distinct AI-based applications and influences for the detection of DED in past five years -> 16 distinct AI-based approaches for the detection of DED come out.
- Collecting data set and cutting-edge technology for DED -> 11 different types of detection methods for DED are defined.
- categorize AI-powered prognostic techniques, detection benchmarks, and evidentiary foundations into three discrete clusters.
- amalgamation of evidential inputs from diverse sources and diagnostic standards in the quest for enhanced accuracy and efficacy in DED detection and diagnosis.
# Overview
### Section 2: Outstanding databases during past five years
### Section 3: Research on the examples and various application for AI-based detection of DED
### Section 4: Discussing challenges, possible sollutions and future development
### Section 5: Results
### Section 6: Conclusion
# Section 2: Databases Review
including ophthalmic images, videos, and electronic demographic medical records. Some of widely used ones include TBUT videos, Cornea Fluorescein Staining (CFS) images, ultrasonic images, interferometry and slit-lamp images, IVCM images, meibomian images, blink videos, CASPs, OCT images, demographic data sets, and OSDI questionnaire.
# Section 3: Methods
### Statistical Analysis Methods
- tools: **SPSS** and **MedCalc**
- Tear proteins vary in DED patients: proteomic analysis indicators of **MedCalc t-test** and **Mann-Whitney test**_(60 DED patients (BUT < 10 s) and 30 normal subjects (BUT > 10 s))_
  > _60 DED patients (BUT < 10 s) and 30 normal subjects (BUT > 10 s). This research delivers a significant value for DED early screening with proteomic symptoms._
- Investigate associations between DED and anxiety and depression: **Logistic regression algorithms** are used for the association evaluation.
  > _460 611 subjects are involved, including 7207 DED patients, 20 004 anxiety patients, and 30 100 depression patients. Findings show that there are significant relationships between DED and anxiety and depression (the odds ratio of DED and anxiety is 2.8, and that of DED and depression is 2.9)._
- Explore the safety and efficacy of OC-01 (varenicline solution) nasal spray on DED: least squares mean differences, Pearson χ2, test, Cochran-Mantel-Haenszel test, ANCOVA model, and two-sided t-tests at a Dunnett-corrected 5% significance level.
  > _Findings show that OC-01 nasal spray is highly associated with the DED score, which has a good performance of safety, efficacy, and tolcrationt_
##### Importance of Statistical Analysis
1. Scrutinize and interpret vast dataset -> detect noteworthy risk factors -> construct predictive models
2. Reveal connections between clinical variables and DED
3. Facilitate the evaluation of the effectiveness of various diagnostic tests or treatments.
4. Aids in establishment of standardized criteria
5. Determine thresholds for disease classification and Evaluate diagnostic tools performance.
6. Facilitate early detection and personalized treatment strategies on DED
### Typical Machine/deep learning methods
- proposed an ML model for detecting dry eye disease by automatically defining 11 image features for Interfering Fringe Color (IFC) images.
- employed ML algorithms, such as logistic classifier, naive Bayes, support vector machines, and random forests for classifying DED based on mean osmolarity records of 40 subjects (20 with DED and 20 normal).
- conducted research on the application of ML models for predicting DED in post-vitrectomy patients. They employed supervised ML models, namely Logistic Regression (LR) and Artificial Neural Network (ANN)
### FL and GNN (**Possible improvement**)
- trust and understanding / application may better than ML
- Lack of data(How to improve data quality)
### EAI
XAI for improving databases quality
### Metaverse
# Section 4: Classification for multi-source AI application on DED
### Ground Truth and/or Comparable Criteria for AI-Based DED Detection
##### DED Detection Based on Tear Break-Up Time
- Ground truth for AI detecting methods
- ML has been employed to identify ROI in TBUT
- challenges and issues arise due to the lack of publicly available datasets and the quality of obtained data
- the mean value of three TBUT measurements was used 
##### DED Detection Based on Schirmer's Test
##### DED Detection Based on Tear Meniscus Height
##### DED Detection Based on Ocular Surface Disease Index Questionnaires
##### DED Detection Based on Cornea Fluorescein Staining Score
##### DED Detection Based on Cornea Fluorescein Staining Score
### Potential Methods for AI-Based DED Detection
##### Sub-Basal Corneal Nerve Fibre Parameter Detection Based on IVCM Images
##### Meibomian Gland Dynamic Detection Based on Meibomian Images
##### Lid Margin Abnormality Detection Based on Colorful Anterior Segment Photographs
##### Interpalpebral Height and Incomplete Blinking Detection Based on Blink Videos
##### Corneal Epithelium and Tear Film Layer Abnormal Pattern Detection Based on OCT Images
##### Central Corneal Thickness Measurement Based on Ultrasonic Images
### Supplemented Methods for AI-Based DED Detection
##### DED Detection Based on Tear Osmolarity
##### DED Detection Based on Proteomic Analysis
##### DED Detection Based on Tcm Methods
> however, due to the different detection methods of dry eyes in hospitals of traditional chinese and western medicine, the detection standards, basis and schemes of traditional chinese and western medicine are even more different, such as the medication mode, type and dose of western medicine, the quantitative standard of syndrome of traditional Chinese medicine, the distribution and frequency of acupuncture points, etc., resulting in great differences in detection data.
##### DED Census Based on Demographic Factors
# Personal Thoughts
- Improving the quality of databases is needed.
- Trying other advanced AI based methods which have been used in other clinical area is necessary.
- interpretability of ML/DL (hard to develop)
- Speeding convergence rate of NLP

