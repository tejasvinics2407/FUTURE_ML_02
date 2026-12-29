# Support Ticket Classification & Prioritization

## Overview
This project uses Natural Language Processing and Machine Learning to automatically classify IT support tickets into categories and assign priority levels.

## Dataset
- 47,837 support tickets
- 2 columns: Document and Topic_group
- 8 ticket categories
  
### Dataset Setup
The datasets are not included in this repository.

Download the following CSV files and place them inside the `data/` folder:
- `all_tickets_processed_improved_v3.csv` — main dataset used for model training.
- `customer_support_tickets.csv` — used for initial data exploration.

Ensure the filenames match exactly before running the notebook.
## Technologies
- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- TF-IDF

## Methodology
1. Data loading and exploration
2. Text cleaning and preprocessing
3. TF-IDF feature extraction
4. 80:20 training and testing split
5. Training Logistic Regression and Multinomial Naive Bayes
6. Model evaluation and comparison
7. Class-weight balancing
8. Rule-based priority assignment

## Model Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 85.81% |
| Multinomial Naive Bayes | 77.01% |
| Balanced Logistic Regression | 85.06% |

Balanced Logistic Regression was selected as the final model because it improved minority-class recall, particularly for Administrative rights.

## Priority Classification
Priority is assigned using keyword-based rules:
- High: Critical or urgent issues.
- Medium: Access, password and technical issues.
- Low: General requests.

Priority is rule-based because the dataset does not contain ground-truth priority labels.

## Business Benefits
- Reduces manual ticket sorting.
- Helps route tickets to appropriate departments.
- Supports faster identification of urgent requests.
- Improves IT support workflow efficiency.

## Limitations
- Priority assignment uses predefined rules rather than a trained ML model.
- Keyword-based rules may not understand every context.
- Performance may vary across ticket categories.

## Conclusion
The project demonstrates how NLP and machine learning can automate IT support ticket categorization. Balanced Logistic Regression achieved 85.06% accuracy while improving recall for underrepresented categories.
