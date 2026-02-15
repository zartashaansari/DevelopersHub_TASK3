🫀 Heart Disease Prediction – AI/ML Internship Task
📌 Task Objective

Build a machine learning model to predict whether a person is at risk of heart disease based on medical and health-related attributes.

📊 Dataset Used

Heart Disease UCI Dataset
Source: Kaggle
The dataset contains medical attributes such as:

Age

Sex

Chest pain type (cp)

Resting blood pressure (trestbps)

Cholesterol (chol)

Fasting blood sugar (fbs)

Resting ECG results (restecg)

Maximum heart rate achieved (thalach)

Exercise-induced angina (exang)

ST depression (oldpeak)

Slope of ST segment

Number of major vessels (ca)

Thalassemia (thal)

Target (0 = No disease, 1 = Disease)

🧹 Data Preprocessing

Checked for missing values and handled them.

Performed exploratory data analysis (EDA).

Scaled numerical features using StandardScaler.

Split dataset into training and testing sets (80/20 split).

📈 Exploratory Data Analysis (EDA)

Performed:

Histograms to observe feature distributions.

Boxplots to detect outliers.

Correlation heatmap to identify strongly related features.

Count plots to analyze categorical variables vs target.

Key observation:

Chest pain type (cp) showed strong correlation with heart disease.

Maximum heart rate (thalach) and oldpeak were also influential features.

🤖 Models Applied

Logistic Regression (Primary model)

(Optional: Decision Tree if you used it)

📊 Model Evaluation

Metrics used:

Accuracy

Confusion Matrix

ROC Curve

ROC-AUC Score

Classification Report (Precision, Recall, F1-score)

Example Results (replace with your real values):

Accuracy: 85%

ROC-AUC Score: 0.93

The ROC curve indicates strong model performance in distinguishing between patients at risk and not at risk.

🔍 Important Features Affecting Prediction

Based on model coefficients:

Chest pain type (cp)

ST depression (oldpeak)

Number of major vessels (ca)

Maximum heart rate (thalach)

These features had the highest impact on prediction outcomes.

🛠 Skills Demonstrated

Binary classification

Medical dataset interpretation

Model evaluation using ROC-AUC and confusion matrix

Feature importance analysis

Data visualization using seaborn and matplotlib
