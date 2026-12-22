# Online Product Reviews Using Data Mining Techniques

## 📌 Project Overview

This project applies Data Mining and Machine Learning techniques to analyze online product reviews and identify potentially computer-generated reviews.

The project combines text preprocessing, similarity detection, classification models, and dimensionality reduction to explore patterns in original and computer-generated reviews.

The goal is to identify suspicious review patterns and evaluate how effectively different machine learning models can distinguish between original and computer-generated reviews.

## 🎯 Project Objectives

- Understand and explore the product reviews dataset.
- Clean and preprocess review text.
- Detect identical and near-duplicate reviews.
- Apply hashing techniques to identify similar reviews.
- Train and evaluate different classification models.
- Compare the performance of multiple machine learning algorithms.
- Visualize review patterns using dimensionality reduction.
- Provide recommendations based on the analysis.

## 📂 Dataset

The project uses a labeled product reviews dataset containing the following main columns:

| Column | Description |
|---|---|
| `category` | Product category |
| `rating` | Product rating (1–5 stars) |
| `label` | Review class: CG or OR |
| `text_` | Original review text |

**Target Labels:**
- `CG`: Computer-Generated reviews.
- `OR`: Original reviews.

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

### Task 1: Data Understanding & Preprocessing
- Dataset inspection and exploratory data analysis (EDA).
- Missing values and duplicate records analysis.
- Text cleaning and normalization.
- Feature engineering.
- Preparing a shared Train/Test split.

### Task 2: Similarity Detection
- Text Shingling.
- MinHash signatures.
- Locality-Sensitive Hashing (LSH).
- Jaccard Similarity.
- Identification of identical and near-duplicate review groups.

### Task 3: Decision Tree Classification
- TF-IDF text vectorization.
- Decision Tree classification using Gini Index and Entropy.
- Model evaluation and visualization.

### Task 4: Random Forest Classification
- Training a Random Forest classifier.
- Hyperparameter tuning using RandomizedSearchCV.
- Evaluation and comparison with Decision Tree.

### Task 5: Gradient Boosting Classification
- Training a HistGradientBoostingClassifier.
- Hyperparameter optimization.
- Comparing the results with Decision Tree and Random Forest.

### Task 6: Isomap & Final Analysis
- Selecting numerical features.
- Applying log transformation and StandardScaler.
- Reducing the data to two dimensions using Isomap.
- Visualizing class patterns and interpreting the results.
- Providing final findings and recommendations.

## 📊 Model Evaluation

The classification models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

The models use a shared grouped Train/Test split to support a fair comparison and prevent identical normalized review texts from appearing in both sets.

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone <(https://github.com/mohamedghareb393/Fake-Review-Detection-Using-Data-Mining.git)>
   ```

2. Open the project folder:

   ```bash
   cd <REPOSITORY_FOLDER>
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib scikit-learn jupyter
   ```

4. Make sure the dataset CSV file is available in the expected location.

5. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `data_mining updated.ipynb` and run the notebook cells in order, from top to bottom.

## ⚠️ Important Notes

- Similarity between reviews does not necessarily mean that a review is fake. Similar reviews should be flagged for further investigation.
- Isomap is used for visualization and dimensionality reduction, not as a classification model.
- The same Train/Test split is maintained across the classification models.
- Model predictions should be treated as screening results, not definitive proof of review authenticity.

## 👥 Team Members

This project was developed collaboratively by a team of six members, with responsibilities distributed across data preprocessing, similarity detection, classification, and final analysis.

## 📄 Project Type

Academic Data Mining Course Project.
