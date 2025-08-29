# 👥 Employee Turnover Analytics  

## 📌 Project Overview  
This project focuses on predicting **employee turnover** for Portobello Tech, a tech company looking to retain top talent and reduce attrition rates. By analyzing employee data, performing exploratory analysis, clustering, and building predictive models, this project provides actionable insights and retention strategies for HR teams.  

---

## 🧩 Problem Statement  
Portobello Tech periodically evaluates employees based on their projects, working hours, tenure, promotions, and salary. Using historical data, the HR department wants to identify:  
- Patterns in employee satisfaction and evaluation scores  
- Factors contributing to attrition  
- Employee clusters based on performance and satisfaction  
- Predictive models for turnover probability  
- Retention strategies based on risk zones  

The dataset is adapted from Kaggle:  
🔗 [HR Employee Attrition Dataset](https://www.kaggle.com/liujiaqi/hr-comma-sepcsv)  

---

## 📊 Dataset Information  

| Column Name              | Description                                                                 |
|-------------------------|-----------------------------------------------------------------------------|
| `satisfaction_level`    | Employee's satisfaction score at the job                                    |
| `last_evaluation`       | Last evaluation score (0–1)                                                 |
| `number_project`        | Number of projects handled                                                  |
| `average_montly_hours`  | Average monthly hours spent in the office                                   |
| `time_spend_company`    | Years spent in the company                                                  |
| `Work_accident`         | Whether an employee had an accident (0 = No, 1 = Yes)                      |
| `left`                  | Employee status (0 = Stayed, 1 = Left)                                      |
| `promotion_last_5years` | Whether promoted in the last 5 years                                        |
| `Department`            | Department of the employee                                                 |
| `salary`                | Salary level (Low, Medium, High)                                            |

---

## 🛠️ Key Objectives  
1. **Data Quality Checks**: Identify and handle missing values.  
2. **Exploratory Data Analysis (EDA)**:  
   - Correlation heatmap  
   - Distributions of satisfaction, evaluation, and working hours  
   - Project count analysis vs attrition  
3. **Employee Clustering**:  
   - K-means clustering of employees who left based on satisfaction & evaluation  
4. **Class Imbalance Handling**:  
   - Used **SMOTE** to balance the `left` class  
5. **Model Training**:  
   - Logistic Regression  
   - Random Forest  
   - Gradient Boosting  
   - **5-Fold Cross-Validation** for evaluation  
6. **Model Comparison**:  
   - ROC-AUC curves and confusion matrices  
   - Precision-Recall analysis  
7. **Retention Strategy**:  
   - Categorized employees into 4 risk zones (Safe, Low, Medium, High)  
   - Provided HR recommendations  

---

## 🔍 Methodology & Insights  

### 📊 Exploratory Analysis  
- High attrition among employees with **very high or very low evaluation scores**.  
- Overworked employees (high monthly hours) showed higher turnover.  
- Salary level and promotion history were strong retention factors.  

### 🎯 Clustering  
- K-means revealed **three key groups of leavers**:  
  - Low satisfaction & low evaluation  
  - High evaluation but overworked  
  - Moderately satisfied but under-compensated  

### 🤖 Model Performance  
| Model                     | ROC-AUC | Key Insight                                |
|---------------------------|---------|-------------------------------------------|
| Logistic Regression       | XX%     | Baseline performance                      |
| Random Forest Classifier  | XX%     | Better generalization                     |
| Gradient Boosting Classifier | **XX%** | Best model, highest recall for attrition |

*(Replace XX% with your actual metrics)*  

---

## 🧾 Risk Categorization & Retention Plan  
| Risk Zone         | Turnover Probability | Recommendation                                                   |
|-------------------|--------------------|-----------------------------------------------------------------|
| 🟢 Safe Zone      | < 20%              | Continue engagement efforts, low intervention required         |
| 🟡 Low-Risk Zone  | 20%–60%            | Regular check-ins, recognition programs                        |
| 🟠 Medium-Risk    | 60%–90%            | Offer career growth opportunities, workload balance            |
| 🔴 High-Risk      | > 90%              | Immediate intervention: salary review, flexible work policies  |

---

## 💻 Tech Stack  
- **Programming Language**: Python 3.x  
- **Data Processing**: Pandas, NumPy  
- **Visualization**: Matplotlib, Seaborn  
- **Modeling**: Scikit-learn, imbalanced-learn (SMOTE)  
- **Clustering**: KMeans (Scikit-learn)  

---

## 📂 Project Structure
