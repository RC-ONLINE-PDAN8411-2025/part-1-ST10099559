\# 🏥 Medical Aid Linear Regression Model





\## 📌 Overview



The \*\*Medical Aid Linear Regression Model\*\* is a machine learning project designed to predict medical insurance costs based on individual demographic and lifestyle factors.



This model enables medical aid schemes to implement \*\*risk-based pricing strategies\*\* by identifying the key drivers of healthcare costs.





\## 🎯 Objectives



\* 🔍 Predict medical insurance charges (`charges`)

\* 📊 Analyze factors affecting healthcare costs

\* 💡 Support data-driven decision-making

\* 🧠 Demonstrate an end-to-end ML workflow





\## 📊 Dataset



\* 📁 Source: Kaggle Insurance Dataset

\* 📈 Records: 1,338

\* 🧾 Features:



&nbsp; \* `age`

&nbsp; \* `sex`

&nbsp; \* `bmi`

&nbsp; \* `children`

&nbsp; \* `smoker`

&nbsp; \* `region`

&nbsp; \* `charges` (target)





\## ⚙️ Tech Stack



\* \*\*Python 3.14\*\*

\* \*\*PyCharm 2026.1\*\*

\* Libraries:



&nbsp; \* `pandas`

&nbsp; \* `numpy`

&nbsp; \* `matplotlib`

&nbsp; \* `seaborn`

&nbsp; \* `scikit-learn`

&nbsp; \* `statsmodels`





\## 🔍 Workflow





\### 🧹 1. Data Cleaning \& Preprocessing



\* ✅ No missing values

\* 🔄 One-hot encoding for categorical variables

\* ✔️ Data validation and formatting





\### 📊 2. Exploratory Data Analysis (EDA)



\* 📈 Distribution of charges (right-skewed)

\* 🔥 Smoking identified as major cost driver

\* ⚖️ Correlation analysis (age, BMI, charges)

\* 📦 Boxplots for categorical comparisons





\### 🎯 3. Feature Selection



\* Based on:



&nbsp; \* Correlation matrix

&nbsp; \* Domain knowledge

&nbsp; \* Statistical significance (optional)





\### 🤖 4. Model Training



\* Algorithm: \*\*Linear Regression\*\*

\* Split: \*\*80% Training / 20% Testing\*\*

\* Library: `scikit-learn`





\### 📈 5. Model Evaluation



| Metric   | Purpose                |

| -------- | ---------------------- |

| MAE      | Average error          |

| MSE      | Penalizes large errors |

| R² Score | Model accuracy         |





\## 📌 Key Insights



\* 🚬 Smoking has the \*\*largest impact\*\* on medical costs

\* 📅 Age is strongly correlated with charges

\* ⚖️ Higher BMI → higher costs

\* 🌍 Region has minimal influence







\## 📁 Project Structure



```

Medical-Aid-Model/

│

├── medical\_aid\_model.py       # Main ML script

├── export\_report.py           # Generates Word report

├── insurance.csv              # Dataset

├── Medical-Aid-Model-Report.docx

├── README.md

└── requirements.txt

```





\## 📊 Example Visualizations



\* Distribution Plot of Charges

\* Correlation Heatmap

\* Smoker vs Charges Boxplot





\## 🔮 Future Improvements



\* 🌍 Use South African-specific dataset

\* 🌲 Try advanced models (Random Forest, XGBoost)

\* 🔁 Cross-validation

\* 🌐 Deploy as a web app (Flask/Streamlit)





\## 📌 Conclusion



This project demonstrates how machine learning can be applied to healthcare pricing. The Linear Regression model provides a solid baseline for predicting insurance costs and identifying high-risk individuals.





