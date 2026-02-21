# Brazilian E-Commerce EDA, NLP & ML

## Project Overview
This repository contains a fully combined Jupyter notebook for the Brazilian E-Commerce Kaggle challenge. It merges two original notebooks (EDA/NLP/ML and Rating Prediction) into a single, end-to-end workflow covering:
- Exploratory Data Analysis (EDA)
- Natural Language Processing (NLP)
- Sentiment Analysis
- Feature Engineering
- Multiple Machine Learning Models
- Deep Learning (LSTM)

## Detailed Workflow

### 1. Load Data
- Import all CSVs from the Brazilian E-Commerce dataset.

### 2. Data Merging
- Join tables to create a unified DataFrame for analysis.

### 3. Exploratory Data Analysis (EDA)
- Visualize distributions, correlations, and trends.
- Analyze customer, seller, product, and order data.

### 4. NLP & Sentiment Analysis
- Clean review text, tokenize, remove stopwords, translate, and visualize word frequencies.
- Perform sentiment analysis and create wordclouds.

### 5. Feature Engineering
- Create new features (delivery time, price/freight categories, one-hot encoding, etc.).
- Handle imbalanced classes and missing values.

### 6. Modeling
- Build and evaluate:
    - Linear, Ridge, Lasso Regression
    - Logistic Regression
    - XGBoost
    - LSTM Neural Network (for review text)

### 7. Performance Evaluation
- Assess models using metrics (accuracy, RMSE, R2, etc.).
- Visualize results and compare models.

### 8. Results & Insights
- Summarize findings and business implications.

---

## Mermaid Architecture & Workflow Diagrams

### Main Workflow
```mermaid
graph TD
    A[Load Data] --> B[Data Merging]
    B --> C[EDA]
    C --> D[NLP & Sentiment]
    D --> E[Feature Engineering]
    E --> F[Modeling]
    F --> G[Performance Evaluation]
    G --> H[Results & Insights]
    subgraph Modeling
        F1[Linear/Ridge/Lasso]
        F2[Logistic Regression]
        F3[XGBoost]
        F4[LSTM Neural Network]
    end
    F --> F1
    F --> F2
    F --> F3
    F --> F4
```

### Modeling Section
```mermaid
graph LR
    F[Modeling] --> F1[Linear/Ridge/Lasso Regression]
    F --> F2[Logistic Regression]
    F --> F3[XGBoost]
    F --> F4[LSTM Neural Network]
    F1 --> G[Performance Evaluation]
    F2 --> G
    F3 --> G
    F4 --> G
```

---

## How to Use
1. Clone the repo:
   ```
   git clone https://github.com/sanhithaac/Brazilian-E-Commerce-eda-nlp-ml.git
   ```
2. Open the notebook in Jupyter or VS Code.
3. Run cell-by-cell for a full pipeline.
4. Review results and visualizations.

---

## File Structure
- `brazilian-e-commerce-combined.ipynb`: The full, merged notebook.
- `README.md`: Project overview, workflow, diagrams, and instructions.

---

## Contributing
Open an issue or pull request for suggestions or improvements.

---

## License
MIT License

---

## Contact
For questions, open an issue or contact the repo owner via GitHub.
