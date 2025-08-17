# medical-cost-
Predict medical costs using demographic and lifestyle info.
To build a machine learning model that can predict medical insurance costs (charges) from the given input features.

🧾 Key Insights from EDA

Age: Costs generally increase with age.

BMI: Higher BMI values are associated with higher charges, especially in obese range.

Smoker: This is the most important factor — smokers pay significantly higher charges.

Children: Having dependents has a smaller effect on charges.

Sex: Slight differences but not very significant.

Region: Minor regional variations.

⚙️ Typical ML Workflow

Data Preprocessing

One-Hot Encode categorical variables (sex, smoker, region).

Scale numerical features if needed (age, bmi, children).

Optionally, log-transform charges to reduce skew.

Train-Test Split
Split into training and test sets (e.g., 80/20).

Modeling

Baseline: Linear Regression.

Advanced: Decision Tree, Random Forest, XGBoost.

Evaluation Metrics

Mean Squared Error (MSE).

Mean Absolute Error (MAE).

Root Mean Squared Error (RMSE).

R-squared (R²).

📊 Example Results (Linear Regression)

MSE: ~21,600,000

MAE: ~3,200

RMSE: ~4,600

R²: ~0.88

👉 Interpretation: The model explains ~88% of variance in medical costs. Errors are ~3–4k on average, which is decent given costs range up to ~$60k.

🚀 Applications

Insurance companies can use such models to estimate premiums.

Helps identify risk factors (e.g., smoking, obesity).

Useful as a teaching dataset for regression problems in ML.
