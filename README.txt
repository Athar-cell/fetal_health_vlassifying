Fetal Health Prediction Using Cardiotocograms (CTG)
📝 Project Overview

Reducing child and maternal mortality is a key global health goal, emphasized in the United Nations' Sustainable Development Goals. By 2030, the UN aims to end preventable deaths of newborns and children under 5 years of age. Maternal mortality, which accounted for 295,000 deaths in 2017, mostly in low-resource settings, is closely linked to fetal health.

Cardiotocograms (CTGs) are a simple and cost-effective tool to assess fetal well-being. CTGs measure fetal heart rate (FHR), fetal movements, and uterine contractions using ultrasound pulses. This information helps healthcare professionals take timely action to prevent fetal and maternal complications.

This project focuses on predicting fetal health status using CTG data with machine learning models.

📊 Dataset

The dataset contains 2,126 records of features extracted from CTG exams. Each record is labeled by three expert obstetricians into one of three classes:

Normal – Healthy fetal condition

Suspect – Possible risk, requires monitoring

Pathological – High risk, immediate action needed

Features include:

Baseline fetal heart rate

Number of accelerations

Fetal movements

Uterine contractions

Short-term and long-term variability

Other CTG-derived indices

Format: CSV

🛠️ Technologies & Libraries

Language: Python

Libraries:

pandas, numpy – Data handling and computation

matplotlib, seaborn – Visualization

scikit-learn – Machine learning models and evaluation

xgboost / lightgbm – Advanced classifiers (optional)

🚀 Machine Learning Models

The following classification models can be applied to predict fetal health:

Logistic Regression

K-Nearest Neighbors (KNN)

Decision Tree

Random Forest


📌 Future Enhancements

Hyperparameter tuning for optimal model performance

Deploy a web-based application for real-time fetal health prediction

Explore deep learning approaches for improved accuracy

⚖️ License

This project is licensed under the MIT License.