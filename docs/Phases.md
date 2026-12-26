# FakeGuard AI – Development Phases

**Project:** FakeGuard AI – AI-Powered Fake Job Posting Detection System  
**Document:** Development Phases  
**Version:** 1.0  
**Status:** Planned

---

## Phase 1 – Project Foundation & Setup

**Objective:** Establish the project environment and development structure.

Tasks:
- Finalize PRD and project scope.
- Create GitHub repository.
- Establish project folder structure.
- Configure Python virtual environment.
- Install required dependencies.
- Configure Git and `.gitignore`.
- Create project documentation structure.

Deliverables:
- Initialized repository.
- Development environment.
- Initial documentation.

Exit Criteria:
- Project environment works successfully.
- Dependencies are installed.
- Repository structure is established.

## Phase 2 – Dataset Collection & Understanding

**Objective:** Collect and understand the dataset before processing.

Tasks:
- Download Real / Fake Job Posting Prediction dataset from Kaggle.
- Inspect all 18,000 approximately available records.
- Understand dataset columns and data types.
- Identify target variable `fraudulent`.
- Analyse class distribution.
- Identify missing values.
- Document dataset limitations.

Deliverables:
- Original dataset.
- Dataset understanding notebook.
- Dataset analysis report.

Exit Criteria:
- Dataset loads successfully.
- All important columns are understood.
- Target variable is verified.
- Dataset limitations are documented.

## Phase 3 – Data Cleaning & Preprocessing

**Objective:** Prepare reliable data for machine learning.

Tasks:
- Identify duplicate records.
- Handle missing values.
- Clean HTML tags.
- Remove unwanted characters.
- Normalize textual data.
- Handle categorical variables.
- Prepare training and testing datasets.
- Prevent data leakage.

Deliverables:
- Cleaned dataset.
- Reusable preprocessing pipeline.
- Data quality report.

Exit Criteria:
- Preprocessing executes successfully.
- Missing-value handling is documented.
- Data splits are reproducible.

## Phase 4 – Exploratory Data Analysis (EDA)

**Objective:** Discover patterns and differences between legitimate and fraudulent job advertisements.

Tasks:
- Analyse class distribution.
- Visualize missing values.
- Analyse job titles.
- Analyse company profiles.
- Explore salary information.
- Analyse employment types.
- Explore suspicious keywords.
- Perform text-frequency analysis.
- Identify potential fraud indicators.

Deliverables:
- EDA notebook.
- Visualization collection.
- EDA findings report.

Exit Criteria:
- Important dataset patterns are documented.
- Visualizations are generated.
- Findings are supported by actual dataset analysis.

## Phase 5 – Feature Engineering

**Objective:** Convert raw job-posting information into useful machine learning features.

Tasks:
- Combine relevant textual columns.
- Generate text-length features.
- Create keyword-based indicators.
- Encode categorical features.
- Implement TF-IDF vectorization.
- Investigate feature selection.
- Build reusable feature transformation pipelines.

Deliverables:
- Feature engineering module.
- Processed feature datasets.
- Feature documentation.

Exit Criteria:
- Features are generated consistently.
- Training and inference transformations match.
- No target leakage is introduced.

## Phase 6 – Traditional Machine Learning

**Objective:** Develop baseline and advanced traditional ML classifiers.

Tasks:
- Implement Logistic Regression.
- Implement Multinomial Naive Bayes.
- Implement Random Forest.
- Implement Support Vector Machine.
- Implement XGBoost.
- Train candidate models.
- Perform hyperparameter tuning.
- Save trained models.

Deliverables:
- Trained ML models.
- Training pipeline.
- Initial model comparison.

Exit Criteria:
- At least two candidate models are trained.
- Predictions are generated successfully.
- Initial evaluation results are documented.

## Phase 7 – Hugging Face & Transformer Development

**Objective:** Implement advanced NLP classification using pretrained Transformer models.

Tasks:
- Understand transformer architecture.
- Set up PyTorch.
- Set up Hugging Face Transformers.
- Implement tokenization.
- Load pretrained DistilBERT.
- Prepare labelled training data.
- Fine-tune DistilBERT.
- Evaluate the fine-tuned model.
- Save model and tokenizer.
- Publish model to Hugging Face Hub where appropriate.

Deliverables:
- Transformer training pipeline.
- Fine-tuned DistilBERT model.
- Transformer evaluation report.

Exit Criteria:
- Model training completes successfully.
- Predictions work on unseen validation/test examples.
- Model artifacts are saved.
- Compute limitations are documented.

## Phase 8 – Model Evaluation & Optimization

**Objective:** Compare candidate models and select the final classification approach.

Tasks:
- Calculate accuracy.
- Calculate precision.
- Calculate recall.
- Calculate F1-score.
- Generate confusion matrices.
- Calculate ROC-AUC.
- Calculate Precision-Recall AUC.
- Evaluate class imbalance handling.
- Tune classification thresholds.
- Compare traditional ML and transformer approaches.
- Evaluate inference performance.
- Select the final model.

Deliverables:
- Model comparison report.
- Evaluation visualizations.
- Selected model.
- Final model configuration.

Exit Criteria:
- Models are evaluated using consistent test data.
- Fraudulent-class recall is analysed.
- False positives and false negatives are documented.
- Final model selection is justified.

## Phase 9 – Explainable AI

**Objective:** Make model predictions easier to understand.

Tasks:
- Investigate SHAP integration.
- Implement feature importance analysis.
- Identify important contributing features.
- Analyse suspicious text indicators.
- Develop prediction explanation functionality.
- Prepare explanations for application integration.

Deliverables:
- Explainability module.
- Feature importance visualizations.
- Prediction explanation functionality.

Exit Criteria:
- Explanations are generated for supported models.
- Explanation limitations are documented.
- Correlations are not presented as verified proof of fraud.

## Phase 10 – Backend & Application Development

**Objective:** Develop the application logic and integrate the selected ML models.

Tasks:
- Implement prediction service.
- Integrate preprocessing pipeline.
- Integrate trained models.
- Implement input validation.
- Implement classification functionality.
- Implement model score generation.
- Integrate explanation functionality.
- Handle invalid and incomplete inputs.
- Optimize model loading and inference.

Deliverables:
- Application prediction module.
- Integrated ML pipeline.
- Working application logic.

Exit Criteria:
- Valid job postings can be analysed.
- Predictions are returned successfully.
- Input errors are handled.
- Model inference works consistently.

## Phase 11 – UI/UX & Deployment

**Objective:** Build and deploy the user-facing application.

Tasks:

### UI/UX
- Design application layout.
- Develop home dashboard.
- Create job-posting input interface.
- Develop prediction result screen.
- Display model scores.
- Display suspicious indicators.
- Integrate prediction explanations.
- Develop model information section.

### Deployment
- Integrate Streamlit.
- Configure Hugging Face model access.
- Configure environment variables and secrets.
- Deploy using Streamlit Community Cloud or Hugging Face Spaces.
- Test deployed functionality.
- Document deployment instructions.

Deliverables:
- Complete user interface.
- Deployed application.
- Deployment documentation.

Exit Criteria:
- Application works in the deployment environment.
- Users can submit job-posting information.
- Results display correctly.
- Model integration is functional.

## Phase 12 – Testing, Documentation & Finalization

**Objective:** Verify the complete system and prepare it for portfolio presentation.

Tasks:
- Test data preprocessing.
- Test model inference.
- Test application functionality.
- Test incomplete and invalid inputs.
- Verify evaluation results.
- Test deployment.
- Finalize README.
- Document system architecture.
- Document dataset and model information.
- Add project screenshots.
- Document limitations.
- Prepare demonstration.
- Finalize resume project description.

Deliverables:
- Tested application.
- Complete GitHub repository.
- Technical documentation.
- Project demonstration.
- Resume-ready project.

Exit Criteria:
- Critical functionality is verified.
- Evaluation results are reproducible.
- Documentation is complete.
- Application is accessible and demonstrable.

---

## Development Rules

1. Complete the current phase's exit criteria before starting the next phase.
2. Do not modify evaluation results to make a model appear better.
3. Prevent data leakage across training, validation and test datasets.
4. Keep training, preprocessing and inference pipelines consistent.
5. Record actual test results.
6. Maintain modular and reusable code.
7. Commit meaningful changes to GitHub.
8. Document important technical decisions.
9. Do not introduce future enhancements into the initial MVP without updating the scope.
10. Keep the application focused on identifying potentially fraudulent job postings, not guaranteeing fraud verification.

---

## Final Project Deliverables

| Deliverable | Expected |
|---|---|
| GitHub repository | Yes |
| Dataset analysis | Yes |
| Data preprocessing | Yes |
| EDA notebook | Yes |
| Feature engineering | Yes |
| Traditional ML models | Yes |
| Hugging Face transformer model | Yes |
| Model evaluation report | Yes |
| Explainable AI | Yes |
| Prediction application | Yes |
| Deployment | Yes |
| Technical documentation | Yes |

**Final Goal:** Deliver a reproducible, explainable and deployable AI-powered fake job posting detection system demonstrating practical Data Science, Machine Learning, NLP and Deep Learning skills.