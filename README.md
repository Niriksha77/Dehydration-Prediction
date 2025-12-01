### Predictive Modeling for Dehydration Prediction using Machine Learning

A Final Year Major Project

📌 Project Summary

This project develops a machine-learning model to classify whether an individual is hydrated or dehydrated using a combination of biometric readings and environmental factors.
The model is built using a Support Vector Machine (SVM) optimized through GridSearchCV, ensuring high reliability and strong predictive performance.

The dataset used originates from a public Kaggle resource.

📂 Dataset Link:
https://www.kaggle.com/datasets/shivansamala/skin-hydration-detection-dataset

(The dataset contains measurable parameters related to hydration, but the project focuses on general dehydration prediction.)

🎯 Objective
To design an accurate, deployable dehydration prediction system that can assist in:
Health monitoring
Wellness applications
Wearable devices
Data-driven hydration assessment
The model categorizes data into:
0 → Dehydrated 🔥
1 → Hydrated 💧

📊 Dataset Overview
The dataset consists of physiological and environmental parameters commonly associated with hydration levels.
Input Features
Electrical Capacitance
Impedance
Body/Skin Temperature
Conductance
Reflectance
Color Metrics
TEWL
Ambient Humidity
Ambient Temperature
Time of Day
Target
Target → Indicates hydration state (0/1)
Before training, the dataset was balanced to ensure fair learning across both classes.

🧠 Methodology
1. Data Preparation
Loaded the dataset
Checked class distribution
Applied an 80/20 train-test split (stratified)
Standardized numerical features with StandardScaler

2. Model Development
A Support Vector Machine classifier was chosen due to its:
High performance on structured tabular data
Ability to handle non-linear boundaries
Strong performance on smaller and medium-sized datasets

3. Hyperparameter Optimization
Used GridSearchCV with 10-fold Stratified K-Fold to tune:
Parameter	Value Range
C	50 to 300
gamma	0.001 to 0.1
kernel	rbf
class_weight	None, balanced
Cross-validation helped identify the most optimal combination.

4. Evaluation Metrics
The model was assessed using:
Accuracy (Train / Validation / Test)
Confusion Matrix
Cohen’s Kappa
Matthews Correlation Coefficient (MCC)
F2 score
Log Loss
G-Mean
These metrics provide a complete view of performance beyond accuracy.

🏆 Result Summary
The script generates:
Best hyperparameters found
Model accuracy at all stages
Stability metrics (Kappa, MCC, G-Mean)
Prediction distribution
Confusion matrix heatmap
Optimized model and scaler are saved as:
svm_hydration_model.pkl
scaler.pkl

🔍 Real-Time Prediction
The final script includes sample prediction blocks.
Any new data can be passed through the scaler + model to instantly determine the hydration state.
Example output:
Hydrated 💧
Dehydrated 🔥

📂 Project Structure
│── balanced_dataset.csv
│── dehydration_prediction.py
│── svm_hydration_model.pkl
│── scaler.pkl
│── README.md
└── visuals/

🛠️ Tech Stack
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
Joblib

💡 Applications
Health monitoring apps
Fitness and sports analytics
Smart wearable devices
Environmental health research
Human performance tracking

🎓 Academic Relevance
This project was completed as a Major / Final Year Project, demonstrating:
End-to-end ML workflow
Data preprocessing & balancing
Cross-validation & hyperparameter tuning
Comprehensive model evaluation
Practical prediction pipeline for real-world use

🤝 Contributions
Future improvements may include:
Using ensemble models
Adding SHAP for feature interpretation
Deploying via Flask / FastAPI
Developing a mobile or web interface
Contributions are welcome.

📜 License

This project is open-source under the MIT License.
If you want:
✔️ A shorter version for your GitHub description
✔️ Badges (accuracy, python, license)
✔️ A custom banner for your repo
✔️ A project abstract for your college submission

Just ask!
