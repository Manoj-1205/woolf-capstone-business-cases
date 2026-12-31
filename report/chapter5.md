# Chapter 5: Linear Regression for Predicting Admission Chances at an Education Consultancy

## 5.1 Problem Description

### 5.1.1 Business background

An Education Consultancy advises students who want admission to competitive postgraduate programmes, often in another country. A student who walks into the consultancy usually asks two connected questions. The first question is predictive: "With my present profile, what is my chance of admission?" The second question is practical: "If my chance is not good enough, what should I improve first?" Good advice must answer both questions together. A chance estimate without an improvement plan leaves the student anxious but not better prepared. An improvement plan without a chance estimate may direct months of effort towards a factor that matters little, while a more important weakness remains untouched.

Admission does not depend on one factor alone. Universities consider academic performance, GRE and TOEFL scores, University Rating, SOP and LOR strength, CGPA and research experience. These factors also move together: a student with a high CGPA often has high test scores and strong recommendations. Looking at each factor separately can therefore misstate its individual importance.

This is the problem that multiple linear regression is designed to address. Linear regression models an outcome as a weighted sum of several input variables. In this chapter, the outcome is the student's chance of admission, expressed on a scale from 0 to 1. The inputs are GRE Score, Test of English as a Foreign Language, or TOEFL, Score, University Rating, Statement of Purpose, or SOP, strength, Letter of Recommendation, or LOR, strength, CGPA, and Research experience. The model learns a coefficient, or weight, for each input from past student records. A positive coefficient means that, within the model, a higher value of that input is associated with a higher predicted chance of admission when the other inputs are held fixed. The size of the coefficient, read together with the scale on which the input is measured, shows how strongly that factor moves the prediction.

### 5.1.2 Objective of the analysis

The objective of this analysis is to build and validate a linear regression model that predicts a student's chance of admission from test scores and profile strength, to identify which factors are most strongly associated with admission chance, and to turn those findings into practical advice about where an applicant should improve first.

The analysis supports four practical decisions. First, it establishes which single factors have the strongest relationship with admission chance when examined one at a time, using correlation. This gives an initial ranking of academic scores and profile elements. Second, it checks multicollinearity, which means overlap between the input variables, using the variance inflation factor, or VIF. If inputs overlap too strongly, individual coefficients become unstable and difficult to interpret, so this check must be done before the coefficients are used for advice. Third, it measures how accurately the model predicts unseen students, using an 80/20 train/test split and the metrics R-squared, mean absolute error and root mean squared error. Fourth, it interprets the regression coefficients and residual plots, so that the consultancy can explain not only the predicted chance but also the main reasons behind it and the limits of the model.

### 5.1.3 Dataset description

The dataset contains 500 student records. Each row represents one student applicant. The columns record a serial number, GRE Score, TOEFL Score, University Rating, SOP strength, LOR strength, CGPA, whether the student has Research experience, and the Chance of Admit. The Chance of Admit is the target variable: the outcome the model is built to predict. It is expressed as a proportion between 0 and 1, so a value of 0.72 can be read as a 72% chance. The remaining profile columns, apart from the serial number, are the candidate predictors. The serial number is only a row identifier. It is retained in the notebook calculations for completeness, and its results are useful precisely because they should show no relationship with admission chance; if a mere row number appeared important, that would signal a problem with the analysis.

Table 5.01: Dataset overview for the Education Consultancy admission data

| Item | Value |
|---|---:|
| Total student records | 500 |
| Columns | 9 |
| Missing values | 0 |
| Mean Chance of Admit | 0.722 |
| Median Chance of Admit | 0.720 |
| Minimum Chance of Admit | 0.340 |
| Maximum Chance of Admit | 0.970 |

Table 5.02: Columns in the admission dataset

| Column | Meaning | Main use in this chapter |
|---|---|---|
| `Serial No.` | Row identifier from 1 to 500 | Identifier only; expected to have no predictive value |
| `GRE Score` | Graduate Record Examination score | Predictor; standardised academic test performance |
| `TOEFL Score` | English-language proficiency test score | Predictor; language readiness |
| `University Rating` | Rating of the target university, 1 to 5 | Predictor; competitiveness of the target |
| `SOP` | Strength of statement of purpose, 1 to 5 | Predictor; quality of written application |
| `LOR` | Strength of letters of recommendation, 1 to 5 | Predictor; strength of endorsements |
| `CGPA` | Cumulative grade point average | Predictor; sustained academic performance |
| `Research` | 1 if the student has research experience, otherwise 0 | Predictor; research exposure |
| `Chance of Admit` | Admission chance from 0 to 1 | Target variable to be predicted |

### 5.1.4 Overall profile and data quality

All 500 records are complete. Every one of the nine columns has 500 non-null values, so there are no missing values to remove or impute. This completeness matters for regression, because dropping records with missing values could bias the model if the dropped students differed systematically from those retained. Here, every correlation, VIF value and model result is calculated from the full set of 500 students, apart from the deliberate train/test split used for validation.

The descriptive statistics describe a reasonably strong group of applicants. The mean GRE Score is 316.47, with a standard deviation of 11.30, a minimum of 290 and a maximum of 340. The mean TOEFL Score is 107.19, with a standard deviation of 6.08, a minimum of 92 and a maximum of 120. The mean CGPA is 8.58, with a standard deviation of 0.60, a minimum of 6.80 and a maximum of 9.92. University Rating averages 3.11 on its 1-to-5 scale. SOP strength averages 3.37 and LOR strength averages 3.48, also on 1-to-5 scales. The mean of the Research indicator is 0.56, which means that 56% of the students have research experience and 44% do not. The mean Chance of Admit is 0.722 and the median is 0.720, with a standard deviation of 0.141, a minimum of 0.340 and a maximum of 0.970.

Table 5.03: Summary statistics for the admission dataset, 500 students

| Variable | Mean | Std. dev. | Minimum | 25th percentile | Median | 75th percentile | Maximum |
|---|---:|---:|---:|---:|---:|---:|---:|
| Serial No. | 250.50 | 144.48 | 1 | 125.75 | 250.50 | 375.25 | 500 |
| GRE Score | 316.47 | 11.30 | 290 | 308 | 317 | 325 | 340 |
| TOEFL Score | 107.19 | 6.08 | 92 | 103 | 107 | 112 | 120 |
| University Rating | 3.11 | 1.14 | 1 | 2 | 3 | 4 | 5 |
| SOP | 3.37 | 0.99 | 1.0 | 2.5 | 3.5 | 4.0 | 5.0 |
| LOR | 3.48 | 0.93 | 1.0 | 3.0 | 3.5 | 4.0 | 5.0 |
| CGPA | 8.58 | 0.60 | 6.80 | 8.13 | 8.56 | 9.04 | 9.92 |
| Research | 0.56 | 0.50 | 0 | 0 | 1 | 1 | 1 |
| Chance of Admit | 0.722 | 0.141 | 0.340 | 0.630 | 0.720 | 0.820 | 0.970 |

Two features of the target variable deserve attention before modelling. First, the mean and median Chance of Admit are almost identical, 0.722 and 0.720, which suggests that the distribution of admission chances is not strongly skewed in either direction. The middle half of students lies between 0.630 and 0.820, so there is meaningful variation for the model to explain: students are neither almost all certain of admission nor almost all certain of rejection. Second, Chance of Admit is bounded between 0 and 1 by definition, while a linear regression model is not naturally bounded. A linear model could, in principle, predict a value slightly below 0 or above 1 for an extreme profile. Within the observed range of this dataset, from 0.340 to 0.970, this is a manageable limitation, but it is one reason why predictions should be presented as estimates and checked against the residual plots rather than treated as exact probabilities.

## 5.2 Business Questions

### 5.2.1 Questions to be answered

The analysis answers the following five business questions:

1. Which factors are most strongly associated with Chance of Admit when each factor is examined separately, as measured by correlation?
2. Is multicollinearity between the predictor variables severe enough to make the regression coefficients unreliable, as measured by the variance inflation factor?
3. How accurately does a linear regression model predict admission chance for unseen students, as measured on a held-back test set by R-squared, mean absolute error and root mean squared error?
4. Which factors matter most inside the combined model, as shown by the regression coefficients?
5. Do the actual-versus-predicted and residual plots show that linear regression is a reasonable model for this problem, without a strong systematic pattern in its errors?

### 5.2.2 Significance of the questions

Each question protects against a different advising mistake. Correlation prevents equal attention being given to every part of the application when CGPA and test scores matter more. The VIF check prevents over-interpreting coefficients when predictors overlap. Test-set accuracy prevents trusting a model that merely memorises its training students. Coefficients turn the model into an improvement plan, and residual checks reveal whether errors are systematic. Together, the questions move from association to reliability, accuracy, explanation and diagnostics.

### 5.2.3 Methodology and approach

The methodology used in this chapter is multiple linear regression, supported by correlation analysis, multicollinearity checking with VIF, train/test validation, and residual diagnostics. The work was carried out in a Python notebook in Google Colab. The main libraries were pandas for data loading and descriptive statistics; NumPy for numerical work; Matplotlib and Seaborn for charts, including the correlation heatmap; statsmodels for the variance inflation factor calculation; and scikit-learn for the train/test split, the LinearRegression model, and the performance metrics R-squared, mean absolute error and root mean squared error. The notebook was run by the author, and the charts and numerical outputs reproduced in this chapter come from that run.

The method proceeds in five steps, matching the five questions. First, Pearson correlation was calculated between Chance of Admit and each other numeric column, and a correlation heatmap was drawn for all pairs of variables. Correlation ranges from -1 to +1. Values close to +1 mean that higher values of the factor strongly accompany higher admission chances; values close to 0 mean little linear association. Second, the variance inflation factor was calculated for each predictor. VIF measures how much the variance of a coefficient is inflated because that predictor can itself be explained by the other predictors. A VIF of 1 means no overlap with the other predictors. In this analysis, values below 5 were treated as acceptable, meaning that multicollinearity is present but not severe enough to require removing a feature. Third, the 500 students were split into a training set of 80%, or 400 students, and a test set of 20%, or 100 students, using a fixed random seed of 42 so that the split is reproducible. A linear regression model was fitted on the training set and used to predict the test set. Fourth, the fitted coefficients were examined and plotted. Fifth, actual values were plotted against predicted values, and residuals, defined as actual minus predicted, were plotted against predicted values with a horizontal line at zero.

R-squared is the proportion of variation in Chance of Admit explained on the test set. Mean absolute error, or MAE, is the average prediction error; on the 0-to-1 scale, 0.043 means about 4.3 percentage points. Root mean squared error, or RMSE, penalises large errors more heavily, so comparing RMSE with MAE shows whether a few predictions are much worse than average.

### 5.2.4 Alignment with the course structure

This case aligns with the linear regression part of the course and is the first machine-learning modelling case in the report. The five chapters follow the course progression: data exploration and visualisation in Chapter 1, descriptive statistics and probability in Chapter 2, confidence intervals and the Central Limit Theorem in Chapter 3, hypothesis testing in Chapter 4, and linear regression in Chapter 5. The progression is from describing data, to estimating and testing, to predicting with several variables at once.

### 5.2.5 Real-life applications

In real life, the consultancy would use the model at counselling sessions to estimate a student's chance, prioritise improvements, set honest expectations, and revisit the estimate after each improvement, while combining it with counsellor judgement about specific universities, deadlines and personal circumstances.

## 5.3 Analysis

### 5.3.1 Q1. Distributions and correlations with Chance of Admit

The first question asks which factors are most strongly associated with Chance of Admit when each factor is examined separately. The method was to calculate the Pearson correlation between Chance of Admit and every other numeric column, sort the results from strongest to weakest, and draw a correlation heatmap for all pairs of variables. Correlation is a first look, not the final model: it shows the strength of each individual relationship before the overlap between predictors is taken into account.

The results form a clear ranking. CGPA has the strongest correlation with Chance of Admit at 0.882. GRE Score follows at 0.810, and TOEFL Score follows at 0.792. These three academic measures stand apart from the rest. University Rating correlates at 0.690, SOP at 0.684, and LOR at 0.645. Research experience correlates at 0.546. Serial No., the row identifier, correlates at 0.009, which is effectively zero, exactly as it should be.

Table 5.04: Correlation of each variable with Chance of Admit

| Variable | Correlation with Chance of Admit | Reading |
|---|---:|---|
| CGPA | 0.882 | Strongest association |
| GRE Score | 0.810 | Very strong association |
| TOEFL Score | 0.792 | Very strong association |
| University Rating | 0.690 | Strong association |
| SOP | 0.684 | Strong association |
| LOR | 0.645 | Strong association |
| Research | 0.546 | Moderate association |
| Serial No. | 0.009 | No association, as expected for an identifier |

![Correlation Heatmap](figures/chapter5/fig5_01.png)

Figure 5.01: Correlation heatmap for all numeric variables in the admission dataset

Figure 5.01 shows the same pattern in colour. The Chance of Admit row and column are darkest where they meet CGPA, GRE Score and TOEFL Score, indicating the strongest positive correlations. The heatmap also shows that the predictors correlate with each other, not only with the target. This is expected: students with high CGPA often have high GRE and TOEFL scores, stronger statements and recommendations, and research experience. That overlap is the reason the next section checks multicollinearity before any coefficient is interpreted. The Serial No. row and column are pale throughout, confirming that the identifier carries no information about admission chance or about any predictor.

The author's interpretation is that CGPA matters most, then GRE and TOEFL. Correlation with Chance of Admit is 0.88 for CGPA, 0.81 for GRE Score and 0.79 for TOEFL Score. University Rating at 0.69, SOP at 0.68, LOR at 0.65 and Research at 0.55 also have positive links, but weaker than the academic scores. In practical terms, sustained academic performance, measured by CGPA, is the single best indicator of admission chance in this dataset, and standardised test performance in GRE and TOEFL comes next. Profile elements such as the statement of purpose, recommendation letters and research experience matter, but they do not outweigh the academic record.

### 5.3.2 Q2. Multicollinearity check using the variance inflation factor

The second question asks whether multicollinearity between the predictors is severe enough to make the regression coefficients unreliable. Multicollinearity means that predictor variables are correlated with each other, so that the model has difficulty separating the individual contribution of each one. When multicollinearity is severe, coefficients can become unstable: a small change in the data can produce a large change in a coefficient, and the model may assign a surprising sign or size to a variable. Predictions may still be accurate, because the combined information is present, but explanations based on individual coefficients become unsafe. Since this chapter intends to use coefficients for student advice, the check is essential.

The method was to calculate the variance inflation factor for each predictor using statsmodels. The VIF for a variable is based on how well that variable can be predicted from all the other predictors. A VIF of 1 means the variable is uncorrelated with the others. Larger values mean more overlap. In this analysis, a VIF below 5 was treated as acceptable. This is a commonly used practical threshold: it acknowledges that some overlap is normal in real data, while flagging overlap strong enough to distort interpretation.

The results show moderate overlap, strongest among the academic measures. CGPA has the highest VIF at 4.80. GRE Score follows at 4.47, and TOEFL Score at 3.95. SOP has a VIF of 2.89, University Rating 2.62, and LOR 2.06. Research has a VIF of 1.50. Serial No. has a VIF of 1.05, close to 1, confirming that the identifier is essentially unrelated to the other variables. Every VIF is below 5.

Table 5.05: Variance inflation factor for each predictor

| Predictor | VIF | Reading against the threshold of 5 |
|---|---:|---|
| CGPA | 4.80 | Below 5; highest overlap, still acceptable |
| GRE Score | 4.47 | Below 5; acceptable |
| TOEFL Score | 3.95 | Below 5; acceptable |
| SOP | 2.89 | Below 5; acceptable |
| University Rating | 2.62 | Below 5; acceptable |
| LOR | 2.06 | Below 5; acceptable |
| Research | 1.50 | Below 5; low overlap |
| Serial No. | 1.05 | Below 5; essentially no overlap |

The author's interpretation is that VIF values are below 5 for all features, with CGPA at 4.80, GRE at 4.47, TOEFL at 3.95 and the others lower. Multicollinearity is present because strong students score high on many measures, but it is not severe enough to drop a feature. All predictors can therefore be retained in the model, and their coefficients can be interpreted, with the understanding that the academic measures share some of their explanatory power. In particular, because CGPA, GRE and TOEFL overlap, the coefficient of each one should be read as its contribution given the others, not as the total importance of that factor in isolation. The correlation ranking in Section 5.3.1 and the coefficient ranking in Section 5.3.4 must be read together.

### 5.3.3 Q3. Train/test split and linear regression performance

The third question asks how accurately a linear regression model predicts admission chance for unseen students. The method was an 80/20 train/test split. Of the 500 students, 400 were used to train the model and 100 were held back as the test set. The split used a fixed random seed, random_state equal to 42, so that the same split can be reproduced. A scikit-learn LinearRegression model was fitted on the training students and then used to predict Chance of Admit for the 100 test students. The predictions were compared with the actual test values using R-squared, mean absolute error and root mean squared error.

The test results are strong. R-squared is 0.826, mean absolute error is 0.043, and root mean squared error is 0.060. More precisely, the notebook outputs are R2 equal to 0.8263481396039749, MAE equal to 0.043258852595452826, and RMSE equal to 0.059591782529965595.

Table 5.06: Train/test split and test-set performance of the linear regression model

| Item | Value |
|---|---:|
| Total students | 500 |
| Training students (80%) | 400 |
| Test students (20%) | 100 |
| Random seed for the split | 42 |
| R-squared on test set | 0.826 |
| Mean absolute error on test set | 0.043 |
| Root mean squared error on test set | 0.060 |

R-squared of 0.826 means that the model explains about 82.6% of the variation in Chance of Admit among the test students. The remaining 17.4% of variation is not captured by these predictors in a linear form. That is a high level of explanatory power for a simple model with a small number of profile variables, and it confirms that the measured factors, led by CGPA, GRE and TOEFL, carry most of the information about admission chance in this dataset.

Mean absolute error of 0.043 means that, on average, the predicted chance differs from the actual chance by 0.043 on the 0-to-1 scale, or about 4.3 percentage points. If the model predicts 0.72 for a student, the actual value is typically within a few percentage points of that estimate. For counselling purposes, that is a usefully precise estimate: it can distinguish a student with a chance near 0.60 from a student with a chance near 0.80, and it can show whether an improvement plan is likely to move the estimate by a meaningful amount. It is not precise enough to promise an outcome, and it should always be quoted with its typical error.

The author's interpretation is that the model is good and prediction error is small. On the 20% test set, R2 is 0.826, MAE is 0.043 and RMSE is 0.060. The model explains about 83% of the variation in admission chance, and its average prediction is wrong by only about 4.3 percentage points. For a first machine-learning model built from seven profile factors, that performance justifies using the model to give students a realistic chance estimate, provided the estimate is presented as an estimate with uncertainty and not as a guarantee.

### 5.3.4 Q4. Regression coefficients: which factors matter most inside the model

The fourth question asks which factors matter most inside the combined model, as shown by the regression coefficients. Each coefficient is the predicted change in Chance of Admit for a one-unit increase in that variable, holding the other variables fixed. Because the variables are measured on very different scales, the coefficients must be interpreted with their units. A one-point increase in CGPA is a large step, since CGPA in this dataset ranges only from 6.80 to 9.92. A one-mark increase in GRE Score is a tiny step, since GRE ranges from 290 to 340. Comparing the raw coefficient sizes without considering scale would therefore be misleading, and this section reads each coefficient in a practically meaningful step.

The fitted coefficients, sorted from smallest to largest in the notebook output, are as follows. Serial No. has a coefficient of 0.000089, effectively zero. GRE Score has a coefficient of 0.002481 per mark. University Rating has a coefficient of 0.002633 per rating point. TOEFL Score has a coefficient of 0.003435 per mark. SOP has a coefficient of 0.004231 per point. LOR has a coefficient of 0.014953 per point. Research has a coefficient of 0.022290 for having research experience compared with not having it. CGPA has by far the largest coefficient at 0.109066 per CGPA point. All coefficients are positive, which means that within the model, higher values of every profile factor are associated with a higher predicted admission chance. No coefficient has a surprising sign.

Table 5.07: Linear regression coefficients for Chance of Admit

| Predictor | Coefficient | Meaning of a one-unit increase |
|---|---:|---|
| CGPA | 0.109066 | +0.109 in predicted chance per 1.0 CGPA point |
| Research | 0.022290 | +0.022 for having research experience |
| LOR | 0.014953 | +0.015 per 1.0 LOR point |
| SOP | 0.004231 | +0.004 per 1.0 SOP point |
| TOEFL Score | 0.003435 | +0.003 per 1 TOEFL mark |
| University Rating | 0.002633 | +0.003 per 1.0 rating point |
| GRE Score | 0.002481 | +0.002 per 1 GRE mark |
| Serial No. | 0.000089 | Effectively zero, as expected for an identifier |

![Regression Coefficients](figures/chapter5/fig5_02.png)

Figure 5.02: Regression coefficients for the admission chance model

Table 5.08: Practical reading of selected coefficients

| Improvement step | Calculation from the coefficient | Predicted change in chance |
|---|---|---:|
| CGPA higher by 0.5 point | 0.5 x 0.109066 | About +0.055 |
| CGPA higher by 0.1 point | 0.1 x 0.109066 | About +0.011 |
| GRE Score higher by 10 marks | 10 x 0.002481 | About +0.025 |
| TOEFL Score higher by 10 marks | 10 x 0.003435 | About +0.034 |
| Research experience gained | 1 x 0.022290 | About +0.022 |
| LOR stronger by 1.0 point | 1.0 x 0.014953 | About +0.015 |
| SOP stronger by 1.0 point | 1.0 x 0.004231 | About +0.004 |

Read in practical steps, the ranking is clear and consistent with the correlation results. CGPA matters most: half a CGPA point corresponds to about 0.055, or 5.5 percentage points, in predicted admission chance, and even a tenth of a CGPA point corresponds to about 1.1 percentage points. Test scores matter next: 10 additional GRE marks correspond to about 2.5 percentage points, and 10 additional TOEFL marks to about 3.4 percentage points. Research experience adds about 2.2 percentage points. A one-point stronger LOR adds about 1.5 percentage points. SOP and University Rating have small coefficients inside the combined model, at about 0.4 and 0.3 percentage points per point respectively. Their small combined coefficients do not mean the statement of purpose is unimportant in real admissions. Rather, much of the information in SOP strength overlaps with the academic measures, as the VIF and heatmap results showed, so once CGPA, GRE and TOEFL are known, SOP adds only a small amount of additional predictive information in this dataset.

The author's interpretation is that CGPA matters most, then GRE and TOEFL. The CGPA coefficient is +0.109 per point, research experience adds +0.022, LOR adds +0.015 per point, and GRE adds +0.0025 per mark, about +0.025 for 10 marks. Improve CGPA and test scores first; research also helps. This ordering gives the consultancy a clear advising sequence: protect the academic record above all, prepare thoroughly for the standardised tests, and treat research experience and strong recommendations as valuable supporting improvements.

### 5.3.5 Q5. Residual checks: actual versus predicted and residual plot

The fifth question asks whether the model diagnostics support linear regression as a reasonable model for this problem. Two plots were examined. The first plots actual Chance of Admit against predicted Chance of Admit for the test students, with a diagonal reference line where actual equals predicted. Points on the diagonal are perfect predictions; points above it are students whose actual chance was higher than predicted, and points below it are students whose actual chance was lower than predicted. The second plot shows residuals, actual minus predicted, against predicted values, with a horizontal line at zero. In a well-behaved model, residuals should scatter around zero without a clear curve, funnel or trend.

![Actual vs Predicted](figures/chapter5/fig5_03.png)

Figure 5.03: Actual Chance of Admit against predicted Chance of Admit on the test set

Figure 5.03 shows the test points following the diagonal closely across the range of predicted values. Students predicted to have low chances generally have low actual chances, students predicted in the middle generally fall in the middle, and students predicted to have high chances generally have high actual chances. The scatter around the diagonal is consistent with the measured MAE of 0.043: most points lie within a few percentage points of the line, with some points farther away. There is no obvious bend in the cloud that would suggest the true relationship is strongly curved and badly missed by a straight-line model.

![Residual Plot](figures/chapter5/fig5_04.png)

Figure 5.04: Residuals, actual minus predicted, against predicted Chance of Admit

Figure 5.04 shows residuals spread around the zero line. Positive and negative residuals appear across the range of predicted values, without a strong pattern in which the model systematically over-predicts at one end and under-predicts at the other. That absence of structure is what residual analysis looks for: it suggests that the linear form has captured the main systematic relationship and that what remains is mostly unexplained individual variation, the 17.4% of variance not explained by the model. Some residuals are larger than others, which is expected and is reflected in RMSE being larger than MAE, but the plot does not show the model failing in one particular region.

The author's interpretation is that actual-versus-predicted points follow the diagonal closely, matching the R2 of 0.83 and MAE of 0.043. Residuals are spread around zero without a strong pattern, so linear regression is a reasonable model here. The model is good and prediction error is small, but it is not perfect. Individual students will still fall above or below their predicted chance, because admissions depend on factors beyond the seven profile variables in this dataset.

## 5.4 Insights and Recommendations

### 5.4.1 Key insights with justification

The first insight is that CGPA matters most, then GRE and TOEFL. The evidence comes from two independent angles that agree. In the correlation analysis, CGPA correlates with Chance of Admit at 0.882, GRE Score at 0.810 and TOEFL Score at 0.792, ahead of University Rating at 0.690, SOP at 0.684, LOR at 0.645 and Research at 0.546. In the combined regression model, CGPA again dominates with a coefficient of +0.109 per point, so that half a CGPA point corresponds to about 5.5 percentage points of predicted admission chance. Ten additional GRE marks correspond to about 2.5 percentage points and ten additional TOEFL marks to about 3.4 percentage points. The recommendation is that students should protect CGPA first and prepare seriously for GRE and TOEFL. For a student still in a degree programme, consistent coursework performance is the highest-value activity. For a student whose CGPA is already fixed, test preparation is the most effective remaining lever among the academic measures.

The second insight is that the model is good and prediction error is small. On the held-back test set of 100 students, the model achieves R-squared of 0.826, mean absolute error of 0.043 and root mean squared error of 0.060. It explains about 83% of the variation in admission chance, and its average prediction is wrong by only about 4.3 percentage points. The actual-versus-predicted plot follows the diagonal closely, and residuals scatter around zero without a strong pattern. The recommendation is that the Education Consultancy can use the model to give each student a realistic chance estimate and to show the expected effect of an improvement plan, while always quoting the typical error so that the estimate is understood as a range rather than a promise.

The third insight is that students should improve CGPA and test scores first, and that research also helps. Research experience carries a coefficient of +0.022, about 2.2 percentage points of predicted chance, and it has the lowest VIF among the real predictors at 1.50, meaning it adds information that the academic scores do not already contain. A one-point stronger LOR adds about 1.5 percentage points. SOP strength, with a coefficient of +0.004 per point inside the combined model, adds only a small amount once academic measures are known, even though its individual correlation with admission chance is a substantial 0.684. The recommendation is a clear order of effort: first the academic record, then test scores, then research experience and strong recommendations, with the statement of purpose written carefully as a supporting element rather than treated as a substitute for academic strength.

Table 5.09: Summary of insights and recommendations

| Insight | Evidence | Recommendation |
|---|---|---|
| CGPA matters most, then GRE and TOEFL | Correlations 0.882, 0.810 and 0.792; CGPA coefficient +0.109 per point | Protect CGPA first; prepare seriously for GRE and TOEFL |
| Model is good, prediction error is small | Test R2 = 0.826, MAE = 0.043, RMSE = 0.060; residuals around zero | Use the model for realistic chance estimates, quoted with typical error |
| Improve CGPA and test scores first, research also helps | Research coefficient +0.022; LOR +0.015 per point; SOP +0.004 per point in the combined model | Prioritise academics and tests, then research experience and strong recommendations |
| Coefficients can be interpreted safely | All VIF values below 5; highest CGPA 4.80 | Retain all predictors; explain contributions given the other variables |

### 5.4.2 Implications for the business

For the Education Consultancy, the model changes counselling from general encouragement to measured prioritisation. At the first session, a student's profile produces an estimated chance with a known typical error of about 4.3 percentage points. The improvement discussion can then be concrete: the expected value of raising GRE by 10 marks, of gaining research experience, or of protecting CGPA during the remaining semesters can be compared on the same percentage-point scale. Students with limited time can be directed to the highest-value activity instead of spreading effort evenly across every part of the application.

### 5.4.3 Limitations

Several limitations must be kept in mind. First, the dataset contains only 500 students. That is enough to fit a stable linear model with seven predictors and to obtain a meaningful test result, but a larger and more diverse dataset would give more reliable estimates, especially for students at the extremes of the profile range. Second, the model is linear. It assumes that each additional GRE mark, TOEFL mark or CGPA point has the same effect across its whole range. In reality, the benefit of moving from a GRE score of 300 to 310 may differ from the benefit of moving from 330 to 340, and threshold effects may exist at particular universities. The residual plots show no strong evidence against linearity in this data, but a linear model remains an approximation.

Third, Chance of Admit is bounded between 0 and 1, while linear predictions are not. For extreme profiles outside the observed range, the model could predict values below 0 or above 1, which would need to be capped and interpreted cautiously. Within the observed data, where actual chances range from 0.340 to 0.970, this is not a practical problem, but it limits extrapolation. Fourth, important factors are missing from the dataset. Work experience, publication quality, the specific university and department applied to, funding, application timing and university-specific rules are not recorded, yet all of them can affect real admissions. These missing factors form part of the 17.4% of variation the model does not explain and part of every individual residual.

Fifth, the validation rests on a single 80/20 split with random seed 42. The test metrics are therefore estimates from 100 students, and a different split would produce slightly different values. Cross-validation would give a more robust performance estimate. Sixth, correlation and regression coefficients show association, not guaranteed causation. Raising a test score through genuine preparation is likely to help an application, but the coefficient alone does not prove that any particular intervention will deliver exactly the predicted gain. Finally, the relationships were learned from one dataset of 500 applicants. They may differ for other countries, degree levels, disciplines or admission cycles, so the model should be revalidated before being applied to a very different student population. Predictions should guide advice, not guarantee admission.

### 5.4.4 Alternative explanations

A second alternative concerns the small SOP coefficient inside the combined model. It would be wrong to conclude that the statement of purpose barely matters in real admissions. SOP strength correlates with admission chance at 0.684 on its own. Its small combined coefficient may arise because strong academic students also tend to produce strong statements, so the academic variables already carry much of the same information. It may also arise because SOP strength is recorded as a single rating from 1 to 5, which cannot capture the fit between a student's goals and a specific department, a quality that admissions committees may value highly. The correct reading is narrower: in this dataset, once CGPA, GRE and TOEFL are known, the SOP rating adds little extra predictive power.

### 5.4.5 Key learnings, methodology and tools

The key learning of this chapter is that a small number of academic factors, modelled together, can predict admission chance accurately enough to guide real advice. CGPA matters most, with a correlation of 0.882 with Chance of Admit and a regression coefficient of +0.109 per point. GRE Score and TOEFL Score follow, with correlations of 0.810 and 0.792 and practical effects of about +0.025 and +0.034 in predicted chance for 10 additional marks. Research experience adds about +0.022 and a stronger LOR about +0.015 per point, while SOP adds a small amount inside the combined model. Multicollinearity is present but acceptable, with every VIF below 5. The model explains about 83% of the variation in admission chance on unseen students, with a mean absolute error of 0.043, and its residuals show no strong systematic pattern. The model is good and prediction error is small, without being perfect.

The methodology was multiple linear regression with disciplined validation: correlation analysis and a heatmap to rank individual associations, variance inflation factors to check multicollinearity against a threshold of 5, an 80/20 train/test split with random seed 42, model fitting with scikit-learn, evaluation with R-squared, mean absolute error and root mean squared error, coefficient interpretation in practical improvement steps, and actual-versus-predicted and residual plots to check model behaviour. The work was implemented in a Python notebook in Google Colab using pandas, NumPy, Matplotlib, Seaborn, statsmodels and scikit-learn. The chapter aligns with the linear regression part of the course and completes the report's progression from exploration in Chapter 1, through description, inference and hypothesis testing, to predictive modelling.

For the Education Consultancy, the conclusion is practical. Advise students to protect CGPA first, because it matters most. Prepare seriously for GRE and TOEFL, because test scores come next and remain improvable late in the process. Gain research experience and secure strong recommendations, because both help. Write the statement of purpose carefully, while understanding that it supports rather than replaces academic strength. Use the model to give a realistic chance estimate with its typical error of about 4.3 percentage points, and revisit that estimate as the profile improves. Above all, present the prediction as guidance for better decisions, never as a guarantee of admission.
