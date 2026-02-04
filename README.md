

Credit Card Fraud Detection using Machine Learning:

Project Overview:-

Credit card fraud detection is a binary classification problem where the objective is to identify fraudulent transactions while minimizing false alarms on legitimate transactions. One of the main challenges of this problem is severe class imbalance, as fraudulent transactions represent a very small percentage of the overall data. In this project, machine learning models are built and evaluated to effectively detect fraudulent credit card transactions.

Dataset:-

The dataset consists of anonymized credit card transaction records. All input features are numerical, with most features transformed using Principal Component Analysis (PCA) for confidentiality. The target variable indicates whether a transaction is legitimate (0) or fraudulent (1). The dataset is highly imbalanced, with fraud cases accounting for less than 1 percent of the data.

Tools and Technologies:-

Python was used as the programming language. Data manipulation and analysis were performed using NumPy and Pandas. Data visualization was carried out using Matplotlib and Seaborn. Model development, preprocessing, and evaluation were done using scikit-learn.

Methodology:-

The project began with exploratory data analysis to understand class imbalance, transaction behavior over time, and feature relationships. Data preprocessing included splitting the dataset into training and testing sets, scaling features where required, and handling class imbalance using class weights. Evaluation metrics suitable for imbalanced data were selected instead of relying on accuracy alone.

Models Implemented:-

Logistic Regression was used as a baseline model due to its simplicity and interpretability.
Random Forest was used as an advanced model capable of capturing non-linear relationships and automatically handling feature interactions.

Model Evaluation:-

Because accuracy is misleading for imbalanced datasets, the models were evaluated using precision, recall, F1-score, and ROC-AUC.

Logistic Regression Results:-

For the fraud class, Logistic Regression achieved high recall (approximately 0.92) but very low precision (approximately 0.06), resulting in a low F1-score (approximately 0.11). This indicates that while the model detected most fraud cases, it generated a large number of false positives, making it impractical for real-world use.

Random Forest Results:-

The Random Forest model achieved significantly higher precision (approximately 0.96) with strong recall (approximately 0.74), resulting in a high F1-score (approximately 0.84). This demonstrates a better balance between detecting fraudulent transactions and minimizing false alarms.

Conclusion:-

Both models were able to identify fraudulent transactions, but their effectiveness differed significantly. Logistic Regression favored recall at the cost of precision, leading to many false positives. Random Forest provided a much better trade-off between precision and recall, producing more reliable fraud predictions. As a result, Random Forest proved to be more suitable for this highly imbalanced credit card fraud detection problem.

Future Work:-

Future improvements could include hyperparameter tuning, threshold optimization to better control the precision–recall trade-off, the use of advanced ensemble methods such as Gradient Boosting or XGBoost, and applying model explainability techniques to better interpret predictions.

Author
Zeel Rana

