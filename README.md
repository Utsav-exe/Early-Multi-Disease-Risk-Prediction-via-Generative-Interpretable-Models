# Early Multi-Disease Risk Prediction via Generative Interpretable Models

**UROP Project ID:** UR2526DSBS968<br>
**Mentor:** Dr. Ragupathi T., Data Science and Business Systems<br>
**Project Status:** ONGOING

## Problem Statement & Motivation

### The Challenge
Current medical predictive models face three significant limitations:
* **Comorbidity Complexity:** Most existing models predict single diseases in isolation, failing to capture the risk of multiple simultaneous conditions (e.g., Diabetes + Heart Disease).
* **Data Scarcity:** Early-stage medical datasets are often sparse, containing missing values or incomplete lab reports.
* **Black Box Nature:** High-accuracy deep learning models lack interpretability, making them untrustworthy for clinical adoption.

### The Motivation
To create a unified framework that not only predicts multi-disease risks early but also explains the cause to doctors, bridging the gap between AI accuracy and clinical trust.


## Tech Stack & Tools

* **Programming Language:** Python
* **Frameworks & Libraries:** PyTorch, CTGAN library, SHAP
* **Machine Learning & AI Models:** GAIN (Generative Adversarial Imputation Nets), CTGAN, XGBoost, Deep Neural Networks
* **Target Datasets:** MIMIC-III, UCI Diabetes 130-US


## Proposed Methodology

The project follows a four-phase architecture:

1. **Phase 1: Data Acquisition & Preprocessing**
   * Collection of multi-label datasets (e.g., MIMIC-III, UCI Diabetes 130-US).
2. **Phase 2: Generative Modeling (The Solution)**
   * Implementation of CTGAN or GAIN to impute missing values and augment the dataset to balance rare disease classes. 
3. **Phase 3: Multi-Label Prediction**
   * Training a robust classifier (e.g., XGBoost or Deep Neural Network) on the augmented data.
4. **Phase 4: Interpretability Integration**
   * Applying SHAP values to generate individual patient risk reports explaining the "Why" behind the prediction. 


## Project Progress

**Current Phase:** Literature Review Phase (10% Complete)

* **Domain Analysis:** Completed analysis of existing challenges in multi-disease prediction.
* **Literature Survey:** Conducted a comprehensive review of 10+ papers covering Multi-Label Learning, GANs in Healthcare, and Explainable AI.
* **Gap Identification:** Identified the lack of "Generative Interpretable" pipelines as a key research gap.
* **Tool Selection:** Finalized the tech stack (Python, PyTorch, CTGAN library, SHAP).

### Next Steps
* **30% Milestone:** Dataset acquisition and cleaning, followed by the initial implementation of the Generative Model (CTGAN) to generate synthetic samples.
* **50% Milestone:** Training the multi-label classifier and running a comparative analysis ("With vs. Without" Generative Augmentation).
* **70-100% Milestone:** Integration of SHAP for explainability and drafting the research paper.


## Team

* **Utsav Saxena** (RA2411056010221, DSBS)
* **Sarthak Sahu** (RA2411056010231, DSBS)


## References

1. Yoon, J., Jordon, J., & van der Schaar, M. (2018). GAIN: Missing Data Imputation using Generative Adversarial Nets. *ICML*.
2. Xu, L., Skoularidou, M., Cuesta-Infante, A., & Veeramachaneni, K. (2019). Modeling Tabular Data using Conditional GAN (CTGAN). *NeurIPS*.
3. Lundberg, S. M., & Lee, S. (2017). A Unified Approach to Interpreting Model Predictions (SHAP). *NeurIPS*.
4. Che, Z., Purushotham, S., Khemani, R., & Liu, Y. (2018). Distilling Knowledge from Deep Networks with applications to Healthcare Domain.
