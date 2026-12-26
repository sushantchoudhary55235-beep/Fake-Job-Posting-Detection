# FakeGuard AI – System Architecture

**Project:** FakeGuard AI – AI-Powered Fake Job Posting Detection System  
**Document:** System Architecture  
**Version:** 1.0  
**Status:** Proposed  
**Architecture Style:** Modular, Layered ML Application

---

# 1. Architecture Overview

## 1.1 Purpose

This document defines the technical architecture of FakeGuard AI.

The architecture describes how the dataset, preprocessing components, machine learning models, transformer-based NLP system, explainability module and user-facing application will interact.

The system will follow a modular architecture that separates data processing, model training, prediction, explainability and application presentation.

## 1.2 Architecture Goals

The architecture must:

1. Support traditional machine learning and transformer-based classification.
2. Maintain reusable preprocessing pipelines.
3. Separate model training from application inference.
4. Support model comparison and replacement.
5. Prevent data leakage.
6. Provide explainable predictions.
7. Support local development and cloud deployment.
8. Keep the application maintainable and reproducible.

## 1.3 High-Level Architecture

The system consists of seven major layers:

1. Data Layer.
2. Data Processing Layer.
3. Feature Engineering Layer.
4. Machine Learning Layer.
5. Explainability Layer.
6. Application Layer.
7. Deployment and Model Management Layer.

---

# 2. Technology Architecture

| Layer | Technologies |
|---|---|
| Programming | Python |
| Data Handling | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Data Preprocessing | Scikit-learn |
| NLP | NLTK, TF-IDF |
| Traditional ML | Scikit-learn, XGBoost |
| Deep Learning | PyTorch |
| Transformers | Hugging Face Transformers |
| Tokenization | Hugging Face Tokenizers |
| Explainability | SHAP |
| Application | Streamlit |
| Model Hosting | Hugging Face Hub |
| Version Control | Git, GitHub |
| Development | Jupyter Notebook, VS Code |

---

# 3. High-Level System Architecture Diagram

```mermaid
flowchart TD
    A["Kaggle Job Posting Dataset"]

    subgraph DATA["Data Layer"]
        B["Raw Dataset"]
        C["Processed Dataset"]
    end

    subgraph PROCESSING["Data Processing Layer"]
        D["Data Cleaning"]
        E["Text Preprocessing"]
        F["Missing Value Handling"]
    end

    subgraph FEATURES["Feature Engineering Layer"]
        G["TF-IDF Vectorization"]
        H["Structured Feature Encoding"]
        I["Feature Combination"]
    end

    subgraph MODELS["Model Development Layer"]
        J["Traditional ML Models"]
        K["Hugging Face DistilBERT"]
        L["Model Evaluation"]
        M["Final Model Selection"]
    end

    subgraph EXPLAIN["Explainability Layer"]
        N["SHAP / Feature Importance"]
        O["Prediction Explanations"]
    end

    subgraph APP["Application Layer"]
        P["Streamlit Interface"]
        Q["Input Validation"]
        R["Prediction Service"]
        S["Result Dashboard"]
    end

    T["Hugging Face Hub"]
    U["Deployed Application"]

    A --> B
    B --> D
    D --> E
    D --> F
    E --> G
    F --> H
    G --> I
    H --> I
    I --> J
    E --> K
    J --> L
    K --> L
    L --> M
    M --> N
    N --> O
    M --> R
    T --> R
    P --> Q
    Q --> R
    R --> O
    O --> S
    P --> S
    S --> U
```

---

# 4. Data Layer

## 4.1 Dataset Source

The primary dataset will be the Real / Fake Job Posting Prediction dataset from Kaggle.

Source:

https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction

## 4.2 Dataset Characteristics

Expected dataset information:

| Attribute | Value |
|---|---:|
| Total records | 17,880 |
| Genuine postings | 17,014 |
| Fraudulent postings | 866 |
| Features | 18 |
| Target column | fraudulent |

The dataset contains structured and unstructured information.

## 4.3 Data Storage

The project will maintain separate directories for:

- Raw datasets.
- Cleaned datasets.
- Processed datasets.
- Model artifacts.
- Experiment outputs.

Raw datasets must remain unchanged.

---

# 5. Data Processing Layer

## 5.1 Responsibilities

This layer converts raw job-posting data into usable input for machine learning.

Responsibilities:

- Dataset validation.
- Missing value analysis.
- Duplicate identification.
- HTML cleaning.
- Text normalization.
- Categorical preprocessing.
- Data splitting.
- Reproducible preprocessing.

## 5.2 Processing Pipeline

```mermaid
flowchart TD
    A["Raw CSV"]
    B["Validate Dataset"]
    C["Handle Missing Values"]
    D["Identify Duplicates"]
    E["Clean HTML and Text"]
    F["Normalize Text"]
    G["Prepare Structured Columns"]
    H["Train / Validation / Test Split"]
    I["Processed Training Data"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

## 5.3 Important Design Rules

- Preserve the original dataset.
- Document missing-value strategies.
- Fit learned transformations only on training data.
- Apply identical transformations during inference.
- Avoid removing useful fraud-related information during cleaning.

---

# 6. Feature Engineering Layer

## 6.1 Responsibilities

The feature engineering layer generates numerical representations of job-posting information.

Two major feature categories will be used.

### A. Textual Features

Relevant columns:

- title
- company_profile
- description
- requirements
- benefits

Techniques:

- Text normalization.
- TF-IDF vectorization.
- Optional word and character n-grams.
- Text-length features.
- Keyword-based indicators.

### B. Structured Features

Relevant columns:

- employment_type
- required_experience
- required_education
- industry
- function
- location
- salary_range
- telecommuting
- has_company_logo
- has_questions

Techniques:

- One-hot encoding.
- Missing-value indicators.
- Numerical feature extraction.
- Categorical feature transformation.

## 6.2 Feature Combination

Traditional ML models may use a combined feature matrix containing:

1. TF-IDF textual features.
2. Encoded categorical features.
3. Numerical features.
4. Engineered indicators.

The transformations must be fitted on training data and reused for validation, testing and inference.

---

# 7. Machine Learning Layer

The project will implement two independent classification pipelines.

## 7.1 Traditional Machine Learning Pipeline

### Candidate Models

- Logistic Regression.
- Multinomial Naive Bayes.
- Random Forest.
- Support Vector Machine.
- XGBoost.

### Pipeline

```mermaid
flowchart TD
    A["Processed Job Posting"]
    B["TF-IDF Vectorization"]
    C["Structured Feature Encoding"]
    D["Feature Combination"]
    E["Classification Model"]
    F["Prediction"]
    G["Evaluation"]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E --> F --> G
```

### Model Objectives

- Establish baseline performance.
- Compare classification algorithms.
- Investigate class weighting.
- Optimize hyperparameters.
- Improve fraudulent-class recall.

## 7.2 Transformer-Based NLP Pipeline

### Selected Initial Model

DistilBERT.

### Technology

- PyTorch.
- Hugging Face Transformers.
- Hugging Face Tokenizers.
- Hugging Face Datasets.

### Pipeline

```mermaid
flowchart TD
    A["Job Posting Text"]
    B["Text Preparation"]
    C["DistilBERT Tokenizer"]
    D["Token IDs and Attention Masks"]
    E["Pretrained DistilBERT"]
    F["Fine-Tuning"]
    G["Binary Classification"]
    H["Evaluation"]
    I["Saved Model"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

### Responsibilities

- Load pretrained DistilBERT.
- Tokenize job-posting text.
- Prepare labelled training data.
- Fine-tune the classification head and model.
- Monitor training and validation.
- Evaluate performance.
- Save model weights and tokenizer.
- Publish model artifacts to Hugging Face Hub where appropriate.

### Model Input

The initial transformer approach will use a combined textual representation of relevant job-posting fields.

Text length and truncation strategy will be selected based on model limits and experimentation.

## 7.3 Model Evaluation

Both model pipelines must use consistent dataset splits.

Evaluation metrics:

- Accuracy.
- Precision.
- Recall.
- F1-score.
- Confusion matrix.
- ROC-AUC.
- Precision-Recall AUC.

Fraudulent-class recall and precision will be especially important.

Model selection will also consider inference speed and resource requirements.

---

# 8. Model Management Layer

## 8.1 Responsibilities

This layer manages trained models and their associated artifacts.

It includes:

- Trained model files.
- Preprocessing pipelines.
- Tokenizers.
- Model configurations.
- Evaluation results.
- Model versions.

## 8.2 Model Storage

Traditional ML artifacts will be saved using Joblib where appropriate.

Transformer artifacts will include:

- Model weights.
- Tokenizer files.
- Model configuration.
- Label mapping.

## 8.3 Hugging Face Hub Integration

The Hugging Face Hub will be used to:

- Publish the fine-tuned DistilBERT model.
- Maintain model documentation.
- Version model artifacts.
- Load the selected transformer model during deployment.

Model repositories must not contain private credentials or sensitive data.

---

# 9. Explainability Layer

## 9.1 Purpose

The explainability layer helps users understand which features or text characteristics contributed to a prediction.

## 9.2 Technologies

- SHAP.
- Feature importance.
- Model-specific explanation techniques.

## 9.3 Responsibilities

- Analyse important input features.
- Generate feature contribution information.
- Identify relevant suspicious text patterns.
- Present understandable explanations.
- Support model debugging.

## 9.4 Explanation Flow

```mermaid
flowchart TD
    A["Model Prediction"]
    B["Explanation Module"]
    C["Feature Contributions"]
    D["Important Text Indicators"]
    E["Explanation Summary"]
    F["Application Result"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> E
    E --> F
```

Explanations must not be treated as proof that a job posting is fraudulent.

---

# 10. Application Layer

## 10.1 Technology

Streamlit.

## 10.2 Main Components

### A. Home Dashboard

Displays:

- Product introduction.
- Project overview.
- Detection capabilities.
- Instructions for use.

### B. Job Posting Input

Accepts:

- Job title.
- Company profile.
- Description.
- Requirements.
- Benefits.
- Employment type.
- Experience.
- Education.
- Industry.
- Other supported fields.

### C. Prediction Service

Responsibilities:

- Validate input.
- Apply the correct preprocessing pipeline.
- Load the selected model.
- Generate classification.
- Calculate the model score.
- Request explanation information.

### D. Result Dashboard

Displays:

- Genuine or Potentially Fraudulent result.
- Model score.
- Suspicious indicators.
- Explanation summary.
- Model information.

## 10.3 Application Flow

```mermaid
flowchart TD
    A["User Opens Application"]
    B["Enter Job Posting"]
    C["Input Validation"]
    D{"Valid Input?"}
    E["Display Validation Error"]
    F["Preprocess Input"]
    G["Load Selected Model"]
    H["Generate Prediction"]
    I["Generate Explanation"]
    J["Display Results"]

    A --> B --> C --> D
    D -- No --> E
    D -- Yes --> F --> G --> H --> I --> J
```

---

# 11. Deployment Architecture

## 11.1 Deployment Options

The application may be deployed using:

- Streamlit Community Cloud.
- Hugging Face Spaces.

## 11.2 Deployment Components

| Component | Responsibility |
|---|---|
| GitHub | Source code and version control |
| Streamlit / Gradio | Application interface |
| Hugging Face Hub | Transformer model hosting |
| Model artifacts | Traditional ML model storage |
| Deployment environment | Application execution |

## 11.3 Deployment Flow

```mermaid
flowchart TD
    A["GitHub Repository"]
    B["Deployment Platform"]
    C["Application Startup"]
    D["Load Model Artifacts"]
    E["Load Preprocessing Components"]
    F["Accept User Input"]
    G["Generate Prediction"]
    H["Display Result"]

    A --> B --> C
    C --> D
    C --> E
    D --> G
    E --> G
    F --> G --> H
```

## 11.4 Deployment Considerations

- Store credentials using platform secrets.
- Avoid committing model tokens.
- Optimize transformer loading.
- Consider CPU and memory limitations.
- Handle missing model artifacts.
- Test the deployed application independently.

---

# 12. Proposed Project Directory Structure

```text
FakeGuard-AI/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
│
├── notebooks/
│   ├── 01_dataset_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_traditional_ml.ipynb
│   ├── 06_transformer_training.ipynb
│   └── 07_model_evaluation.ipynb
│
├── src/
│   ├── data/
│   │   ├── loader.py
│   │   └── preprocessing.py
│   │
│   ├── features/
│   │   └── feature_engineering.py
│   │
│   ├── models/
│   │   ├── train.py
│   │   ├── train_transformer.py
│   │   ├── evaluate.py
│   │   └── predict.py
│   │
│   └── explainability/
│       └── explanations.py
│
├── models/
│   ├── traditional/
│   └── transformer/
│
├── app/
│   ├── streamlit_app.py
│   └── components/
│
├── reports/
│   ├── figures/
│   └── evaluation/
│
├── tests/
│
├── docs/
│   ├── prd.md
│   ├── phases.md
│   └── system-architecture.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

This is the proposed structure. Individual modules and files will be introduced as their corresponding development phases begin.

---

# 13. Data Flow

The complete system follows two connected workflows.

## 13.1 Model Development Workflow

1. Collect dataset.
2. Validate and clean data.
3. Perform EDA.
4. Engineer features.
5. Split data.
6. Train traditional ML models.
7. Fine-tune DistilBERT.
8. Evaluate all candidates.
9. Select the final model.
10. Save model artifacts.

## 13.2 Prediction Workflow

1. User submits job-posting information.
2. Application validates the input.
3. Preprocessing is applied.
4. Selected model generates a prediction.
5. Explanation module generates supporting information.
6. Application displays the result.

---

# 14. Security and Reliability

The system must follow these principles:

- Validate all user inputs.
- Avoid unnecessary storage of submitted job information.
- Protect API tokens and credentials.
- Keep dependencies documented.
- Handle missing and incomplete fields.
- Use consistent model and preprocessing versions.
- Avoid executing user-submitted text as code.
- Document limitations and possible prediction errors.

---

# 15. Architecture Decisions

| ID | Decision | Rationale |
|---|---|---|
| ADR-01 | Python as primary language | Supports the complete ML ecosystem |
| ADR-02 | Modular architecture | Separates responsibilities |
| ADR-03 | Scikit-learn for traditional ML | Supports baseline and advanced classifiers |
| ADR-04 | DistilBERT for transformer experiments | Provides a smaller pretrained transformer |
| ADR-05 | PyTorch for deep learning | Supports transformer fine-tuning |
| ADR-06 | Hugging Face Hub for model hosting | Simplifies model publishing and reuse |
| ADR-07 | Streamlit for application | Enables rapid ML application development |
| ADR-08 | SHAP for explainability experiments | Supports feature contribution analysis |
| ADR-09 | Separate training and inference | Improves reproducibility and deployment |
| ADR-10 | Shared evaluation protocol | Enables fair model comparison |

---

# 16. Architecture Constraints

1. The initial project uses a static labelled Kaggle dataset.
2. Live recruitment website integration is not part of the MVP.
3. Transformer training depends on available computational resources.
4. Model performance is not guaranteed before experimentation.
5. SHAP compatibility depends on the selected model and feature representation.
6. The deployed application must use the exact preprocessing configuration associated with the selected model.
7. The architecture may be revised when actual implementation constraints are discovered.

---

# 17. Final Architecture Objective

FakeGuard AI will follow a modular end-to-end machine learning architecture that combines traditional ML, transformer-based NLP, explainable AI and interactive application development.

The final system should provide:

- Reliable job-posting preprocessing.
- Multiple classification approaches.
- Reproducible model evaluation.
- Explainable prediction results.
- Interactive job-posting analysis.
- Deployable model artifacts.
- Maintainable source code and documentation.

**Architecture Status:** Proposed. Implementation and validation will occur progressively across the 12 development phases.