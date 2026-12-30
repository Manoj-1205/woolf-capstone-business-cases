# Chapter 2: Descriptive Statistics and Probability for Customer Profiling at a Fitness Equipment Company

## 2.1 Problem Description

### 2.1.1 Business background

A Fitness Equipment Company sells treadmills to individual customers who differ in age, income, education, exercise habits and seriousness about running. The company offers three treadmill models, identified in this chapter by their product codes KP281, KP481 and KP781. The three models are not bought by the same kind of customer in the same proportions. One model is bought by many customers, another by fewer, and the most advanced model by the smallest group. If the company treats every customer in the same way, it will show the wrong product to many people: a basic model to a serious runner who needs performance and durability, or a premium model to a customer whose budget and usage do not justify it. The business problem in this chapter is therefore a customer-profiling problem. Before recommending how each model should be marketed, it is necessary to describe who bought each model, how the buyers differ, and how strongly customer characteristics are related to the product purchased.

Profiling matters because a treadmill is not a small, everyday purchase. It is a durable product that a customer expects to use for years, and the right model depends on how often the customer exercises, how fit the customer is, how many miles the customer expects to run, and how much the customer can afford. A customer who runs occasionally for general health has different needs from a customer who trains almost every day. Descriptive statistics allow these differences to be measured rather than guessed. Probability then adds a second, practical tool: given a customer profile, such as income above the median, what is the probability that the customer bought a particular model? That kind of conditional probability helps a sales team decide which model to show first.

### 2.1.2 Objective of the analysis

The objective of this analysis is to profile the buyers of the three treadmill models KP281, KP481 and KP781 using descriptive statistics and probability, and to turn that profile into targeting recommendations. The analysis is designed to support three practical decisions. First, it should show the sales mix between the three models, so that the company knows which model is the volume product and which is the niche product. Second, it should show how buyers differ by age, income, education, usage, fitness, miles run, gender and marital status, so that marketing for each model can be aimed at the right audience with the right message. Third, it should estimate purchase probability for simple customer profiles, so that a salesperson meeting a new customer has an evidence-based starting point for which model to present first.

### 2.1.3 Dataset description

The dataset contains 180 customers. Each row represents one customer who purchased one of the three treadmill models. Of these customers, 80 purchased KP281, 60 purchased KP481 and 40 purchased KP781. For each customer, the dataset records the product purchased, age, gender, years of education, marital status, expected usage in days per week, self-rated fitness, income, and expected miles run per week. The dataset is small enough to understand in detail, but large enough for group averages, percentages, correlations and conditional probabilities to show clear patterns. Because every customer in the dataset has already purchased a treadmill, the analysis describes buyers rather than the general public. That distinction is important when the results are used for targeting, and it is discussed again in the limitations in Section 2.4.

Table 2.01: Dataset overview for the Fitness Equipment Company customer data

| Item | Value |
|---|---:|
| Total customers | 180 |
| KP281 customers | 80 |
| KP481 customers | 60 |
| KP781 customers | 40 |
| Columns | 9 |
| Male customers | 104 |
| Female customers | 76 |
| Partnered customers | 107 |
| Single customers | 73 |

Table 2.02: Columns in the customer dataset

| Column | Meaning | Main use in this chapter |
|---|---|---|
| `Product` | Treadmill model purchased: KP281, KP481 or KP781 | Sales mix and grouping variable |
| `Age` | Age of the customer in years | Age profile by product |
| `Gender` | Female or Male | Gender mix by product |
| `Education` | Years of education | Education profile and correlation with income |
| `MaritalStatus` | Single or Partnered | Marital-status mix by product |
| `Usage` | Expected treadmill usage, days per week | Seriousness of use by product |
| `Fitness` | Self-rated fitness level | Fitness profile and correlation with miles |
| `Income` | Annual income of the customer | Affordability and premium targeting |
| `Miles` | Expected miles run per week | Running volume by product |

### 2.1.4 Overall customer profile and data quality

All 180 records are complete. Every column has 180 non-null values, so there are no missing values to remove or impute, and every percentage and average in this chapter is calculated on the full set of customers. The overall customer is young: the mean age is 28.79 years, the median age is 26 years, and ages range from 18 to 50 years. Mean education is 15.57 years, with a median of 16 years. Mean expected usage is 3.46 days per week, mean self-rated fitness is 3.31, mean income is 53,720 with a median of 50,597, and mean expected running is 103.19 miles per week with a median of 94 miles. Income ranges widely, from 29,562 to 104,581, and miles range from 21 to 360 per week. This wide spread is itself informative: the customer base contains both occasional exercisers and very serious runners, and the analysis must check whether those different kinds of customers bought different models.

Table 2.03: Summary statistics for numeric variables, all 180 customers

| Variable | Mean | Median | Std. dev. | Minimum | Maximum |
|---|---:|---:|---:|---:|---:|
| Age (years) | 28.79 | 26.00 | 6.94 | 18 | 50 |
| Education (years) | 15.57 | 16.00 | 1.62 | 12 | 21 |
| Usage (days/week) | 3.46 | 3.00 | 1.08 | 2 | 7 |
| Fitness (self-rated) | 3.31 | 3.00 | 0.96 | 1 | 5 |
| Income | 53,720 | 50,597 | 16,507 | 29,562 | 104,581 |
| Miles (per week) | 103.19 | 94.00 | 51.86 | 21 | 360 |

The mean income of 53,720 is higher than the median income of 50,597, which shows that a smaller number of high-income customers pull the average upward. The same pattern appears for miles, where the mean of 103.19 is above the median of 94. This is an early hint that a distinct group of high-income, high-mileage customers exists inside the data. The product-wise analysis in Section 2.3 shows that this group is concentrated in the KP781 buyers. A further data-quality point is that usage, fitness and miles are customer-reported expectations rather than measured behaviour after purchase. They describe how customers see themselves at the time of purchase. That is useful for profiling and targeting, but it should not be read as proof of how the treadmills were actually used later.

## 2.2 Business Questions

### 2.2.1 Questions to be answered

The analysis answers the following five business questions:

1. How many customers bought each product, and what is the sales mix between KP281, KP481 and KP781?
2. What is the customer profile for each product in terms of age, education, income, usage, fitness and miles?
3. How do gender and marital status differ by product?
4. What are the correlations between the numeric variables, and which relationships are strong?
5. What is the conditional probability of buying a product given a customer profile, such as income above the median or age below 30?

### 2.2.2 Significance of the questions

The significance of these questions is that each one corresponds to a decision the Fitness Equipment Company must make. The sales mix shows where volume and where margin are likely to come from. A model bought by 44.4% of customers needs availability, visibility and a message aimed at the mainstream buyer. A model bought by 22.2% of customers needs a more focused message aimed at the smaller group that values it. Treating the premium model as though it were the volume product would waste marketing effort, while treating the volume product as a niche would under-serve the largest group of buyers.

The customer profile by product shows what actually separates the buyers. If age separated the groups, the company could target by age. If income and running seriousness separate the groups, the company should target by affordability and training needs instead. The gender and marital-status analysis performs the same check for demographic variables: it shows which demographic factors are useful for targeting and which are not. A variable that looks similar across all three products cannot help a salesperson decide which model to show, however easy it is to observe.

Correlation answers a different kind of question. It shows which customer characteristics move together, regardless of product. If fit people run more miles and use the treadmill more days, then fitness, usage and miles describe one underlying type of customer: the serious runner. That understanding helps the company write honest marketing messages and design product features, because it shows which needs arrive together. Finally, conditional probability converts the profile into a decision rule. A statement such as "among customers with income above the median, 38.9% bought KP781" can be used directly at the point of sale, while an unconditional statement such as "22.2% of all customers bought KP781" cannot distinguish one customer from another.

### 2.2.3 Methodology and approach

The methodology used in this chapter is descriptive statistics supported by elementary probability. The work was carried out in a Python notebook in Google Colab. The main libraries were pandas for data loading, grouping, cross-tabulation and correlation; NumPy for numerical support; and Matplotlib and Seaborn for charts. The notebook was run by the author, and the charts and numerical outputs reproduced in this chapter come from that run.

The method follows the type of each variable. The product mix was summarised with counts and percentages. Numeric variables were summarised overall and by product using the mean, median and standard deviation, because the mean shows the centre, the median shows the typical customer without distortion from extreme values, and the standard deviation shows how spread out each group is. Box plots were used to compare the distribution of age, income, usage, fitness and miles across the three products, because a box plot shows the centre, spread and extreme values of each group in one picture. Gender and marital status were compared with cross-tabulations expressed as row percentages, so that each product group could be compared fairly despite the groups having different sizes. Relationships between numeric variables were measured with the Pearson correlation coefficient and displayed in a correlation heatmap. Conditional probability was calculated directly from the data as the proportion of customers with a given profile who bought a given product, which is the empirical form of P(Product | profile).

### 2.2.4 Alignment with the course structure

This case aligns with the descriptive statistics and probability part of the course. It uses the core tools of that module in a business setting: frequency counts and percentages for categorical variables, measures of centre and spread for numeric variables, group-wise summaries for comparison, cross-tabulation for two categorical variables, correlation for two numeric variables, and conditional probability for updating a purchase probability when customer information is known. It also demonstrates an important principle carried forward from Chapter 1: the summary must match the question. Percentages are needed when groups have different sizes, medians are needed when extreme values pull the mean, and conditional probability is needed when the question is about a specific customer profile rather than customers in general. Later chapters build on this foundation: confidence intervals in Chapter 3 ask how precise an average is, hypothesis testing in Chapter 4 asks whether a group difference is statistically significant, and linear regression in Chapter 5 predicts an outcome from several variables together.

### 2.2.5 Real-life applications

In real life, the results of a profiling analysis of this kind would be used in store layout, sales training, advertising and product planning. A store could place KP281 where mainstream customers first look, because it is the volume product, and present KP781 with performance and durability information for serious runners. A sales team could be trained to ask about weekly running and training goals, not only about budget, because usage and miles separate the premium buyers so clearly. A marketing team could correct an imbalance in who is reached by premium-model advertising if one gender is under-represented among premium buyers. A product team could use the correlation results to understand that fitness, usage and miles arrive together, so features that support frequent, high-mileage training matter most to the customers most likely to buy the premium model. The conditional-probability results give the simplest possible targeting rule: when a customer's income is known to be above the median, show the premium model first.

## 2.3 Analysis

### 2.3.1 Q1. How many customers bought each product?

The first question asks for the sales mix between the three treadmill models. The method was to count the values in the `Product` column and convert those counts into percentages of the 180 customers. The result shows a clear ordering. KP281 was bought by 80 customers, which is 44.4% of all buyers. KP481 was bought by 60 customers, which is 33.3%. KP781 was bought by 40 customers, which is 22.2%. The three models therefore form a descending staircase: the basic model sells the most, the middle model sells less, and the premium model sells the least.

Table 2.04: Customers by product

| Product | Customers | Share of customers |
|---|---:|---:|
| KP281 | 80 | 44.4% |
| KP481 | 60 | 33.3% |
| KP781 | 40 | 22.2% |
| Total | 180 | 100.0% |

![Customers by Product](figures/chapter2/fig2_01.png)

Figure 2.01: Number of customers who purchased each treadmill model

The author's interpretation is that KP281 is the popular basic model and KP781 is the premium model. KP281, with 80 customers and 44.4% of sales, is the volume product: it is the model the typical customer buys. KP781, with 40 customers and 22.2% of sales, is bought by a smaller group, which is the expected pattern for a premium product that costs more and serves more demanding needs. KP481 sits between them with 60 customers and 33.3% of sales. This ordering matters for every later question in the chapter. Because the groups have different sizes, all later comparisons between products use percentages, averages or medians rather than raw counts. It also sets the baseline probabilities for Section 2.3.5: before anything is known about a customer, the probability that the customer bought KP781 is 22.2%, and any useful customer profile must improve on that baseline to be worth using for targeting.

### 2.3.2 Q2. Customer profile by product: age, education, income, usage, fitness and miles

The second question asks how the buyers of each model differ. The method was to group the customers by product and calculate the mean, median and standard deviation of age, education, usage, fitness, income and miles within each group. Box plots were then drawn for age, income, usage, fitness and miles so that the full distribution of each group, not only its average, could be compared. The result is one of the clearest patterns in the chapter: KP281 and KP481 buyers look very similar to each other, while KP781 buyers are different on almost every variable except age.

Table 2.05: Mean customer profile by product

| Product | Age | Education | Usage (days/week) | Fitness | Income | Miles/week |
|---|---:|---:|---:|---:|---:|---:|
| KP281 | 28.6 | 15.0 | 3.1 | 3.0 | 46,418 | 83 |
| KP481 | 28.9 | 15.1 | 3.1 | 2.9 | 48,974 | 88 |
| KP781 | 29.1 | 17.3 | 4.8 | 4.6 | 75,442 | 167 |

Table 2.06: Median customer profile by product

| Product | Age | Education | Usage (days/week) | Fitness | Income | Miles/week |
|---|---:|---:|---:|---:|---:|---:|
| KP281 | 26 | 16 | 3 | 3 | 46,617 | 85 |
| KP481 | 26 | 16 | 3 | 3 | 49,460 | 85 |
| KP781 | 27 | 18 | 5 | 5 | 76,569 | 160 |

Age does not separate the buyers. Mean age is 28.6 years for KP281, 28.9 years for KP481 and 29.1 years for KP781, a difference of only half a year between the basic and premium groups. Median age tells the same story: 26, 26 and 27 years. A salesperson therefore cannot decide which model to show by looking at a customer's age, and advertising targeted by age would not separate premium buyers from other buyers. This negative result is useful, because it prevents the company from spending effort on a targeting variable that does not work.

Income separates the buyers strongly. Mean income is 46,418 for KP281 buyers and 48,974 for KP481 buyers, but 75,442 for KP781 buyers. The premium group's mean income is therefore about 62% higher than the KP281 group's and about 54% higher than the KP481 group's. The medians confirm that this is not caused by a few extreme values: median income is 46,617 for KP281, 49,460 for KP481 and 76,569 for KP781. Education moves in the same direction. Mean education is 15.0 years for KP281 and 15.1 years for KP481, compared with 17.3 years for KP781, and the median KP781 buyer has 18 years of education against 16 years for the other two groups. Section 2.3.4 shows that education and income are themselves correlated, so these two differences are connected rather than independent.

Usage, fitness and miles separate the buyers just as strongly, and they describe how seriously the customer runs. KP281 and KP481 buyers expect to use the treadmill about 3.1 days per week, rate their fitness at about 3.0 and 2.9, and expect to run about 83 and 88 miles per week. KP781 buyers expect to use the treadmill 4.8 days per week, rate their fitness at 4.6, and expect to run about 167 miles per week, roughly double the mileage of the other two groups. The medians are equally clear: the typical KP781 buyer uses the treadmill 5 days a week, rates fitness at 5, and runs 160 miles a week, against 3 days, fitness 3 and 85 miles for the typical KP281 or KP481 buyer.

![Age by Product](figures/chapter2/fig2_02.png)

Figure 2.02: Distribution of customer age by treadmill model

![Income by Product](figures/chapter2/fig2_03.png)

Figure 2.03: Distribution of customer income by treadmill model

![Usage by Product](figures/chapter2/fig2_04.png)

Figure 2.04: Distribution of expected weekly usage by treadmill model

![Fitness by Product](figures/chapter2/fig2_05.png)

Figure 2.05: Distribution of self-rated fitness by treadmill model

![Miles by Product](figures/chapter2/fig2_06.png)

Figure 2.06: Distribution of expected weekly miles by treadmill model

The box plots confirm the tables. The age boxes for the three products sit at almost the same height with similar spread, while the income, usage, fitness and miles boxes for KP781 sit clearly above those for KP281 and KP481. The KP781 income distribution is also more spread out, with a standard deviation of about 18,506 compared with about 9,076 for KP281 and 8,654 for KP481, which means the premium group contains a wider range of incomes even though its centre is much higher. The author's interpretation is that KP781 buyers are rich and serious runners. Their average income of about 75,442 is much higher than that of the other buyers, they use the treadmill 4.8 days per week, they rate their fitness 4.6, and they run about 167 miles per week. Age, at about 29 years for all three groups, does not separate the buyers; income and running seriousness do. The practical meaning is that the premium model should be marketed on performance, durability and training support for serious runners who can afford it, while the basic and middle models serve customers with more moderate budgets and exercise habits.

### 2.3.3 Q3. Gender and marital status by product

The third question asks whether demographic characteristics differ by product. The method was to cross-tabulate product against gender and product against marital status, expressing each row as percentages so that the three product groups could be compared fairly despite their different sizes. The two variables give opposite answers. Gender differs sharply for the premium model, while marital status is almost identical across all three models.

Table 2.07: Gender mix by product (row percentages)

| Product | Female | Male |
|---|---:|---:|
| KP281 | 50.0% | 50.0% |
| KP481 | 48.3% | 51.7% |
| KP781 | 17.5% | 82.5% |

KP281 buyers are split exactly evenly, 50.0% female and 50.0% male. KP481 buyers are almost evenly split, 48.3% female and 51.7% male. KP781 buyers are very different: only 17.5% are female and 82.5% are male. In counts, that is 7 women and 33 men among the 40 premium buyers. The premium model is therefore bought mostly by men in this dataset, even though women buy the basic and middle models at the same rate as men. The author's interpretation is that KP781 is mostly bought by men, and the company should target women also for KP781, for example with women-focused marketing for the premium model. The data cannot by itself explain why fewer women bought the premium model. It may reflect who the current marketing reaches, who feels the premium message is aimed at them, or differences in the customer base that visited the store. What the data does show is the size of the opportunity: women are half of the KP281 and KP481 buyers, so there is no general lack of female customers; the gap is specific to the premium model.

Table 2.08: Marital-status mix by product (row percentages)

| Product | Partnered | Single |
|---|---:|---:|
| KP281 | 60.0% | 40.0% |
| KP481 | 60.0% | 40.0% |
| KP781 | 57.5% | 42.5% |

Marital status does not separate the buyers. Partnered customers form 60.0% of KP281 buyers, 60.0% of KP481 buyers and 57.5% of KP781 buyers, with single customers forming the remaining 40.0%, 40.0% and 42.5%. These differences are too small to guide targeting. A salesperson gains almost no information about which model a customer will buy from knowing whether the customer is single or partnered. Together with the age result in Section 2.3.2, this gives the company a clear list of variables that do not work for targeting, age and marital status, and a clear list of variables that do, income, usage, fitness, miles and, for the premium model, gender.

### 2.3.4 Q4. Correlations between numeric variables

The fourth question asks which numeric characteristics move together across all 180 customers. The method was to calculate the Pearson correlation coefficient for every pair of numeric variables and display the results in a table and a heatmap. A correlation near +1 means the two variables rise together strongly, a correlation near 0 means there is little linear relationship, and a correlation near -1 would mean one rises as the other falls. All the important correlations in this dataset are positive.

Table 2.09: Correlation matrix for numeric variables

| Variable | Age | Education | Usage | Fitness | Income | Miles |
|---|---:|---:|---:|---:|---:|---:|
| Age | 1.000 | 0.280 | 0.015 | 0.061 | 0.513 | 0.037 |
| Education | 0.280 | 1.000 | 0.395 | 0.411 | 0.626 | 0.307 |
| Usage | 0.015 | 0.395 | 1.000 | 0.669 | 0.520 | 0.759 |
| Fitness | 0.061 | 0.411 | 0.669 | 1.000 | 0.535 | 0.786 |
| Income | 0.513 | 0.626 | 0.520 | 0.535 | 1.000 | 0.543 |
| Miles | 0.037 | 0.307 | 0.759 | 0.786 | 0.543 | 1.000 |

![Correlation Heatmap](figures/chapter2/fig2_07.png)

Figure 2.07: Correlation heatmap for age, education, usage, fitness, income and miles

The strongest relationship is between fitness and miles, with a correlation of 0.786. Customers who rate their fitness higher expect to run many more miles per week. The second strongest is between usage and miles, at 0.759: customers who expect to use the treadmill more days per week also expect to run more miles. Usage and fitness are also strongly related, at 0.669. These three correlations describe one connected pattern rather than three separate facts. Fitness, usage and miles are three views of the same customer type, the serious runner, which is exactly the profile found among KP781 buyers in Section 2.3.2.

Income is moderately related to several variables. Education and income correlate at 0.626, which is expected: more years of education are associated with higher income, and this helps explain why KP781 buyers are higher on both. Age and income correlate at 0.513, so older customers in this dataset tend to earn more, even though age itself does not separate the product groups. Income also correlates with miles at 0.543, with fitness at 0.535 and with usage at 0.520. These moderate correlations mean that higher-income customers also tend to be more serious runners in this dataset, which is why income works so well as a targeting signal for the premium model: it points towards customers who both can afford KP781 and have the training needs that justify it. Age, by contrast, has almost no correlation with usage (0.015), fitness (0.061) or miles (0.037), confirming again that age says little about how seriously a customer runs.

The author's interpretation is that fit people run more and use the treadmill more days. Fitness and miles have a strong correlation of 0.79, and usage and miles a correlation of 0.76, while education and income move together at 0.63 and age and income moderately at 0.51. Serious, fit runners are therefore the natural customers for a high-end treadmill. One caution belongs with every correlation in this section: correlation shows that variables move together, not that one causes the other. Running more miles may make a person fitter, being fit may make a person run more miles, and both may reflect an underlying commitment to training. For targeting, the direction of causation does not need to be settled; the company only needs to know that these characteristics arrive together in the same customers.

### 2.3.5 Q5. Conditional probability: probability of a product given a customer profile

The fifth question asks how purchase probability changes when something is known about the customer. The method was to calculate conditional probability directly from the data: among the customers who match a profile, what proportion bought a given product? Two profiles were examined. The first is income above the median, tested against buying the premium model KP781. The second is age below 30, tested against buying the basic model KP281. These two examples were chosen because Section 2.3.2 suggested income should be a strong signal and age should be a weak one, and conditional probability is the tool that measures that difference in a form a sales team can use.

Table 2.10: Conditional probabilities for selected customer profiles

| Profile | Customers matching profile | Probability | Overall probability | Interpretation |
|---|---:|---:|---:|---|
| P(KP781 \| Income > median) | 90 | 0.389 | 0.222 | Almost double the overall rate |
| P(KP281 \| Age < 30) | 113 | 0.469 | 0.444 | Almost the same as overall |

The median income in the dataset is 50,597, and 90 customers have income above that median. Among those 90 customers, the probability of having bought KP781 is 0.389, or 38.9%. The overall probability of buying KP781, before anything is known about the customer, is 22.2%. Knowing that a customer's income is above the median therefore raises the premium-model probability from 22.2% to 38.9%, an increase of 16.7 percentage points, or almost double in relative terms. This is the quantitative form of the profile result in Section 2.3.2: premium buyers are concentrated among higher-income customers, so income information genuinely improves the prediction.

The age profile gives the opposite result. There are 113 customers aged below 30, and among them the probability of having bought KP281 is 0.469, or 46.9%. The overall probability of buying KP281 is 44.4%. Knowing that a customer is below 30 therefore changes the basic-model probability by only 2.5 percentage points, which is too small to guide a sales conversation. This confirms with probability what the group means already showed: age does not separate the buyers.

The author's interpretation is that conditional probability helps targeting, and the shop should show KP781 to high-income customers first. If a customer's income is above the median, the probability of buying KP781 is 38.9%, almost double the overall 22.2%, while age below 30 gives a 46.9% chance of KP281, almost the same as overall, so age is not a strong targeting signal. Two cautions apply. First, 38.9% is still less than half, so most above-median-income customers bought KP281 or KP481; income improves the guess but does not make it certain, and the salesperson should still ask about training needs. Second, these probabilities are calculated from customers who already purchased. They estimate which model a buyer with a given profile chose, not the probability that a person walking into the store will buy anything at all.

## 2.4 Insights and Recommendations

### 2.4.1 Key insights with justification

The first insight is that KP281 is the popular basic model and KP781 is the premium model. KP281 was bought by 80 customers, 44.4% of all buyers, while KP781 was bought by 40 customers, 22.2%, with KP481 between them at 60 customers and 33.3%. The recommendation is to keep KP281 as the volume product, with the widest availability and the most visible placement, and to present KP781 as a focused premium offer rather than expecting it to match KP281 in volume.

The second insight is that KP781 buyers are rich and serious runners. Their mean income is about 75,442, compared with 46,418 for KP281 and 48,974 for KP481. They expect to use the treadmill 4.8 days per week, rate their fitness 4.6, and expect to run about 167 miles per week, roughly double the mileage of the other groups. They also have more education, 17.3 years on average. The recommendation is to market KP781 on performance, durability and support for serious training, because those are the needs its buyers actually have, and to aim that message at customers whose income makes the premium price realistic.

The third insight is that KP781 is mostly bought by men, and women should be targeted also. Women form 50.0% of KP281 buyers and 48.3% of KP481 buyers, but only 17.5% of KP781 buyers. The gap is specific to the premium model, not a general absence of female customers. The recommendation is women-focused marketing for the premium model, showing serious female runners and speaking to their training needs, so that the company does not leave half of its customer base under-served at the premium level.

The fourth insight is that fit people run more and use the treadmill more days. Fitness and miles correlate at 0.786, usage and miles at 0.759, and usage and fitness at 0.669. Education and income also move together at 0.626, and age and income moderately at 0.513. The recommendation is to treat fitness, usage and miles as one serious-runner profile when writing messages and training sales staff: a customer who mentions frequent training or high weekly mileage is describing the premium buyer's pattern, whatever model the customer first asked about.

The fifth insight is that the company should show KP781 to high-income customers first. Among customers with income above the median of 50,597, the probability of buying KP781 is 38.9%, almost double the overall rate of 22.2%. By contrast, age below 30 changes the KP281 probability only from 44.4% to 46.9%, and marital status and age barely differ across products. The recommendation is a simple, evidence-based sales rule: use income and training seriousness to decide which model to present first, and do not use age or marital status for that decision.

Table 2.11: Summary of insights and recommendations

| Insight | Evidence | Recommendation |
|---|---|---|
| KP281 is the popular basic model; KP781 is premium | 44.4% vs 22.2% of buyers | Keep KP281 as volume product; focused premium offer for KP781 |
| KP781 buyers are rich and serious runners | Income 75,442; usage 4.8; fitness 4.6; miles 167 | Market KP781 on performance and durability for serious runners |
| KP781 is mostly bought by men | 82.5% male vs about 50% for other models | Target women also with premium-model marketing |
| Fit people run more and use treadmill more days | Fitness–miles 0.786; usage–miles 0.759 | Treat fitness, usage and miles as one serious-runner profile |
| Show KP781 to high-income customers first | P(KP781 \| income > median) = 38.9% vs 22.2% overall | Use income and training needs, not age or marital status, for targeting |

### 2.4.2 Implications for the business

The implications follow from the difference between the volume product and the premium product. KP281 and KP481 buyers are similar to each other on almost every measure: income around 46,418 to 48,974, usage about 3.1 days per week, fitness about 3.0, and miles around 83 to 88 per week. The company should therefore not expect a sharply different message to separate KP281 from KP481 buyers on demographic grounds; the choice between those two models is more likely to turn on price, features and personal preference at the point of sale. KP781 buyers are a genuinely different segment, and the business implication is that premium growth depends on reaching serious, higher-income runners, including the women in that group whom current premium sales largely miss.

There is also an implication for how the company collects and uses customer information. The variables that predict the premium purchase, income, usage, fitness and miles, are exactly the variables a good sales conversation can uncover by asking about training routine and budget. The variables that do not predict it, age and marital status, are the ones that are easiest to observe but least useful. Training staff to ask two or three questions about weekly running would do more for correct product matching than any demographic targeting rule based on age.

### 2.4.3 Limitations

Several limitations must be kept in mind. First, the dataset contains only 180 customers, and the premium group contains only 40. Percentages such as the 17.5% female share of KP781 buyers rest on 7 women, so a small number of additional customers could change that percentage noticeably. Second, every customer in the dataset already bought a treadmill. The analysis therefore profiles buyers and estimates which model a buyer chose; it cannot estimate how many people considered buying and did not, or what would persuade a non-buyer. Third, usage, fitness and miles are self-reported expectations at the time of purchase, not measured behaviour afterwards. Customers may overstate their intended training, and the premium buyers' high figures may partly reflect how they wish to see themselves. Fourth, the analysis is descriptive. It shows that KP781 buyers have higher income and run more, but it does not prove that raising a customer's income or mileage would cause a premium purchase, and it does not control for other explanations such as store location, salesperson behaviour, price promotions or the models available on the day. Fifth, income is a single figure with no information about household size, existing commitments or financing, all of which affect what a customer can afford. These limitations do not remove the value of the profile, but they mean the recommendations should be tested in practice, for example by trying women-focused premium marketing and measuring whether the female share of KP781 buyers rises.

### 2.4.4 Alternative explanations

An alternative explanation for the premium profile is that the direction of influence runs from the sales process to the recorded characteristics, rather than from the customer to the product. For example, if sales staff already show KP781 mainly to customers who look affluent or athletic, then the dataset would record exactly the pattern found here even if other customers would also have bought the premium model when offered it. The low female share of KP781 buyers could have the same explanation: women may be shown the premium model less often, rather than wanting it less. This alternative does not contradict the author's recommendations; it strengthens the case for showing KP781 more widely, including to women and to serious runners whose income is not yet known, and then measuring the result. A second alternative explanation concerns self-reported fitness and miles. Premium buyers may describe themselves as fitter and higher-mileage partly to justify an expensive purchase. If so, the true behavioural gap between groups is smaller than the reported gap, although the income gap, which is harder to exaggerate in the same way, would still separate the groups. A third alternative is that education, income and serious running are all connected to a broader lifestyle pattern, so no single variable is the cause. The correlation results support this reading, since income correlates moderately with education, fitness, usage and miles at the same time.

### 2.4.5 Key learnings, methodology and tools

The key learning of this chapter is that descriptive statistics, used carefully, can turn a small customer dataset into a clear business profile. Counts and percentages revealed the sales mix. Group means and medians revealed that KP781 buyers differ from other buyers in income, education, usage, fitness and miles, but not in age. Cross-tabulations revealed that gender differs sharply for the premium model while marital status does not differ at all. Correlation revealed that fitness, usage and miles form one serious-runner pattern, and that education and income move together. Conditional probability converted the profile into a usable targeting rule: income above the median almost doubles the probability of a premium purchase, from 22.2% to 38.9%, while age below 30 barely changes the probability of a basic-model purchase.

The methodology was descriptive statistics and elementary probability in a Python notebook in Google Colab, using pandas for grouping, cross-tabulation and correlation, NumPy for numerical support, and Matplotlib and Seaborn for bar charts, box plots and the correlation heatmap. The chapter aligns with the descriptive statistics and probability part of the course and prepares the ground for later chapters: the group differences described here are the kind that hypothesis testing in Chapter 4 examines for statistical significance, and the relationships measured by correlation here are the kind that linear regression in Chapter 5 uses for prediction. For the Fitness Equipment Company, the practical conclusion is simple. KP281 is the popular basic model and should remain the volume product. KP781 is the premium model for rich and serious runners, and it should be shown to high-income customers first, marketed on performance and durability, and targeted to women also, because fit people who run more miles and use the treadmill more days are its natural buyers, whatever their age or marital status.
