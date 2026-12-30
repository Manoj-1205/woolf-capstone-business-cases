# Chapter 3: Confidence Intervals and the Central Limit Theorem for Purchase Analysis at a Retailer

## 3.1 Problem Description

### 3.1.1 Business background

A Retailer sells a wide range of products to a large and varied customer base. During a major sale period such as Black Friday, the Retailer must decide how much stock to hold, which product categories to promote, what level of discount to offer, and which customer segments to target with which offers. Every one of those decisions depends on a deceptively simple question: how much does a customer typically spend in a purchase, and how much does that typical spend differ between customer segments? If the average purchase is estimated badly, revenue forecasts will be wrong, stock will be misallocated between stores and categories, and marketing money will be spent on segments that do not actually spend more than others.

Individual purchases vary enormously, from 12 to 23,961: some are very small, most are mid-range, and a smaller number are very large. A manager who relies on a single average without asking how reliable it is can easily be misled. The business needs an estimate of the average purchase, a measure of its precision, and a fair way to judge whether a segment difference is real or only random variation.

This is the problem inferential statistics solves. Descriptive statistics summarise observed data; inferential statistics draw conclusions about underlying behaviour with a statement of uncertainty. The tools here are the Central Limit Theorem, which describes how sample averages behave, and the confidence interval, which gives a range of plausible values for the true average. Together they let the Retailer say not only that the average is about 9,264, but that it lies between 9,251 and 9,277 with 95% confidence, and to compare segments on the same basis.

### 3.1.2 Objective of the analysis

The objective of this analysis is to estimate the average purchase amount at the Retailer, overall and by customer segment, using the Central Limit Theorem and 95% confidence intervals, so that Black Friday sales strategy can be based on evidence rather than guesswork. The analysis supports three practical decisions. First, it establishes a reliable overall average purchase amount for revenue planning: expected revenue can be estimated by multiplying the expected number of purchases by a trustworthy average. Second, it identifies which customer segments genuinely spend more, by gender, age group and city category, so that premium stock and high-value offers can be directed where they will earn the most. Third, it identifies segments that do not differ in spending, such as marital status, so that the Retailer does not waste money designing separate offers for a distinction that makes no difference to purchase amount.

A further objective is methodological: before confidence intervals can be trusted, their assumption must be checked. Individual purchases are skewed, not normal, but the Central Limit Theorem states that averages of sufficiently large samples are approximately normal even then. This chapter therefore demonstrates the theorem by simulation first, and only then uses confidence intervals.

### 3.1.3 Dataset description

The dataset contains 550,068 purchase records. Each row represents one purchase record, linking a customer to a product purchased during the sale period. For each record the dataset gives the customer identifier, the product identifier, the customer's gender, age group, occupation code, city category, number of years staying in the current city, marital status, the product category, and the purchase amount. The purchase amount is the central variable of this chapter: every average, sampling distribution and confidence interval is calculated from it. The segment variables used for comparison are gender, age group, marital status and city category.

Table 3.01: Dataset overview for the Retailer purchase data

| Item | Value |
|---|---:|
| Total purchase records | 550,068 |
| Columns | 10 |
| Missing values | 0 |
| Mean purchase amount | 9,263.97 |
| Median purchase amount | 8,047 |
| Minimum purchase amount | 12 |
| Maximum purchase amount | 23,961 |

Table 3.02: Columns in the purchase dataset

| Column | Meaning | Main use in this chapter |
|---|---|---|
| `User_ID` | Customer identifier | Identifies the customer behind each record |
| `Product_ID` | Product identifier | Identifies the product purchased |
| `Gender` | Female (F) or Male (M) | Segment comparison by gender |
| `Age` | Age group: 0-17, 18-25, 26-35, 36-45, 46-50, 51-55, 55+ | Segment comparison by age group |
| `Occupation` | Occupation code | Customer background information |
| `City_Category` | City category: A, B or C | Segment comparison by city category |
| `Stay_In_Current_City_Years` | Years staying in the current city | Customer background information |
| `Marital_Status` | 0 = single, 1 = married | Segment comparison by marital status |
| `Product_Category` | Product category code | Product background information |
| `Purchase` | Purchase amount | Main variable for averages and confidence intervals |

### 3.1.4 Overall purchase profile and data quality

All 550,068 records are complete. Every one of the ten columns has 550,068 non-null values, so there are no missing values to remove or impute, and every average and confidence interval in this chapter is calculated on the full set of records for the relevant group. The size of the dataset is itself an important feature. With more than half a million records, sample averages are expected to be very stable, and confidence intervals are expected to be narrow. That expectation is confirmed in Section 3.3.3, where the 95% confidence interval for the overall average is only about 27 wide, roughly plus or minus 13 around the mean.

The overall purchase profile is summarised by the descriptive statistics of the `Purchase` column. The mean purchase amount is 9,263.97 and the standard deviation is 5,023.07, which shows that individual purchases spread widely around the average. The minimum is 12 and the maximum is 23,961. The first quartile is 5,823, the median is 8,047, and the third quartile is 12,054. Two facts stand out immediately. First, the mean of 9,263.97 is noticeably higher than the median of 8,047. When the mean exceeds the median, the distribution is right-skewed: a smaller number of large purchases pulls the average upward, while the typical purchase, represented by the median, is lower. Second, the middle half of all purchases lies between 5,823 and 12,054, so even the central part of the distribution is wide. Any single "typical purchase" figure must therefore be used with an understanding of this spread.

Table 3.03: Summary statistics for purchase amount, all 550,068 records

| Statistic | Purchase amount |
|---|---:|
| Count | 550,068 |
| Mean | 9,263.97 |
| Standard deviation | 5,023.07 |
| Minimum | 12 |
| 25th percentile (Q1) | 5,823 |
| Median (50th percentile) | 8,047 |
| 75th percentile (Q3) | 12,054 |
| Maximum | 23,961 |

The data-quality position is good but not perfect, and two cautions should be recorded before the analysis begins. First, each row is a purchase record, not a unique customer: the same customer can appear in several rows, as the first rows of the dataset show. The averages in this chapter are therefore averages per purchase record, not averages per customer, and a customer who buys frequently influences the average more than a customer who buys once. For revenue planning per transaction this is the right measure, but it should not be quoted as average spend per person. Second, the dataset covers one sale period. Purchase behaviour during Black Friday, with heavy discounts and gift buying, may not represent behaviour in an ordinary month. The confidence intervals in this chapter measure uncertainty due to sampling variation within this dataset; they cannot measure the difference between this sale period and another period. Both cautions are discussed again in the limitations in Section 3.4.3.

## 3.2 Business Questions

### 3.2.1 Questions to be answered

The analysis answers the following four business questions:

1. What does the distribution of purchase amount look like? Are most purchases mid-range, or are they spread evenly between small and very costly purchases?
2. Does the Central Limit Theorem hold for this data? If many samples of purchases are taken, do the sample averages form an approximately normal, bell-shaped distribution, and what is the standard error of the sample mean?
3. What is the 95% confidence interval for the average purchase amount overall, and how stable is the average for planning purposes?
4. How does the average purchase differ by segment — gender, age group, marital status and city category — and which of those differences are real, as judged by whether the confidence intervals overlap?

### 3.2.2 Significance of the questions

The significance of these questions is that each one protects the Retailer against a different planning mistake. The distribution question protects against planning for the wrong kind of basket. If most purchases are mid-range with a few very costly ones, then offers, stock and staffing should be designed around the mid-range basket, with premium products treated as a smaller, separate opportunity. If purchases were spread evenly up to the maximum, a very different assortment would be needed. The shape of the distribution also determines which summary is honest: for a right-skewed distribution, quoting only the mean overstates the typical purchase, because the mean is pulled up by large purchases that most customers do not make.

The overall interval protects revenue planning: a single average gives no idea whether the true average might be 8,000 or 9,260, while the interval shows it is 9,251 to 9,277. The segment question protects targeting: a difference is worth acting on only if it exceeds the uncertainty in the averages, which interval overlap makes visible.

### 3.2.3 Methodology and approach

The methodology used in this chapter is inferential statistics, specifically the Central Limit Theorem, sampling distributions and confidence intervals for a mean. The work was carried out in a Python notebook in Google Colab. The main libraries were pandas for data loading, grouping and descriptive statistics; NumPy for the sampling simulation; SciPy for the standard error and the t-distribution interval calculation; and Matplotlib and Seaborn for charts. The notebook was run by the author, and the charts and numerical outputs reproduced in this chapter come from that run.

The method proceeds in four steps, matching the four business questions. First, the purchase amount distribution was summarised with descriptive statistics — count, mean, standard deviation, minimum, quartiles, median and maximum — and displayed as a histogram with 40 bins, so that the shape, centre and spread of individual purchases could be seen directly. Second, the Central Limit Theorem was demonstrated by simulation: 1,000 random samples, each of size 100, were drawn from the purchase amounts, the mean of each sample was calculated, and the 1,000 sample means were plotted as a histogram. The mean of those sample means and their standard deviation, which is the standard error of the mean for samples of size 100, were calculated. Third, a 95% confidence interval for the overall mean purchase was calculated using the standard formula based on the sample mean, the standard error of the mean, and the t-distribution. Fourth, the same confidence interval calculation was applied separately within each segment — each gender, each of the seven age groups, each marital status, and each city category — and segment means were compared by examining both the size of the difference and whether the intervals overlap.

Two definitions underpin the chapter. The standard error of the mean measures how much a sample average typically varies from sample to sample; it shrinks as sample size grows, which is why intervals from 550,068 records are narrow. A 95% confidence interval is the range of values for the true average consistent with the data at the 95% confidence level. Segment intervals are also a comparison tool: non-overlapping intervals indicate a difference very unlikely to be sampling variation, while heavily overlapping intervals indicate no evidence of a difference. Formal hypothesis testing is the subject of Chapter 4.

### 3.2.4 Alignment with the course structure

This case aligns with the inferential statistics part of the course, following descriptive statistics and probability in Chapter 2. It uses the sampling distribution of the mean, the Central Limit Theorem, standard error and confidence intervals, overall and within segments. The progression is deliberate: Chapter 1 explored data, Chapter 2 described groups and probabilities, and this chapter asks how much trust to place in an average and whether a group difference exceeds the uncertainty in the averages. Chapter 4 formalises group comparison with hypothesis tests, and Chapter 5 builds a predictive model.

### 3.2.5 Real-life applications

In real life, these results would be used in revenue forecasting, stock planning, store allocation and targeted marketing. Finance can forecast revenue from the expected number of purchases and an average of about 9,264, known within roughly plus or minus 13. Merchandising can build the main offer around the mid-range basket, since the median is 8,047 and three quarters of purchases are below 12,054. Regional teams can allocate more premium stock to City C, and marketing can direct high-value categories to segments that demonstrably spend more, while avoiding campaigns based on marital status, which shows no difference.

## 3.3 Analysis

### 3.3.1 Q1. Purchase amount distribution

The first question asks what the distribution of purchase amount looks like. The method was to calculate descriptive statistics for the `Purchase` column across all 550,068 records and to plot a histogram of purchase amounts with 40 bins. The descriptive statistics were presented in Table 3.03: mean 9,263.97, standard deviation 5,023.07, minimum 12, first quartile 5,823, median 8,047, third quartile 12,054, and maximum 23,961. The histogram shows the shape behind those numbers.

![Purchase Amount Distribution](figures/chapter3/fig3_01.png)

Figure 3.01: Distribution of purchase amount across 550,068 purchase records

The distribution is right-skewed. Purchases are concentrated in the lower and middle ranges, with the tallest part of the histogram in the mid-range, and the counts taper off gradually towards the maximum of 23,961. There is no second peak at the high end and no even spread across the range. Instead, the pattern is the classic shape of retail transaction values: many ordinary purchases, fewer large ones, and a long, thin tail of very costly purchases. The quartiles express the same shape in numbers. One quarter of purchases are below 5,823, half are below the median of 8,047, and three quarters are below 12,054. Only the top quarter of purchases exceeds 12,054, and purchases near the maximum of 23,961 are comparatively rare.

Table 3.04: Purchase amount bands implied by the quartiles

| Band | Purchase amount range | Share of purchases |
|---|---|---:|
| Lowest quarter | 12 to 5,823 | 25% |
| Second quarter | 5,823 to 8,047 | 25% |
| Third quarter | 8,047 to 12,054 | 25% |
| Highest quarter | 12,054 to 23,961 | 25% |

The relationship between the mean and the median confirms the skew. The mean of 9,263.97 is about 1,217 higher than the median of 8,047. In a symmetric distribution the mean and median would be close together. Here the large purchases in the right tail pull the mean upward, away from the typical purchase. This has a direct business meaning: if management describes the "average customer" using the mean alone, it overstates what the typical purchase looks like by more than a thousand. The median of 8,047 is the better description of a typical single purchase, while the mean remains the correct figure for revenue calculations, because total revenue is the mean multiplied by the number of purchases. The two figures answer different questions, and the chapter uses each for its proper purpose.

The author's interpretation is that most purchases are mid-range and few are very costly. The mean purchase is 9,264 and the median is 8,047, with 75% of purchases below 12,054 and a maximum of 23,961. The mean being higher than the median shows a right-skewed distribution pulled up by a smaller number of high-value purchases. For Black Friday planning, this means the core offer architecture — the promoted categories, the headline discounts, the stock depth — should be built around the mid-range basket that most customers actually buy, while premium, high-value products should be treated as an important but smaller opportunity rather than the centre of the plan. The skew also sets up the next question. Because individual purchases are not normally distributed, the chapter must verify that sample averages nevertheless behave normally before confidence intervals are used.

### 3.3.2 Q2. Central Limit Theorem: sampling distribution of the mean

The second question asks whether the Central Limit Theorem holds for this data. The theorem states that when samples of a sufficiently large size are drawn from any population, the distribution of the sample means is approximately normal, centred on the population mean, with a standard deviation equal to the population standard deviation divided by the square root of the sample size. This standard deviation of the sample means is called the standard error of the mean. The theorem is the foundation of confidence intervals for a mean, because it allows normal-distribution reasoning to be applied to averages even when the underlying individual values are skewed, as purchase amounts are here.

The method was simulation. A random seed was fixed for reproducibility, then 1,000 samples were drawn, each sample containing 100 purchase amounts chosen at random from the 550,068 records. The mean of each sample was calculated, giving 1,000 sample means. Those sample means were plotted as a histogram with 30 bins, and their mean and standard deviation were calculated. If the theorem holds, the histogram should look like a bell curve centred near the overall mean of 9,263.97, and the standard deviation of the sample means should be far smaller than the standard deviation of individual purchases, 5,023.07, because averaging 100 purchases cancels out much of the individual variation.

![Sampling Distribution of Mean (n=100)](figures/chapter3/fig3_02.png)

Figure 3.02: Sampling distribution of the mean purchase amount, 1,000 samples of size 100

The result matches the theorem closely. The histogram of sample means forms a clear bell curve, approximately symmetric around its centre, in strong contrast to the right-skewed histogram of individual purchases in Figure 3.01. The mean of the 1,000 sample means is 9,271.83, which is very close to the overall mean of 9,263.97; the difference of about 8 is small relative to the spread of the sample means and is consistent with simulation variation. The standard deviation of the sample means, the standard error for samples of size 100, is 479.68. That figure is roughly one tenth of the individual standard deviation of 5,023.07, which is exactly the pattern the theorem predicts, since the square root of the sample size 100 is 10.

Table 3.05: Central Limit Theorem simulation results

| Item | Value |
|---|---:|
| Number of samples | 1,000 |
| Size of each sample | 100 |
| Mean of sample means | 9,271.83 |
| Standard deviation of sample means (standard error) | 479.68 |
| Overall mean of all 550,068 purchases | 9,263.97 |
| Standard deviation of individual purchases | 5,023.07 |

The author's interpretation is that sample averages form a bell curve, so the Central Limit Theorem works on this data. From 1,000 samples of size 100, the mean of the sample means is 9,272, very close to the overall mean of 9,264, with a standard error of about 480. Even though individual purchases are skewed, sample means are approximately normal, which justifies using confidence intervals. The practical meaning deserves emphasis. A manager who sampled only 100 purchases would typically estimate the average within a few hundred of the true value, because the standard error at that sample size is about 480. With the full dataset of 550,068 records, the standard error is far smaller still, which is why the confidence interval in the next section is so narrow. The simulation therefore does two jobs at once: it verifies the assumption behind the intervals, and it shows in concrete terms how averaging stabilises an estimate that is very variable at the level of individual purchases.

### 3.3.3 Q3. 95% confidence interval for the average purchase

The third question asks for the 95% confidence interval for the average purchase amount overall. The method was to calculate the interval from the sample mean, the standard error of the mean, and the t-distribution at the 95% confidence level, using all 550,068 purchase records. With a sample of this size, the t-distribution is practically identical to the normal distribution, and the interval takes the familiar form of the mean plus or minus roughly two standard errors.

The result is a mean purchase of 9,263.97 with a 95% confidence interval from 9,250.69 to 9,277.24. Rounded to whole numbers, the interval is 9,251 to 9,277. The interval is only about 27 wide in total, roughly plus or minus 13 around the mean. To put that precision in perspective, the margin of error of about 13 is about one seventh of one percent of the mean. Individual purchases vary by thousands, with a standard deviation of 5,023.07, yet the average of more than half a million purchases is known to within about 13. This is the law of large numbers in action, and it is the direct consequence of the sampling behaviour demonstrated in Section 3.3.2, extended from samples of 100 to the full dataset.

Table 3.06: 95% confidence interval for the overall average purchase

| Item | Value |
|---|---:|
| Number of purchase records | 550,068 |
| Mean purchase amount | 9,263.97 |
| 95% confidence interval, lower limit | 9,250.69 |
| 95% confidence interval, upper limit | 9,277.24 |
| Interval width | About 27 |
| Margin of error | About plus or minus 13 |

The author's interpretation is that the average purchase is stable and we can trust the range 9,251 to 9,277 with 95% confidence. The interval is very narrow, about plus or minus 13 around the mean of 9,264, because the dataset is very large with 550,068 records. The business can plan Black Friday sales using an expected average purchase of about 9,264. For revenue planning this is a strong result: uncertainty about the average purchase contributes almost nothing to forecast error, so management attention should go instead to forecasting the number of purchases, which is where the real uncertainty lies. One caution must accompany the precision. The interval measures sampling uncertainty within this dataset. It does not guarantee that a future sale period will have the same average, because customer mix, discount depth, product range and economic conditions can all change between periods. The correct reading is that the average for this sale period's purchase behaviour is known very precisely, and it is a sound planning anchor, not a promise about a different period.

### 3.3.4 Q4. Confidence intervals by gender, age group, marital status and city category

The fourth question asks how the average purchase differs by segment and which differences are real. The same 95% confidence interval calculation was applied within each segment: gender; the seven age groups; marital status; and city categories A, B and C. Means were compared by the size of the difference, which shows commercial importance, and by interval overlap, which shows whether sampling variation could explain it.

#### Gender

Male customers have a mean purchase of 9,437.53, with a 95% confidence interval from 9,422.02 to 9,453.03. Female customers have a mean purchase of 8,734.57, with an interval from 8,709.21 to 8,759.92. The difference between the means is about 703, which is large in commercial terms: on every purchase record, the male average is roughly 700 higher than the female average. The intervals do not come close to overlapping; the top of the female interval, 8,759.92, is far below the bottom of the male interval, 9,422.02. There is therefore no reasonable doubt that the difference is real within this dataset and not a sampling accident.

Table 3.07: Mean purchase and 95% confidence interval by gender

| Gender | Mean purchase | 95% CI lower | 95% CI upper |
|---|---:|---:|---:|
| Female (F) | 8,734.57 | 8,709.21 | 8,759.92 |
| Male (M) | 9,437.53 | 9,422.02 | 9,453.03 |

![Mean Purchase by Gender](figures/chapter3/fig3_03.png)

Figure 3.03: Mean purchase amount by gender

Figure 3.03 shows the same gap visually; the intervals are too narrow to see at this scale, which underlines how precisely each mean is estimated. High-value categories will find a more responsive audience among male customers, while bundles and spend thresholds can address the genuine gap in the female basket. Why the gap exists — product mix, category preferences or who the purchase is for — is considered in Section 3.4.4.

#### Age group

Average purchase rises with age through most of the range, reaches its highest level at age 51-55, and then eases slightly for the 55+ group. The youngest group, 0-17, has the lowest mean at 8,933.46, with an interval from 8,851.94 to 9,014.99. The 18-25 group averages 9,169.66 (9,138.41 to 9,200.92), the 26-35 group 9,252.69 (9,231.73 to 9,273.65), and the 36-45 group 9,331.35 (9,301.67 to 9,361.03). The 46-50 group dips slightly to 9,208.63 (9,163.08 to 9,254.17), before the 51-55 group reaches the highest mean of 9,534.81 (9,483.99 to 9,585.63). The 55+ group averages 9,336.28 (9,269.30 to 9,403.27), close to the 36-45 group.

Table 3.08: Mean purchase and 95% confidence interval by age group

| Age group | Mean purchase | 95% CI lower | 95% CI upper |
|---|---:|---:|---:|
| 0-17 | 8,933.46 | 8,851.94 | 9,014.99 |
| 18-25 | 9,169.66 | 9,138.41 | 9,200.92 |
| 26-35 | 9,252.69 | 9,231.73 | 9,273.65 |
| 36-45 | 9,331.35 | 9,301.67 | 9,361.03 |
| 46-50 | 9,208.63 | 9,163.08 | 9,254.17 |
| 51-55 | 9,534.81 | 9,483.99 | 9,585.63 |
| 55+ | 9,336.28 | 9,269.30 | 9,403.27 |

![Mean Purchase by Age Group](figures/chapter3/fig3_04.png)

Figure 3.04: Mean purchase amount by age group

The intervals allow the age pattern to be read with care. The 51-55 group is clearly the highest spender: its interval, 9,483.99 to 9,585.63, sits entirely above every other age group's interval, so its lead is real. The 0-17 group is clearly the lowest, with its interval below the others. In the middle of the range the picture is more gradual: neighbouring groups such as 26-35 and 36-45 have intervals that are separate but close, indicating small but real steps upward, while the dip at 46-50 relative to 36-45 and 55+ is modest. The total spread from the lowest group, 8,933.46, to the highest, 9,534.81, is about 601. Age therefore matters, but less sharply than gender or city category, and the commercially important message is the peak at 51-55 rather than a smooth ladder. Older customers in that band, who may have higher incomes and established households, are the strongest age segment for premium offers, while the youngest customers should be targeted with value and entry-level offers rather than high-ticket promotions.

#### Marital status

Marital status shows essentially no difference. Single customers, coded 0, have a mean purchase of 9,265.91 with an interval from 9,248.62 to 9,283.20. Married customers, coded 1, have a mean of 9,261.17 with an interval from 9,240.46 to 9,281.89. The difference between the means is less than 5, which is negligible against a mean of about 9,264, and the two intervals overlap almost completely. Both segment means are also almost identical to the overall mean of 9,263.97. By both tests used in this chapter — size of difference and interval overlap — marital status does not separate spending behaviour in this dataset.

Table 3.09: Mean purchase and 95% confidence interval by marital status

| Marital status | Mean purchase | 95% CI lower | 95% CI upper |
|---|---:|---:|---:|
| 0 (single) | 9,265.91 | 9,248.62 | 9,283.20 |
| 1 (married) | 9,261.17 | 9,240.46 | 9,281.89 |

This negative result is valuable: the Retailer should not build separate offers around marital status on the expectation that one group spends more. Gender, age and city category earn their place as segments; marital status does not. Without intervals, a manager might notice the single mean is 'higher' and invent a story for a difference of under 5 on a base of about 9,264, which is meaningless.

#### City category

City category shows the clearest ordering of any segment in this chapter. City A has the lowest mean purchase at 8,911.94, with an interval from 8,886.99 to 8,936.89. City B is in the middle at 9,151.30, with an interval from 9,131.10 to 9,171.50. City C is highest at 9,719.92, with an interval from 9,695.34 to 9,744.51. The steps between categories are large: City B averages about 239 more than City A, City C averages about 569 more than City B, and the total gap between City C and City A is about 808 per purchase record. None of the three intervals overlaps any other, so each step in the ordering is firmly established.

Table 3.10: Mean purchase and 95% confidence interval by city category

| City category | Mean purchase | 95% CI lower | 95% CI upper |
|---|---:|---:|---:|
| A | 8,911.94 | 8,886.99 | 8,936.89 |
| B | 9,151.30 | 9,131.10 | 9,171.50 |
| C | 9,719.92 | 9,695.34 | 9,744.51 |

The business implication is direct. City C locations should receive priority for premium stock, high-value category displays and the strongest Black Friday offers, because their customers demonstrably spend the most per purchase. City A locations, with the lowest average, are the natural focus for value messaging and entry-level price points, and for investigating whether assortment or local competition is holding the basket down. City B sits between the two on both spending and strategy. Because the intervals are narrow and separate, management does not need to hedge this allocation: the ordering C above B above A is one of the most certain findings in the chapter.

The author's interpretation of the segment analysis is that men and City C customers spend more, while marital status makes no difference. Men average 9,438 against 8,735 for women, and their confidence intervals do not overlap, so the difference is real. City C averages 9,720, above City B at 9,151 and City A at 8,912. Age 51-55 spends the most at 9,535 and age 0-17 the least at 8,933. Single customers at 9,266 and married customers at 9,261 spend almost the same, with fully overlapping intervals. In short, gender, city category and, to a lesser degree, age group are genuine spending segments for Black Friday targeting, while marital status is not.

## 3.4 Insights and Recommendations

### 3.4.1 Key insights with justification

The first insight is that most purchases are mid-range and few are very costly. The median purchase is 8,047, three quarters of purchases are below 12,054, and the maximum is 23,961, while the mean of 9,263.97 sits above the median because large purchases pull it upward. The recommendation is to plan offers around the mid-range basket: headline promotions, stock depth and staffing should serve the typical purchase first, with premium products as a smaller, deliberate layer rather than the centre of the Black Friday plan.

The second insight is that sample averages form a bell curve, so the Central Limit Theorem works on this data and confidence intervals are valid for this skewed purchase data. In 1,000 samples of size 100, the sample means centred on 9,271.83, close to the overall mean of 9,263.97, with a standard error of 479.68, and their histogram was approximately normal even though individual purchases are right-skewed. The recommendation is methodological: management can trust interval-based comparisons of segment averages in this dataset, because the assumption behind them has been demonstrated on the Retailer's own data rather than merely assumed.

The third insight is that the average purchase is stable: the 95% confidence interval is 9,251 to 9,277 around a mean of 9,264. The recommendation is to use about 9,264 per purchase record for revenue planning. Because the interval is only about plus or minus 13 wide, forecast risk comes from predicting how many purchases will occur, not from uncertainty about the average value of each purchase.

The fourth insight is that men spend more than women, 9,437.53 against 8,734.57, a difference of about 703 with completely non-overlapping intervals. The recommendation is to target high-value categories to men, where the average basket already supports them, and to design offers that raise women's basket size, such as bundles and spend thresholds, rather than assuming the gap cannot be moved.

The fifth insight is that City C spends the most at 9,719.92, then City B at 9,151.30, then City A at 8,911.94, with no overlap between any pair of intervals. The recommendation is to prioritise premium stock and the strongest offers in City C, use balanced offers in City B, and lead with value messaging in City A while investigating why its basket is lowest.

The sixth insight combines the remaining two segments. Age 51-55 spends the most at 9,534.81 and age 0-17 the least at 8,933.46, so premium offers should include the 51-55 group prominently and value offers should serve the youngest customers. Marital status makes no difference — single 9,265.91 against married 9,261.17, with almost fully overlapping intervals — so offers should not be segmented by marital status.

Table 3.11: Summary of insights and recommendations

| Insight | Evidence | Recommendation |
|---|---|---|
| Most purchases are mid-range, few very costly | Median 8,047; 75% below 12,054; max 23,961 | Plan offers around the mid-range basket |
| Sample averages form a bell curve; CLT works | 1,000 samples of 100; mean of means 9,271.83; SE 479.68 | Trust confidence intervals for segment comparisons |
| Average purchase is stable | Mean 9,263.97; 95% CI 9,251 to 9,277 | Use about 9,264 for revenue planning |
| Men spend more than women | 9,437.53 vs 8,734.57; intervals do not overlap | Target high-value categories to men; raise women's basket with bundles and thresholds |
| City C spends most, then B, then A | 9,719.92 vs 9,151.30 vs 8,911.94; no overlap | Prioritise premium stock and offers in City C; value messaging in City A |
| Age 51-55 spends most; marital status no difference | 51-55 mean 9,534.81; single 9,265.91 vs married 9,261.17 | Include 51-55 in premium targeting; do not segment by marital status |

### 3.4.2 Implications for the business

The implications follow from the contrast between what is precisely known and what is not. The average purchase and segment orderings are known very precisely, so management should act on them: allocate premium stock towards City C, aim high-value categories at male and 51-55 customers, build the core offer around the mid-range basket, and drop marital status as a targeting dimension. The analysis does not show how many purchases the next period will bring or what profit each carries; those need other data. Its contribution is to remove guesswork about the value and segment pattern of the average purchase.

### 3.4.3 Limitations

Several limitations must be kept in mind. First, the dataset covers one sale period, so the averages describe Black Friday behaviour and may not transfer to ordinary trading or to a future sale with different discounts. Second, each row is a purchase record rather than a unique customer, so frequent buyers carry more weight and the figures are averages per record, not per person. Third, purchase amount alone does not show profit or product mix effects: a segment with a higher average purchase is not automatically the most profitable segment if its purchases carry heavier discounts or lower margins. Fourth, the segment comparisons are one variable at a time. Gender, age and city category may be entangled — for example, City C may have a different age or gender mix — and this chapter does not separate those influences; that requires a multivariable model of the kind built in Chapter 5. Fifth, with such a large dataset, even very small differences produce non-overlapping intervals, so statistical reality must still be weighed against commercial size, as was done for the negligible marital-status difference. Finally, the confidence intervals quantify sampling uncertainty only; they do not capture changes in customer behaviour between periods.

### 3.4.4 Alternative explanations

An alternative explanation for the gender and city gaps is product mix rather than spending willingness. If male customers and City C customers buy more from high-priced categories during the sale, their average purchase will be higher even if, category by category, they spend no more than anyone else. The recommendation to target high-value categories to those segments still follows, but the interpretation changes: the Retailer would be following category demand, not a general readiness to spend. A second alternative is that the purchase record structure drives part of the pattern. If some segments split their buying into more, smaller records while others consolidate into fewer, larger records, averages per record will differ even when total spend per customer is similar. A third alternative concerns the age peak at 51-55: it may reflect household and income circumstances of that life stage during this particular sale, such as buying for family members, rather than a permanent property of the age group. These alternatives do not overturn the measured differences, which the intervals establish firmly, but they warn against over-interpreting the reasons behind them and point to follow-up analysis by product category and per customer.

### 3.4.5 Key learnings, methodology and tools

The key learning of this chapter is that inferential statistics turns a large, skewed transaction dataset into precise, decision-ready estimates. The distribution analysis showed that most purchases are mid-range, with a median of 8,047 and a right-skewed tail up to 23,961. The simulation showed that sample averages form a bell curve, confirming the Central Limit Theorem on this data, with a standard error of about 480 for samples of 100. The overall confidence interval showed that the average purchase is stable at about 9,264, within 9,251 to 9,277 at 95% confidence. The segment intervals showed which differences are real — men and City C customers spend more, age 51-55 spends the most — and which are not, since marital status makes no difference.

The methodology was the Central Limit Theorem, sampling distributions and 95% confidence intervals for a mean, implemented in a Python notebook in Google Colab using pandas for grouping and descriptive statistics, NumPy for the sampling simulation, SciPy for standard error and t-distribution intervals, and Matplotlib and Seaborn for the histogram, sampling-distribution and segment bar charts. The chapter aligns with the inferential statistics part of the course: it moves beyond describing the observed data to estimating underlying averages with stated uncertainty. It also prepares the ground for Chapter 4, where group differences of the kind compared here by interval overlap are tested formally with hypothesis tests, and for Chapter 5, where several variables are modelled together. For the Retailer, the practical conclusion is simple. Plan Black Friday around a mid-range basket and an average purchase of about 9,264; direct premium stock and high-value offers towards City C, male customers and the 51-55 age group; work to raise the female and City A basket; and do not spend effort segmenting by marital status, because the evidence shows it makes no difference.
