#  Insurance Charges Analysis

##  Project Overview

This project analyzes medical insurance charges to understand the factors that influence cost variations among individuals.

The focus is on data exploration, visualization, and extracting insights from both numerical and categorical features.

---

##  Dataset Information

The dataset includes:

* Numerical features: age, bmi, children, charges
* Categorical features: sex, smoker, region

No missing values were found.

---

##  Exploratory Data Analysis

Analysis steps included:

* Distribution analysis for numerical features
* Count plots for categorical variables
* Boxplots for outlier detection
* Scatter plots for relationship analysis

---

##  Outlier Handling

* Outliers in **charges** were removed using the IQR method
* Data was re-analyzed after cleaning

---

##  Key Insights

* **Smoking** has the strongest impact on insurance charges
* **BMI** moderately increases cost
* **Age** contributes to higher charges
* **Gender** has minimal effect

---

##  Feature Relationships

* Smokers pay significantly higher charges
* Charges increase with BMI
* Charges increase with age

---

##  Correlation Analysis

* Smoking shows the highest correlation with charges
* BMI and Age show moderate correlation
* Gender impact is very low

---

##  Conclusion

This analysis shows that:

* Lifestyle (especially smoking) is the biggest cost driver
* Health indicators like BMI also affect charges
* Demographics like age play a role

---

##  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

##  Future Work

* Build regression models
* Predict insurance costs
* Perform feature engineering
