**Drivers of Global Development: A Statistical Regression Analysis**

**Objective** The objective of this analysis was to identify the primary drivers of the Human Development Index (HDI) across 25 diverse nations. Using Multiple Linear Regression, we modeled the relationship between HDI and four key indicators: Economic Wealth (GDP), Public Health (Life Expectancy), Infrastructure (Internet Penetration), and Education (School Enrollment).The final model explains 96% of the variance in HDI scores ($R^2 = .96$). The analysis reveals that while all four factors are statistically significant, Life Expectancy and Internet Penetration are the strongest predictors of a nation's development, outweighing raw GDP per capita.

**Methodology & Data**
Tool Used: PSPP (Statistical Analysis Software) Sample Size: N = 25 Countries (ranging from Low to Very High HDI).

Variables Analyzed:

Dependent Variable (DV): Human Development Index (0-1 scale).

Independent Variables (IV):

GDP Per Capita: Wealth measure (USD).

Life Expectancy: Health measure (Years).

Internet Penetration: Digital infrastructure measure (%).

School Enrollment: Education measure (% Gross).
<img width="1142" height="351" alt="Screenshot 2025-11-22 231542" src="https://github.com/user-attachments/assets/1042386e-38ae-42f8-92dc-f5d961ad3df2" />
<img width="1238" height="880" alt="Screenshot 2025-11-22 231604" src="https://github.com/user-attachments/assets/278a2c95-1910-442c-8c56-69f92d532a75" />
<img width="1267" height="1076" alt="Screenshot 2025-11-22 232100" src="https://github.com/user-attachments/assets/e8e1083a-e8a3-4e13-8e3a-d5bd0e23eb56" />

**Regression Coefficients & Drivers** The regression output confirms that all four variables are significant predictors of HDI ($p < .05$
<img width="1142" height="736" alt="Screenshot 2025-11-25 230341" src="https://github.com/user-attachments/assets/d2a8779d-6c55-4d1e-b957-7fd0f1a11102" />

**Analysis of Multicollinearity**: We examined the VIF (Variance Inflation Factor) values. All VIF scores are below 5 (Highest: Internet at 4.56), indicating that while the variables are correlated, multicollinearity is within acceptable limits and the model is valid.

**Key Findings & Managerial Insights1.** Health is Wealth (Beta .38): Contrary to the popular belief that "money buys development," our model proves that Life Expectancy is the single strongest driver of HDI. A healthy population is more productive and capable than a purely wealthy one. The Digital Factor (Beta .31): Internet Penetration emerged as the second most important factor. In the modern economy, access to information acts as a "force multiplier" for development 3. The Education Threshold (Beta .18): School Enrollment was significant, but it had the lowest impact. This suggests that while getting students into school is necessary, it is the outcomes of that education (often captured by Internet usage and GDP) that truly drive development scores.

**Conclusion**
This project successfully validated a 4-factor model for predicting Human Development. The analysis suggests that developing nations looking to improve their standing should prioritize Healthcare and Digital Infrastructure investments, as these yield higher marginal returns on HDI than focusing solely on GDP growth.
