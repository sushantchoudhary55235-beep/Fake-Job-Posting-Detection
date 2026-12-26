# PRODUCT REQUIREMENTS DOCUMENT (PRD)

# FakeGuard AI
### AI-Powered Fake Job Posting Detection System

**Document Version:** 1.0  
**Status:** Initial Draft  
**Project Type:** Data Science / Machine Learning / NLP  
**Project Level:** Intermediate to Advanced  
**Primary Domain:** Fraud Detection and Recruitment Security

---

## 1. Product Overview

### 1.1 Product Name

**FakeGuard AI – AI-Powered Fake Job Posting Detection System**

### 1.2 Product Description

FakeGuard AI is an intelligent job-posting fraud detection platform designed to identify potentially fraudulent job advertisements using Machine Learning, Natural Language Processing (NLP), and Transformer-based Deep Learning models.

The system analyses job advertisements, including job descriptions, company profiles, requirements, benefits, salary information, and other available attributes, to predict whether a posting is legitimate or potentially fraudulent.

The platform will provide users with:
- Real-time job posting classification.
- Fraud probability or model confidence scores.
- Identification of suspicious keywords and characteristics.
- Explainable predictions.
- An interactive web interface.

The system will compare traditional Machine Learning approaches with modern Transformer-based NLP approaches to evaluate their effectiveness in identifying fraudulent job postings.

### 1.3 Vision

To develop an intelligent and explainable fraud detection platform that helps job seekers and recruitment platforms identify suspicious job advertisements and make safer employment-related decisions.

---

## 2. Problem Statement

Online recruitment platforms contain fraudulent job advertisements that may mislead job seekers through fake employment opportunities, unrealistic salary promises, misleading company information, and suspicious recruitment practices.

Manually reviewing every job advertisement is time-consuming and difficult to scale.

Traditional keyword-based approaches may also fail to understand the context and language patterns used in fraudulent advertisements.

There is a need for an automated system capable of analysing textual and structured job-posting information to identify potentially fraudulent advertisements.

FakeGuard AI aims to address this problem through machine learning, NLP, and transformer-based classification.

---

## 3. Project Objectives

The primary objectives are:

1. Develop an automated fake job posting classification system.
2. Perform data cleaning and exploratory data analysis on real-world job-posting data.
3. Identify patterns and characteristics associated with fraudulent advertisements.
4. Apply NLP techniques to analyse job descriptions and company information.
5. Develop and compare traditional Machine Learning classification models.
6. Fine-tune a pretrained Transformer model using Hugging Face.
7. Address class imbalance to improve fraudulent-job detection.
8. Implement explainable AI techniques to understand model predictions.
9. Develop an interactive web application for job-posting analysis.
10. Deploy the application and publish the trained model.

---

## 4. Target Users

### 4.1 Job Seekers
Individuals who want to evaluate whether an online job advertisement appears suspicious before applying.

### 4.2 Recruitment Platforms
Platforms that want to explore automated fraud-detection solutions for supporting job-posting moderation.

### 4.3 Recruitment Administrators
Moderators who need assistance identifying potentially fraudulent advertisements for manual review.

### 4.4 Data Science Researchers
Individuals interested in fraud detection, NLP, classification and explainable AI.

---

## 5. Scope of the Project

### 5.1 In-Scope Features

The initial release will include:

- Job posting data ingestion.
- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- NLP-based text processing.
- Structured feature engineering.
- Traditional Machine Learning models.
- Transformer-based classification using Hugging Face.
- Model evaluation and comparison.
- Imbalanced dataset handling.
- Explainable AI.
- Interactive job-posting prediction.
- Model deployment.
- Project documentation.

### 5.2 Out-of-Scope Features

The initial version will not include:

- Automatic scraping of recruitment websites.
- Direct integration with LinkedIn, Indeed or other job portals.
- Automatic reporting or removal of job advertisements.
- Verification of company registration or legal identity.
- Real-time access to government fraud databases.
- Guaranteed detection of every fraudulent advertisement.
- Automated blocking of job applications.

These features may be considered for future versions.

---

## 6. Dataset Requirements

### 6.1 Primary Dataset

**Dataset:** Real / Fake Job Posting Prediction

**Source:** Kaggle – https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction

### 6.2 Dataset Statistics

| Attribute | Value |
|---|---:|
| Total records | 17,880 |
| Genuine postings | 17,014 |
| Fraudulent postings | 866 |
| Features | 18 |
| Fraudulent percentage | Approximately 4.8% |
| Genuine percentage | Approximately 95.2% |

### 6.3 Important Dataset Features

**Textual Features**
- title
- company_profile
- description
- requirements
- benefits

**Categorical Features**
- employment_type
- required_experience
- required_education
- industry
- function
- location
- department
- salary_range

**Binary Features**
- telecommuting
- has_company_logo
- has_questions

**Target Variable**
- fraudulent

Target encoding:
- 0 = Genuine job posting.
- 1 = Fraudulent job posting.

### 6.4 Dataset Challenges

- Significant class imbalance.
- Missing values in several columns.
- Unstructured textual information.
- Potential HTML content.
- Inconsistent job-posting descriptions.
- Limited representation of fraudulent postings.

The dataset will be inspected before finalizing preprocessing and feature-selection decisions.

---

## 7. Functional Requirements

### FR-01: Dataset Ingestion

The system must load the job-posting dataset from CSV files and validate its structure.

### FR-02: Data Preprocessing

The system must:
- Identify and handle missing values.
- Identify duplicate records.
- Clean HTML content.
- Normalize text.
- Handle categorical variables.
- Prepare structured and textual features.

### FR-03: Exploratory Data Analysis

The system must provide:
- Real versus fake posting distribution.
- Missing-value analysis.
- Feature correlation analysis where appropriate.
- Word-frequency analysis.
- Comparison of suspicious posting characteristics.
- Visualizations of important dataset patterns.

### FR-04: Feature Engineering

The system should generate useful features such as:
- Combined job-posting text.
- Description length.
- Company profile availability.
- Suspicious keyword indicators.
- Textual characteristics.
- Encoded categorical attributes.

Feature engineering decisions must be validated against the training data.

### FR-05: Traditional Machine Learning

The system must support experimentation with:

- Logistic Regression.
- Multinomial Naive Bayes.
- Random Forest.
- Support Vector Machine.
- XGBoost.

TF-IDF will be used as an initial text representation technique.

### FR-06: Transformer-Based Classification

The system must support experimentation with Hugging Face Transformers.

Initial model:
- DistilBERT.

Expected capabilities:
- Tokenization.
- Pretrained model loading.
- Fine-tuning on labelled job postings.
- Binary classification.
- Model evaluation.
- Model saving and publishing.

BERT or RoBERTa may be explored as additional experiments if resources permit.

### FR-07: Imbalanced Dataset Handling

The system must investigate methods such as:
- Class weighting.
- Random oversampling.
- SMOTE where appropriate for structured features.
- Classification threshold adjustment.

The system must avoid data leakage during resampling and validation.

### FR-08: Model Evaluation

The system must calculate:

- Accuracy.
- Precision.
- Recall.
- F1-score.
- Confusion matrix.
- Precision-Recall AUC.
- ROC-AUC.

Particular importance will be given to recall for the fraudulent class.

### FR-09: Explainable AI

The system should explain predictions using:
- SHAP for supported model types.
- Important contributing features.
- Suspicious text indicators.
- Model-specific feature importance.

Explanations must distinguish between learned correlations and verified evidence of fraud.

### FR-10: Job Posting Prediction

Users must be able to submit job-posting information through the application.

The system must:
- Validate submitted information.
- Preprocess the input consistently with training.
- Generate a prediction.
- Display the classification result.
- Display an appropriate model score.
- Present supporting indicators where available.

### FR-11: Model Management

The system must save trained models and their preprocessing components.

The selected models may be published to Hugging Face Hub with appropriate documentation.

### FR-12: Application Deployment

The system must provide an accessible web application for demonstrating job-posting classification.

---

## 8. Machine Learning Architecture

The project will implement two independent classification approaches.

### Approach A: Traditional Machine Learning

Pipeline:

1. Dataset preprocessing.
2. Text cleaning.
3. TF-IDF vectorization.
4. Structured feature encoding.
5. Model training.
6. Hyperparameter tuning.
7. Model evaluation.

Candidate algorithms:
- Logistic Regression.
- Naive Bayes.
- Random Forest.
- SVM.
- XGBoost.

### Approach B: Transformer-Based NLP

Pipeline:

1. Job-posting text preparation.
2. Hugging Face tokenizer.
3. Pretrained DistilBERT loading.
4. Fine-tuning.
5. Validation.
6. Threshold selection.
7. Final evaluation.

### Model Comparison

Both approaches must be evaluated on comparable held-out data.

The final model will be selected based on:
- Fraudulent-class recall.
- Precision.
- F1-score.
- Precision-Recall AUC.
- Inference speed.
- Computational requirements.

The system must not select a model based on accuracy alone.

---

## 9. System Architecture

The proposed architecture consists of the following layers:

**1. Data Layer**
- Kaggle dataset.
- Raw data storage.
- Processed data storage.

**2. Data Processing Layer**
- Pandas.
- NumPy.
- NLP preprocessing.
- Feature engineering.

**3. Machine Learning Layer**
- Scikit-learn.
- XGBoost.
- TF-IDF.
- Traditional classifiers.

**4. Deep Learning Layer**
- PyTorch.
- Hugging Face Transformers.
- DistilBERT.

**5. Explainability Layer**
- SHAP.
- Feature importance.
- Prediction explanations.

**6. Application Layer**
- Streamlit.
- Prediction interface.
- Result visualization.

**7. Model Hosting Layer**
- Hugging Face Hub.
- Model artifact storage.
- Model version management.

---

## 10. Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Advanced ML | XGBoost |
| NLP | NLTK, TF-IDF |
| Deep Learning | PyTorch |
| Transformer Models | Hugging Face Transformers |
| Tokenization | Hugging Face Tokenizers |
| Explainable AI | SHAP |
| Web Application | Streamlit |
| Model Hosting | Hugging Face Hub |
| Deployment Option | Streamlit Community Cloud / Hugging Face Spaces |
| Version Control | Git, GitHub |
| Development Environment | Jupyter Notebook, VS Code |

---

## 11. User Interface Requirements

The application should have a professional and easy-to-understand interface.

### Screen 1: Home Dashboard

Display:
- Product name and description.
- Project overview.
- How the system works.
- Start analysis option.

### Screen 2: Job Posting Input

Allow users to enter:
- Job title.
- Company profile.
- Job description.
- Requirements.
- Benefits.
- Employment type.
- Experience requirements.
- Education requirements.
- Industry.
- Other available information.

### Screen 3: Prediction Results

Display:
- Genuine or Potentially Fraudulent classification.
- Model confidence or score.
- Suspicious text indicators.
- Contributing characteristics.
- Explanation of the prediction.

### Screen 4: Model Information

Display:
- Selected model.
- Model evaluation metrics.
- Model comparison.
- Dataset information.
- Limitations.

---

## 12. Non-Functional Requirements

### Performance
- Predictions should be generated within a reasonable response time.
- Model loading should be optimized.
- Large transformer models should not be loaded repeatedly for each request.

### Reliability
- Input validation must be implemented.
- Missing optional information should not crash the application.
- Model and preprocessing versions must remain consistent.

### Usability
- The interface should be simple and responsive.
- Prediction results should be understandable to non-technical users.

### Maintainability
- Code should be modular.
- Data processing, training, prediction and application logic should be separated.
- Dependencies should be documented.

### Reproducibility
- Random seeds should be controlled where appropriate.
- Dataset versions and experiment configurations should be documented.
- Model evaluation should use reproducible splits.

### Security
- User-submitted data should not be unnecessarily stored.
- No credentials or API tokens should be committed to GitHub.
- Input validation and safe text handling must be implemented.

---

## 13. Evaluation and Success Criteria

The project will be considered technically successful when:

1. The dataset is successfully loaded and validated.
2. Data cleaning and EDA are completed.
3. At least two traditional ML models are trained.
4. A transformer-based model is fine-tuned and evaluated, subject to available compute.
5. Both approaches are compared using consistent evaluation methods.
6. The selected model demonstrates measurable fraudulent-class detection performance.
7. Explainability is implemented for the selected model where technically supported.
8. The application accepts job-posting information and returns predictions.
9. The application is deployed successfully.
10. Documentation and reproducible instructions are available in GitHub.

### Important Evaluation Principle

The project must report actual test-set metrics, including false positives and false negatives.

No accuracy, recall or F1-score target will be claimed before experimentation.

The system is a decision-support prototype, not a guaranteed fraud verification service.

---

## 14. Project Development Phases

| Phase | Development Activity | Deliverable |
|---|---|---|
| 1 | Project setup and dataset collection | Dataset and repository |
| 2 | Data cleaning and EDA | Cleaned dataset and EDA notebook |
| 3 | Feature engineering | Feature pipeline |
| 4 | NLP preprocessing | NLP pipeline |
| 5 | Traditional ML | Baseline models |
| 6 | Transformer development | Fine-tuned DistilBERT |
| 7 | Model evaluation | Comparison report |
| 8 | Explainable AI | Explanation module |
| 9 | Application development | Streamlit application |
| 10 | Deployment and documentation | Live demo and GitHub repository |

Each phase must be tested and documented before the project moves to the next major phase.

---

## 15. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Class imbalance | Evaluate class weighting and resampling |
| Missing data | Apply field-specific preprocessing |
| Transformer training cost | Use DistilBERT and suitable compute resources |
| Overfitting | Use validation and regularization |
| Data leakage | Fit preprocessing only on training data |
| False positives | Evaluate precision and tune thresholds |
| False negatives | Monitor fraudulent-class recall |
| Historical dataset limitations | Document dataset age and test on additional data if available |
| Deployment limitations | Optimize model size and inference |

---

## 16. Future Enhancements

Potential future versions may include:

- Live job-posting URL analysis.
- Browser extension for job advertisement analysis.
- Company verification integrations.
- Multilingual job-posting analysis.
- Additional fraud-related datasets.
- More advanced transformer architectures.
- Recruitment platform integration.
- User feedback and model improvement mechanisms.
- Human moderation and review workflows.

These features are not part of the initial MVP.

---

## 17. Final Project Deliverables

The completed project should contain:

1. A structured GitHub repository.
2. Dataset preparation and EDA notebooks.
3. Data preprocessing and feature engineering modules.
4. Traditional ML training pipelines.
5. Fine-tuned Hugging Face model.
6. Model comparison and evaluation report.
7. Explainable AI implementation.
8. Interactive Streamlit application.
9. Deployed application.
10. Project README and technical documentation.

---

## 18. Final Product Definition

FakeGuard AI will be an end-to-end Machine Learning and NLP application that analyses job advertisements and predicts whether they are potentially fraudulent or legitimate.

The project will demonstrate practical capabilities in:

- Data Science.
- Exploratory Data Analysis.
- Data preprocessing.
- Feature engineering.
- Machine Learning.
- Natural Language Processing.
- Transformer-based Deep Learning.
- Imbalanced classification.
- Explainable AI.
- Model deployment.

**Final Goal:** Build a reproducible, explainable and deployable fake job posting detection system that demonstrates practical Data Science and Machine Learning engineering skills.