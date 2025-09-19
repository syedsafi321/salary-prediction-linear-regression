# Salary Prediction with Linear Regression

## 📌 Overview
This project demonstrates how to use **Linear Regression** (a supervised machine learning algorithm) to predict salaries based on years of experience.  
The dataset used here is **synthetic**, generated with NumPy to simulate a realistic salary distribution with added noise.

This project is perfect for:
- Beginners learning **machine learning fundamentals**.
- Showcasing regression modeling, evaluation, and visualization.
- Building a portfolio piece for Data Science / ML roles.

---

## 🚀 Project Workflow
1. **Data Generation**  
   - Used `NumPy` to generate synthetic data (Years of Experience vs. Salary).  
   - Added Gaussian noise to simulate real-world variations.

2. **Exploratory Data Analysis (EDA)**  
   - Visualized data using `Matplotlib` and `Seaborn`.  
   - Scatter plot + regression line to observe linear relationship.

3. **Data Preparation**  
   - Separated features (`X = YearsExperience`) and target (`y = Salary`).  
   - Split dataset into **Training (80%)** and **Testing (20%)** sets.

4. **Model Training**  
   - Trained a **Linear Regression model** using `scikit-learn`.  
   - Learned slope (coefficient) and intercept (base salary).

5. **Model Evaluation**  
   - Metrics used:  
     - **R² Score** (goodness of fit)  
     - **Mean Absolute Error (MAE)**  
     - **Mean Squared Error (MSE)**  
   - Compared performance on Training vs Testing data.

6. **Visualization**  
   - Scatter plot of actual salaries.  
   - Regression line plotted with learned slope & intercept.  

---

## 📊 Results
- **Coefficient (Slope):** ~ Increase in salary per year of experience.  
- **Intercept:** Base salary at 0 years.  
- **Model Performance:**  
  - R² Score: ~ (depends on your run, usually > 0.9 since data is linear)  
  - MAE & MSE: Low, indicating strong predictive performance.  

---

## 🛠️ Tools & Libraries
- Python 🐍
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 📂 Files in Repository
- `notebook.ipynb` → Jupyter Notebook with code & explanations.  
- `README.md` → Project documentation.  
- `requirements.txt` → Dependencies (for reproducibility).  

---

## 🔮 Future Improvements
- Add **Polynomial Regression** to check for non-linearity.  
- Compare with **Decision Trees** or **Random Forest Regressors**.  
- Deploy model as a simple **Flask API** or **Streamlit app**.

---

## 🤝 Connect
If you liked this project, let’s connect on [LinkedIn](your-linkedin-link).
