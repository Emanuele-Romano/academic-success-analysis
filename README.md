# Determinants of University Academic Success: A Multiple Linear Regression Analysis

## Objective
This project implements a Multiple Linear Regression model using Ordinary Least Squares (OLS) to analyze and predict university academic performance (measured by college GPA). Using a sample of 4,005 students, the study evaluates the impact of cognitive, socio-demographic, and academic factors on student success, while rigorously testing and correcting for econometric violations.

## Tools & Packages Used
* **Language:** R (compiled via RMarkdown)
* **Key Packages:**
  * `tidyverse` (dplyr, ggplot2) for data cleaning, transformation, and visualization.
  * `car` for Multicollinearity diagnostics (Variance Inflation Factor - VIF) and robust covariance estimation.
  * `lmtest` for specification and diagnostic testing (Breusch-Pagan, Ramsey RESET, Durbin-Watson).
  * `sandwich` for computing robust covariance matrices.

## Main Results
* **Non-Linear Cognitive Impacts:** The SAT score shows a convex, non-linear positive impact on college GPA, indicating increasing marginal returns for high-achieving students. High school class percentile also exhibits a convex relationship.
* **Demographic & Extracurricular Premiums:** A statistically significant gender premium is observed, with female students scoring higher GPAs on average, ceteris paribus. Student-athlete status is also positively associated with academic success.
* **Econometric Validation:**
  * **Multicollinearity:** Structural multicollinearity was successfully resolved by **centering continuous variables** before introducing quadratic terms, keeping all VIF values below 2.4.
  * **Heteroskedasticity:** Severe heteroskedasticity was detected via the Breusch-Pagan test and corrected using **White's HC3 robust standard errors** to ensure valid inference.
  * **Endogeneity & Bias:** The model addresses potential reverse causality (endogeneity) regarding accumulated hours (`tothrs`) and discusses omitted variable bias indicated by the Ramsey RESET test.
