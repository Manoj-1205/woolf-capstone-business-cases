# Chapter 4: Hypothesis Testing for Rental Demand at a Bike-Sharing Company

## 4.1 Problem Description

### 4.1.1 Business background

A Bike-Sharing Company provides bicycles that customers rent for short journeys, typically by the hour. Unlike a business that sells a fixed product from a shelf, a bike-sharing operator must have the right number of bicycles available at the right places at the right times. Too few bicycles in a busy hour means lost rentals, frustrated customers and a reputation for unreliability. Too many bicycles standing idle means capital tied up in unused fleet, higher maintenance and rebalancing cost, and staff time spent moving bicycles that nobody rides. The central operational question is therefore a demand question: when do people rent bicycles, and what drives the level of demand up or down?

Several candidate drivers are obvious to anyone who has operated such a service. Demand may differ between working days and holidays, because commuting creates a regular weekday pattern while leisure riding creates a weekend and holiday pattern. Demand may differ by season, because daylight, temperature and holiday patterns change through the year. Demand may differ by weather, because rain, mist and cold discourage cycling while clear, warm conditions encourage it. Demand may also rise and fall with temperature itself, and different kinds of users — casual users who rent occasionally and registered users who hold a membership — may behave in opposite ways across the week.

The difficulty is that all these drivers are plausible at once, and intuition cannot easily separate a real effect from a coincidental difference in averages. Hourly counts vary greatly, so group averages will almost always differ somewhat even if nothing systematic separates them. The business needs a disciplined way to decide which differences are real and large enough to plan around.

This is the problem hypothesis testing solves. A hypothesis test starts from a null hypothesis, H0, which states that there is no difference, and an alternative hypothesis, H1, which states that there is a difference. The test then calculates a p-value: the probability of seeing a difference at least as large as the one observed if the null hypothesis were true. If the p-value is small, below a pre-chosen significance level, the observed difference is unlikely to be a coincidence and H0 is rejected. If the p-value is large, the data do not provide convincing evidence of a difference and H0 is not rejected. This chapter applies that framework to the Bike-Sharing Company's hourly rental data.

### 4.1.2 Objective of the analysis

The objective of this analysis is to test whether rental demand at the Bike-Sharing Company differs by working day, season and weather, whether demand is associated with temperature and related conditions, and whether casual and registered users behave differently, so that fleet size, staffing, bicycle placement and maintenance can be planned on evidence rather than intuition. The analysis supports four practical decisions. First, it establishes whether the working-day calendar should drive fleet planning at all, or whether total demand is broadly the same on working and non-working days. Second, it establishes whether season and weather have real effects on demand, and how large those effects are, so that seasonal fleet plans and weather-based daily adjustments can be justified. Third, it measures how demand moves with temperature, humidity and windspeed, so that weather forecasts can be used for daily positioning of bicycles. Fourth, it compares casual and registered users across working and non-working days, because even if total demand is similar, the mix of users — and therefore where bicycles should be placed — may be very different.

A further objective is methodological. Chapter 3 compared segment averages using confidence intervals. This chapter formalises group comparison with hypothesis tests — a two-sample t-test, one-way ANOVA, the Kruskal-Wallis test and correlation — with hypotheses and significance level stated before each result is interpreted.

### 4.1.3 Dataset description

The dataset contains 10,886 hourly records. Each row represents one hour of operation and records the date and time, the season, whether the day was a holiday, whether it was a working day, the weather category, temperature, feeling temperature, humidity, windspeed, the number of rentals by casual users, the number of rentals by registered users, and the total rental count for that hour. The total count is the central variable of this chapter: it is the demand measure whose group averages are compared and tested. The casual and registered counts add up to the total and are used to study user mix. The grouping variables are season, weather and working day; the continuous weather variables are temperature, feeling temperature, humidity and windspeed.

Table 4.01: Dataset overview for the Bike-Sharing Company hourly rental data

| Item | Value |
|---|---:|
| Total hourly records | 10,886 |
| Columns | 12 |
| Missing values | 0 |
| Mean rentals per hour | 191.57 |
| Median rentals per hour | 145 |
| Minimum rentals in an hour | 1 |
| Maximum rentals in an hour | 977 |

Table 4.02: Columns in the hourly rental dataset

| Column | Meaning | Main use in this chapter |
|---|---|---|
| `datetime` | Date and hour of the record | Identifies each hourly observation |
| `season` | Season code 1 to 4 (spring, summer, fall, winter) | Group comparison and ANOVA by season |
| `holiday` | 1 if the day was a holiday, otherwise 0 | Background day-type information |
| `workingday` | 1 if a working day, 0 if weekend or holiday | Two-sample t-test and user-mix comparison |
| `weather` | Weather category code 1 to 4, from clear to severe | Group comparison, ANOVA and Kruskal-Wallis |
| `temp` | Temperature | Correlation with demand |
| `atemp` | Feeling temperature | Correlation with demand |
| `humidity` | Humidity | Correlation with demand |
| `windspeed` | Windspeed | Correlation with demand |
| `casual` | Rentals by casual users in the hour | User-mix comparison |
| `registered` | Rentals by registered users in the hour | User-mix comparison |
| `count` | Total rentals in the hour | Main demand variable for all tests |

### 4.1.4 Overall demand profile and data quality

All 10,886 records are complete. Every one of the twelve columns has 10,886 non-null values, so there are no missing values to remove or impute, and every group average, test and correlation in this chapter is calculated on the full set of records for the relevant group. That completeness matters for hypothesis testing, because dropping records unevenly across groups could distort the comparison; here no such distortion arises.

The overall demand profile is summarised by the descriptive statistics of the `count` column. Mean demand is 191.57 rentals per hour and the standard deviation is 181.14, which shows that hourly demand spreads very widely around its average. The minimum is 1 rental in an hour and the maximum is 977. The first quartile is 42, the median is 145, and the third quartile is 284. Two facts stand out. First, the mean of 191.57 is noticeably higher than the median of 145. When the mean exceeds the median, the distribution is right-skewed: a smaller number of very busy hours pulls the average upward, while the typical hour, represented by the median, is quieter. Second, the middle half of all hours lies between 42 and 284 rentals, so even the central part of the distribution is wide. This wide, skewed variation is exactly why formal tests are needed: with hourly counts ranging from 1 to 977, group averages can differ by several rentals purely through the mix of busy and quiet hours they happen to contain.

Table 4.03: Summary statistics for total rentals per hour, all 10,886 records

| Statistic | Rentals per hour |
|---|---:|
| Count | 10,886 |
| Mean | 191.57 |
| Standard deviation | 181.14 |
| Minimum | 1 |
| 25th percentile (Q1) | 42 |
| Median (50th percentile) | 145 |
| 75th percentile (Q3) | 284 |
| Maximum | 977 |

The user mix is also visible in the descriptive statistics. Casual users average 36.02 rentals per hour, while registered users average 155.55 rentals per hour, so registered users account for the large majority of demand in a typical hour. The weather variables span a wide range as well: temperature averages 20.23 with a minimum of 0.82 and a maximum of 41, humidity averages 61.89, and windspeed averages 12.80. Working days make up the majority of records, since the mean of the `workingday` indicator is about 0.68, meaning roughly 68% of the hourly records fall on working days. Holidays are rare, with a mean of about 0.03 for the `holiday` indicator.

Two cautions should be recorded. First, each row is an hour, not a day or a customer; hours within a day share weather and day type, so records are not perfectly independent. With 10,886 records this is a reasonable approximation for identifying large effects, but very small p-values should be read as evidence of a real pattern rather than exact probabilities. Second, weather category 4 occurs very rarely, so its average rests on very few hours and must be interpreted cautiously.

## 4.2 Business Questions

### 4.2.1 Questions to be answered

The analysis answers the following six business questions:

1. How does mean hourly demand differ by season, by weather and by working day when the group averages are compared directly in charts and tables?
2. Is total demand genuinely different on working days compared with non-working days, as judged by a two-sample t-test?
3. Does mean demand differ across the four seasons, as judged by one-way ANOVA?
4. Does mean demand differ across weather categories, as judged by ANOVA and confirmed by the Kruskal-Wallis test?
5. How is demand associated with temperature, feeling temperature, humidity and windspeed, as measured by correlation?
6. Do casual and registered users behave differently on working and non-working days?

### 4.2.2 Significance of the questions

Each question protects against a different planning mistake. The working-day question protects against building the fleet plan around the weekday calendar if total demand does not actually change. The season and weather questions protect against treating large swings as noise: if fall demand is double spring demand, a flat year-round fleet plan wastes money in spring and loses rentals in fall. The temperature and humidity question turns the weather forecast into a measurable planning input. The user-mix question protects placement decisions, because casual and registered users rent in different places for different purposes, so a shift in mix calls for bicycles to be moved even when the total barely changes.

### 4.2.3 Methodology and approach

The methodology used in this chapter is hypothesis testing, supported by group averages, charts and correlation. The work was carried out in a Python notebook in Google Colab. The main libraries were pandas for data loading, grouping and descriptive statistics; NumPy for numerical work; SciPy for the t-test, ANOVA and Kruskal-Wallis tests; and Matplotlib and Seaborn for charts. The notebook was run by the author, and the charts and numerical outputs reproduced in this chapter come from that run.

For every formal test, the hypotheses and the significance level were stated before interpreting the result. The significance level, alpha, was set at 0.05 throughout. Alpha is the threshold for the p-value: if the p-value is below 0.05, the null hypothesis H0 is rejected and the difference is treated as statistically significant; if the p-value is 0.05 or above, H0 is not rejected and the data are treated as providing no convincing evidence of a difference. A p-value below 0.05 does not prove the alternative hypothesis with certainty, and a p-value above 0.05 does not prove that the groups are exactly equal. The correct readings are "the evidence is strong enough to act as if there is a difference" and "the evidence is not strong enough to claim a difference", respectively.

The method proceeds in six steps, matching the six questions. First, mean hourly demand was calculated within each season, weather category and working-day group, with bar charts for season and working day. Second, working-day demand was compared with non-working-day demand using a two-sample t-test that does not assume equal variance. Third, demand across the four seasons was compared using one-way ANOVA, which tests whether all group means are equal against the alternative that at least one differs. Fourth, demand across weather categories was tested with ANOVA and with the Kruskal-Wallis test, a non-parametric rank-based alternative that does not rely on the same distributional assumptions; agreement between the two makes the conclusion more robust, which matters because demand is right-skewed and one weather category is very rare. Fifth, association with each continuous weather variable was measured with Pearson correlation, from -1 to +1, supported by a scatter plot of temperature against rentals. Sixth, mean casual and registered rentals were calculated separately for working and non-working days.

### 4.2.4 Alignment with the course structure

This case aligns with the hypothesis-testing part of the course, following data exploration in Chapter 1, descriptive statistics and probability in Chapter 2, and confidence intervals and the Central Limit Theorem in Chapter 3. The progression is deliberate. Chapter 3 asked how precisely an average is estimated and compared segment averages by whether their confidence intervals overlapped. This chapter asks the sharper question that interval overlap only approximates: is an observed group difference statistically significant at a stated level, yes or no? It uses the two-sample t-test for two groups, ANOVA for several groups, Kruskal-Wallis as a non-parametric check, and correlation for continuous variables. Chapter 5 then moves from testing one factor at a time to modelling several factors together with linear regression.

### 4.2.5 Real-life applications

In real life, these results would be used in seasonal fleet planning, daily operations and marketing: largest deployment in fall and summer, maintenance windows in spring, daily positioning based on the weather forecast, office and transit placement on working days, leisure-area placement on non-working days, and weekend trial passes to convert casual riders into registered members.

## 4.3 Analysis

### 4.3.1 Q1. Demand by season, weather and working day: group averages first

The first question asks how mean hourly demand differs by season, weather and working day when the group averages are compared directly. The method was to group the 10,886 hourly records by each factor in turn and calculate the mean of the total rental count within each group. Charts were drawn for season and working day. This step is deliberately descriptive: it shows the size and direction of the differences, and the formal tests in the following sections then judge whether those differences are statistically significant.

Mean demand varies strongly by season. Season 1, spring, has the lowest mean at 116.34 rentals per hour. Season 2, summer, averages 215.25 rentals per hour. Season 3, fall, has the highest mean at 234.42 rentals per hour. Season 4, winter, averages 198.99 rentals per hour. The gap between the highest and lowest seasons is about 118 rentals per hour, and fall demand is double spring demand. Summer and winter sit between the two extremes, closer to fall than to spring.

Table 4.04: Mean rentals per hour by season

| Season | Mean rentals per hour |
|---|---:|
| 1 (spring) | 116.34 |
| 2 (summer) | 215.25 |
| 3 (fall) | 234.42 |
| 4 (winter) | 198.99 |

![Mean Rentals by Season](figures/chapter4/fig4_01.png)

Figure 4.01: Mean rentals per hour by season

Figure 4.01 shows the pattern clearly: the spring bar is roughly half the height of the fall bar, while summer and winter are only moderately below fall. Season looks like a major driver, with one weak season and three stronger ones.

Mean demand also varies clearly by weather. Weather category 1, clear conditions, has the highest mean at 205.24 rentals per hour. Category 2, mist or cloudy conditions, averages 178.96 rentals per hour. Category 3, light rain or snow, drops to 118.85 rentals per hour. Category 4 averages 164.00 rentals per hour, but this category occurs very rarely in the data, so its average rests on very few hours and should not be read as a reliable level for severe weather. Among the common categories, the ordering is exactly what cycling intuition predicts: clear weather best, mist in the middle, light rain or snow much worse. The drop from clear weather to light rain or snow is about 86 rentals per hour, a fall of more than two fifths from the clear-weather level.

Table 4.05: Mean rentals per hour by weather category

| Weather category | Mean rentals per hour |
|---|---:|
| 1 (clear) | 205.24 |
| 2 (mist / cloudy) | 178.96 |
| 3 (light rain or snow) | 118.85 |
| 4 (severe; very few records) | 164.00 |

Mean demand by working day, in contrast, is almost identical. Working days average 193.01 rentals per hour and non-working days average 188.51 rentals per hour. The difference is only about 4.5 rentals per hour on a base of about 191, a gap of roughly 2%. Set against the seasonal gap of about 118 rentals per hour and the clear-to-rain weather gap of about 86 rentals per hour, the working-day gap is tiny.

Table 4.06: Mean rentals per hour by working day

| Day type | Mean rentals per hour |
|---|---:|
| Non-working day (0) | 188.51 |
| Working day (1) | 193.01 |

![Mean Rentals: Working Day vs Holiday](figures/chapter4/fig4_02.png)

Figure 4.02: Mean rentals per hour on working days compared with non-working days

Figure 4.02 makes the contrast with Figure 4.01 obvious. The two working-day bars are nearly the same height, while the season bars differed dramatically. The author's interpretation of this first question is that season and weather matter, while working day does not, for total demand. Mean hourly rentals are lowest in spring at about 116, higher in summer at about 215, highest in fall at about 234, and about 199 in winter. Clear weather gives about 205 rentals per hour, mist about 179, and light rain or snow only about 119. Working days average about 193 and non-working days about 189, which is almost the same. The next three sections test each of these three comparisons formally, because a visible difference in averages is not by itself proof that the difference is real.

### 4.3.2 Q2. Working day versus non-working day: two-sample t-test

The second question asks whether total demand is genuinely different on working days compared with non-working days. The hypotheses were stated as follows. H0: mean demand is equal on working and non-working days. H1: the means differ. The significance level alpha was set at 0.05. The method was a two-sample t-test comparing the hourly total counts on working days with those on non-working days, using the version of the test that does not assume equal variance in the two groups.

The test gives a t-statistic of 1.236 and a p-value of 0.216. The group means behind the test are 193.01 rentals per hour on working days and 188.51 on non-working days, a difference of about 4.5 rentals per hour.

Table 4.07: Two-sample t-test for working day versus non-working day

| Item | Value |
|---|---:|
| Mean, working days | 193.01 |
| Mean, non-working days | 188.51 |
| Difference in means | About 4.5 |
| t-statistic | 1.236 |
| p-value | 0.216 |
| Significance level (alpha) | 0.05 |
| Decision | Do not reject H0 |

The decision rule fixed in advance was to reject H0 only if the p-value fell below 0.05. The p-value of 0.216 is well above 0.05, so H0 is not rejected. In plain language, if working and non-working days truly had the same mean demand, a difference at least as large as the observed 4.5 rentals per hour would arise through random variation about 22% of the time. That is far too common an outcome to treat the observed gap as evidence of a real difference. There is no statistical proof that total demand differs between working and non-working days.

This illustrates why the test matters. Figure 4.02 shows the working-day bar slightly taller, and without the test a manager might build a weekday-versus-weekend fleet plan around that gap. The t-test shows it is consistent with noise, given hourly demand varies with a standard deviation of 181.14 around a mean of 191.57. The author's interpretation is that season and weather matter, while working day does not, for total demand. Section 4.3.6 shows why the calendar still matters for placement: the user mix changes sharply across the week even though the total does not.

### 4.3.3 Q3. Season effect: one-way ANOVA

The third question asks whether mean demand differs across the four seasons. The hypotheses were stated as follows. H0: mean demand is equal across seasons. H1: at least one season differs. The significance level alpha was set at 0.05. The method was one-way ANOVA, which compares the variation between the season means with the variation of hourly demand within seasons. If the season means differ by much more than within-season variation can explain, the F-statistic is large and the p-value is small.

The season means are 116.34 rentals per hour in spring, 215.25 in summer, 234.42 in fall and 198.99 in winter. ANOVA gives an F-statistic of 236.95 and a p-value of about 6.16 x 10^-149, which is effectively zero.

Table 4.08: One-way ANOVA for demand by season

| Item | Value |
|---|---:|
| Mean, season 1 (spring) | 116.34 |
| Mean, season 2 (summer) | 215.25 |
| Mean, season 3 (fall) | 234.42 |
| Mean, season 4 (winter) | 198.99 |
| F-statistic | 236.95 |
| p-value | 6.16 x 10^-149 (effectively 0) |
| Significance level (alpha) | 0.05 |
| Decision | Reject H0 |

The p-value is far below 0.05, so H0 is rejected. Season has a real effect on demand. This is not a borderline result: a p-value of 10^-149 means that if all four seasons truly had the same mean demand, differences as large as those observed would essentially never occur by chance. The F-statistic of 236.95 says the same thing in another form: the spread of the season means is enormous relative to the variation within seasons.

The size of the effect matters as much as its significance. Fall demand at 234.42 rentals per hour is double spring demand at 116.34, a difference of about 118 rentals in every hour; summer at 215.25 and winter at 198.99 are also far above spring. A flat year-round fleet would be over-supplied in spring and short in fall and summer. The author's interpretation is that season has a real effect: fall and summer are peak seasons and spring is the weakest. ANOVA establishes that at least one season differs rather than testing every pair, but the means make the practical ordering clear.

### 4.3.4 Q4. Weather effect: ANOVA and Kruskal-Wallis

The fourth question asks whether mean demand differs across weather categories. The hypotheses were stated as follows. H0: mean demand is equal across weather types. H1: at least one weather type differs. The significance level alpha was set at 0.05. Two methods were used. One-way ANOVA was applied first, as for season. The Kruskal-Wallis test was then applied as a non-parametric check: it compares the groups using the ranks of the hourly counts rather than the raw values, so it is less sensitive to the right-skewed shape of hourly demand and to extreme hours. Agreement between the two tests strengthens the conclusion.

The weather means are 205.24 rentals per hour in clear weather, 178.96 in mist or cloudy conditions, 118.85 in light rain or snow, and 164.00 in the rare severe category. ANOVA gives an F-statistic of 65.53 with a p-value of about 5.48 x 10^-42. The Kruskal-Wallis test gives an H-statistic of 205.00 with a p-value of about 3.50 x 10^-44. Both p-values are effectively zero.

Table 4.09: ANOVA and Kruskal-Wallis tests for demand by weather category

| Item | Value |
|---|---:|
| Mean, weather 1 (clear) | 205.24 |
| Mean, weather 2 (mist / cloudy) | 178.96 |
| Mean, weather 3 (light rain or snow) | 118.85 |
| Mean, weather 4 (severe; very few records) | 164.00 |
| ANOVA F-statistic | 65.53 |
| ANOVA p-value | 5.48 x 10^-42 (effectively 0) |
| Kruskal-Wallis H-statistic | 205.00 |
| Kruskal-Wallis p-value | 3.50 x 10^-44 (effectively 0) |
| Significance level (alpha) | 0.05 |
| Decision | Reject H0 on both tests |

Both tests reject H0 at alpha equal to 0.05 by an enormous margin. Weather has a real effect on demand, and the conclusion does not depend on the assumptions of a single test: the parametric ANOVA on raw counts and the rank-based Kruskal-Wallis test agree completely. The size of the effect among the common categories is large. Clear weather averages 205.24 rentals per hour, mist averages 178.96, and light rain or snow averages only 118.85. Moving from clear weather to light rain or snow is associated with about 86 fewer rentals per hour, a drop of more than two fifths. Even the step from clear to mist, about 26 rentals per hour, is several times larger than the entire working-day difference of about 4.5 rentals per hour that the t-test found to be noise.

The severe weather category requires care. Its mean of 164.00 sits between mist and light rain, but it occurs very rarely, so the average is unstable. Weather planning should rest on the three common categories, and the rare category should be treated as unmeasured rather than as evidence that severe weather is better than light rain. The author's interpretation is that weather has a real effect: clear weather gives the highest demand and light rain or snow reduces rentals sharply.

### 4.3.5 Q5. Temperature and related conditions: correlation with demand

The fifth question asks how demand is associated with the continuous weather variables: temperature, feeling temperature, humidity and windspeed. The method was Pearson correlation between each variable and the hourly total count, supported by a scatter plot of temperature against rentals. Correlation measures linear association on a scale from -1 to +1. Positive values mean demand tends to rise as the variable rises; negative values mean demand tends to fall as the variable rises; values near zero mean little linear association.

Temperature has a correlation of +0.394 with demand, and feeling temperature a very similar +0.390. Humidity has a correlation of -0.317. Windspeed has a correlation of only +0.101.

Table 4.10: Correlation of weather variables with hourly rentals

| Variable | Correlation with count | Reading |
|---|---:|---|
| Temperature (`temp`) | +0.394 | Warmer hours have more rentals |
| Feeling temperature (`atemp`) | +0.390 | Same pattern as temperature |
| Humidity (`humidity`) | -0.317 | More humid hours have fewer rentals |
| Windspeed (`windspeed`) | +0.101 | Only a weak association |

![Temperature vs Rentals](figures/chapter4/fig4_03.png)

Figure 4.03: Hourly rentals against temperature

Figure 4.03 shows the relationship behind the temperature correlation. The cloud of points rises from left to right: cold hours cluster at low rental counts, while warm hours spread up to much higher counts. The cloud is wide, which is why the correlation is a moderate +0.394 rather than a value close to +1. Temperature is clearly associated with demand, but it is not the only influence on any given hour; time of day, season and weather category also matter, so two hours at the same temperature can have very different rental counts.

The humidity correlation of -0.317 is the mirror image: more humid hours tend to have fewer rentals, consistent with the weather-category result where light rain or snow had the lowest mean. Feeling temperature adds little beyond temperature itself, since the two measure almost the same thing and their correlations are nearly identical. Windspeed at +0.101 has only a weak association and should not be used as a planning signal on its own.

Correlation shows association, not proof of causation: warm hours may bring more rentals partly because they occur in high-demand seasons and at pleasant times of day. For forecasting, however, the association is what matters — warm, low-humidity forecasts predict higher demand. The author's interpretation is that warm weather increases rentals and humidity reduces them, so pleasant warm days help demand while humid conditions discourage riding.

### 4.3.6 Q6. Casual versus registered users by working day

The sixth question asks whether casual and registered users behave differently on working and non-working days. The method was to calculate the mean hourly rentals by each user group separately within working and non-working days. This question matters because Section 4.3.2 found no significant difference in total demand between the two day types. A stable total can hide a changing mix, and the mix determines where bicycles should be placed.

The mix changes sharply. On non-working days, casual users average 59.31 rentals per hour and registered users average 129.20. On working days, casual users average only 25.11 rentals per hour, while registered users average 167.90. Casual demand more than doubles on non-working days compared with working days, rising by about 34 rentals per hour. Registered demand moves in the opposite direction, rising by about 39 rentals per hour on working days compared with non-working days.

Table 4.11: Mean hourly rentals by user type and working day

| Day type | Casual users | Registered users |
|---|---:|---:|
| Non-working day (0) | 59.31 | 129.20 |
| Working day (1) | 25.11 | 167.90 |

The two movements nearly cancel each other out, which is exactly why the total means, 193.01 on working days and 188.51 on non-working days, are so close and why the t-test found no significant total difference. Registered users behave like commuters: their demand is highest on working days, when regular journeys to work, study and transit connections dominate. Casual users behave like leisure riders: their demand is highest on non-working days, when people have free time for recreational trips. Registered users remain the larger group on both day types, but casual users are a much larger share of demand on non-working days than on working days.

The implication is about placement rather than fleet size. On working days, bicycles should be concentrated near office and transit areas for registered commuters; on non-working days, more of the fleet should shift to parks, tourist spots and leisure areas for casual riders. Keeping bicycles in weekday positions all week would leave leisure demand unserved while bicycles stood idle in office districts. The author's interpretation is that registered users are office commuters and casual users are holiday riders, and their opposite movement is why total demand looks similar on both day types.

## 4.4 Insights and Recommendations

### 4.4.1 Key insights with justification

The first insight is that season and weather matter, while working day does not, for total demand. The evidence is threefold. Season means range from 116.34 rentals per hour in spring to 234.42 in fall, and ANOVA rejects equal season means with an F-statistic of 236.95 and a p-value effectively equal to 0. Weather means range from 205.24 in clear conditions to 118.85 in light rain or snow, and both ANOVA, F equal to 65.53, and Kruskal-Wallis, H equal to 205.00, reject equal weather means with p-values effectively equal to 0. Working-day means, by contrast, are 193.01 against 188.51, and the t-test gives t equal to 1.236 with p equal to 0.216, above the 0.05 level, so there is no statistical proof of a total-demand difference. The recommendation is to plan fleet size and staffing by season and weather forecast, not by the working-day calendar alone. Seasonal deployment should be largest in fall and summer, moderate in winter, and smallest in spring. Daily deployment should be scaled up for clear conditions and scaled down when light rain or snow is expected.

The second insight is that warm weather increases rentals and humidity reduces them. Temperature correlates with hourly rentals at +0.394 and feeling temperature at +0.390, while humidity correlates at -0.317 and windspeed only at +0.101. The recommendation is to use temperature and humidity forecasts as daily planning inputs for fleet positioning: ready more bicycles, and place them where demand will appear, ahead of warm and dry hours; expect lower demand, and avoid over-deploying, when cold or humid conditions are forecast. Windspeed should not drive decisions on its own, because its association is weak.

The third insight is that registered users are office commuters and casual users are holiday riders. Registered demand rises from 129.20 rentals per hour on non-working days to 167.90 on working days, while casual demand falls from 59.31 to 25.11 across the same comparison. The recommendation is to move bicycles with the mix: near office and transit areas on working days for registered users, and towards parks, tourist spots and leisure areas on holidays and weekends for casual users. The total fleet need not change much across the week, since total demand does not differ significantly, but its location should.

Two further recommendations follow from the same evidence. In spring and in rainy weather, when demand is proven lower, the company should reduce idle-fleet cost through maintenance windows and targeted offers, using quiet periods for servicing bicycles so that the fleet is in best condition for fall, summer and clear-weather peaks. And because casual demand is strong exactly when registered demand is low, the company should convert casual holiday riders into registered users with weekend trial passes, turning occasional leisure demand into a more stable membership base.

Table 4.12: Summary of insights and recommendations

| Insight | Evidence | Recommendation |
|---|---|---|
| Season matters | Spring 116.34 to fall 234.42 per hour; ANOVA F = 236.95, p effectively 0 | Plan fleet and staffing by season; largest in fall and summer, maintenance in spring |
| Weather matters | Clear 205.24 to light rain/snow 118.85 per hour; ANOVA and Kruskal-Wallis p effectively 0 | Scale daily deployment by weather forecast |
| Working day does not change total demand | 193.01 vs 188.51 per hour; t = 1.236, p = 0.216 | Do not set fleet size by weekday calendar alone |
| Warm weather increases rentals; humidity reduces them | Temperature correlation +0.394; humidity -0.317; windspeed +0.101 | Use temperature and humidity forecasts for positioning |
| Registered users are commuters; casual users are holiday riders | Registered 167.90 working vs 129.20 non-working; casual 25.11 vs 59.31 | Office/transit placement on working days; parks and leisure placement on holidays; weekend trial passes |

### 4.4.2 Implications for the business

Season and weather change total demand by large, proven amounts — roughly double from spring to fall, and a drop of more than two fifths from clear weather to light rain or snow — so they should drive how many bicycles are deployed and how many staff are rostered. Working day does not change the total but reverses the user mix, so it should drive where bicycles are placed. Temperature and humidity give a continuous, forecastable version of the weather effect. Together, the results replace rules of thumb with measured versions: weekdays are not busier in total, fall is at least as strong as summer with spring the weak season, and light rain or snow costs about 86 rentals per hour compared with clear weather.

### 4.4.3 Limitations

Several limitations must be kept in mind. First, hours within a day share weather and day type, so records are not perfectly independent; with 10,886 records and effects this large the conclusions are secure, but extremely small p-values mean overwhelming evidence rather than literal exact probabilities. Second, the tests examine one factor at a time, while season, weather, temperature and humidity are related; separating their individual contributions requires a multivariable model of the kind built in Chapter 5. Third, ANOVA and Kruskal-Wallis establish that at least one group differs, without tested pairwise comparisons between every pair. Fourth, the severe weather category has very few records, so its mean of 164.00 is unreliable. Fifth, correlation is association, not causation. Sixth, the data record rentals that happened, not demand turned away when no bicycle was available, so peak demand may be understated. Finally, effect sizes may differ in another city or climate, even if their direction is likely similar.

### 4.4.4 Alternative explanations

An alternative explanation for the seasonal pattern is supply rather than pure preference: if more bicycles, promotions or stations were historically provided in summer and fall, recorded rentals would be higher partly because more bicycles were available, and a spring promotion might reveal more demand than the historical 116.34 per hour suggests. A second alternative concerns working days: if bicycles run out near offices at commuting peaks, registered demand is capped and the true weekday total would exceed 193.01, calling for more weekday commuter capacity rather than only repositioning. A third is that temperature may partly capture daylight and leisure-time effects. These alternatives do not overturn the measured differences, but they warn against over-interpreting their causes and point to recording unmet demand and modelling several factors together.

### 4.4.5 Key learnings, methodology and tools

The key learning of this chapter is that hypothesis testing separates real demand drivers from plausible-sounding ones. Group averages suggested that season and weather mattered and working day did not, and the formal tests confirmed that reading with different strengths of evidence: ANOVA for season gave F equal to 236.95 with a p-value effectively 0, ANOVA and Kruskal-Wallis for weather both gave p-values effectively 0, while the t-test for working day gave p equal to 0.216, above the 0.05 level, so the small total difference of about 4.5 rentals per hour is not statistically significant. Correlation added the continuous picture: warm weather increases rentals, with a temperature correlation of +0.394, and humidity reduces them, with a correlation of -0.317. The user-mix analysis resolved the apparent puzzle of equal totals by showing that registered users are office commuters, peaking at 167.90 rentals per hour on working days, while casual users are holiday riders, peaking at 59.31 on non-working days.

The methodology was hypothesis testing with alpha equal to 0.05 stated in advance: a two-sample t-test, one-way ANOVA, Kruskal-Wallis as a non-parametric confirmation, and Pearson correlation, implemented in a Python notebook in Google Colab using pandas, NumPy, SciPy, Matplotlib and Seaborn. The chapter aligns with the hypothesis-testing part of the course, moving beyond confidence intervals in Chapter 3 to deciding formally whether group differences are significant, and prepares for Chapter 5, where several variables are modelled together. For the Bike-Sharing Company, the conclusion is simple: plan fleet size and staffing by season and weather forecast, not the working-day calendar; use temperature and humidity forecasts for daily positioning; place bicycles near offices and transit on working days and at leisure locations on holidays; use spring and rainy periods for maintenance and offers; and convert casual holiday riders with weekend trial passes.
