# Consumer Complaint Text Classification

## Overview
This project performs **text classification** on the Consumer Complaint Database to categorize complaints into four categories:

0. Credit reporting, repair, or other
1. Debt collection
2. Consumer Loan
3. Mortgage

The pipeline includes **data splitting, EDA, text preprocessing, TF-IDF vectorization, Random Forest model training, evaluation, and prediction**.

## Dataset
- Source: [Consumer Complaint Database](https://catalog.data.gov/dataset/consumer-complaint-database)
- Original dataset is large (~6GB ZIP)
- Only complaints from the four categories above are used.
- Preprocessed CSV saved as `preprocessed_complaint.csv`.

## Steps

### 1. Data Splitting
- Large CSV is read in chunks (100,000 rows per chunk)
- Filtered for the four categories
- Saved as smaller CSV files for memory-efficient processing

### 2. Exploratory Data Analysis (EDA)
- Category distribution plotted
- Text length analyzed
- Word clouds generated per category (optional)

### 3. Text Preprocessing
- Lowercasing
- Removing numbers, punctuation, and stopwords
- Lemmatization
- Very short words removed (<=2 letters)
- Empty rows dropped

### 4. TF-IDF Vectorization
- Convert `Clean_Text` column into TF-IDF features
- `max_features=5000` for manageable dimensionality

### 5. Random Forest Model Training
- 100 trees (`n_estimators=100`)
- `class_weight='balanced'` to handle imbalanced classes
- Train/test split: 80% train, 20% test

### 6. Model Evaluation
- Accuracy
- Classification report (precision, recall, F1-score)
- Confusion matrix plotted

### 7. Sample Prediction
- Function to predict category for a new complaint
- Example: "I keep getting calls from debt collectors for a loan I never took."

## Folder Structure
```
Consumer_Complaint_Text_Classification/
│
├─ splits/                 # CSV chunks after splitting
├─ preprocessed_complaint.csv
├─ main_pipeline.py        # Python script for full pipeline
├─ README.md               # This file
└─ requirements.txt        # Required Python packages
```

## Requirements
```text
pandas
numpy
nltk
scikit-learn
matplotlib
seaborn
xgboost
wordcloud (optional)
```

## Usage
1. Install requirements: `pip install -r requirements.txt`
2. Run `main_pipeline.py` to perform the full pipeline
3. For large CSV, consider opening in pandas or splitting for Excel

## Notes
- Excel cannot open CSVs with more than 1,048,576 rows; use pandas for large datasets.
- Random Forest training on 1.3M rows can take 15–45 minutes depending on system specs.
- TF-IDF features can be adjusted (`max_features`) to reduce memory usage.

## Author
Kavyasree Ramayanam

