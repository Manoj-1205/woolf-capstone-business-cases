# Chapter 1: Data Exploration and Visualisation of a Streaming Services Provider Catalogue

## 1.1 Problem Description

### 1.1.1 Business background

A Streaming Services Provider sells access to a catalogue of films and television programmes through a subscription. Unlike a cinema, which sells a ticket for one title at one time, or a broadcaster, which follows a fixed schedule, the provider must give subscribers enough suitable content, across enough tastes, languages, ages and viewing occasions, that they continue to see value in the subscription. The catalogue is therefore not a passive library. It is the main product. Every decision to produce a new title, acquire the rights to an existing title, renew a licence, promote a category on the home screen, or allow a title to leave the service changes the value of that product.

The business problem in this chapter is therefore a catalogue-understanding problem. Before recommending what the Streaming Services Provider should produce or acquire next, it is necessary to describe what is already present. How many titles are films and how many are television shows? Which countries contribute the most titles? Is the catalogue mainly recent or does it contain a deep collection of older material? When were titles added to the platform, and is there a monthly pattern in those additions? Which genres are strongest? Which age ratings dominate? How long are films, and how many seasons do television shows usually have? Which directors and actors appear most frequently? Each question is simple on its own. Together, they give a structured profile of the catalogue and identify possible imbalances that management can investigate further.

### 1.1.2 Objective of the analysis

The objective of this analysis is to explore the catalogue of the Streaming Services Provider and to answer eight business questions using descriptive statistics and visualisation. The analysis is designed to support three practical decisions. First, it should show whether the balance between movies and television shows appears suitable or whether one format should be grown. Second, it should identify the countries, genres, ratings and formats in which the catalogue is already strong, so that future investment can build on a strength rather than duplicate it without reason. Third, it should identify gaps and timing patterns that may be useful when planning production, acquisition and launch schedules.

### 1.1.3 Dataset description

The dataset contains 8,807 titles. Each row represents one title in the catalogue. Of these titles, 6,131 are movies and 2,676 are TV shows. The release years represented in the data range from 1925 to 2021. This long range does not mean that the catalogue is evenly spread across that period. As Section 1.3.3 shows, most titles are comparatively recent, and the number of titles rises sharply in the years after 2015.

Table 1.01: Dataset overview for the Streaming Services Provider catalogue

| Item | Value |
|---|---:|
| Total titles | 8,807 |
| Movies | 6,131 |
| TV shows | 2,676 |
| Columns | 12 |
| Earliest release year | 1925 |
| Latest release year | 2021 |

Table 1.02: Columns in the catalogue dataset

| Column | Meaning | Main use in this chapter |
|---|---|---|
| `show_id` | Unique identifier for a title | Checking the identity of each record |
| `type` | Movie or TV show | Catalogue mix and format trends |
| `title` | Name of the title | Identifying individual records |
| `director` | Director or directors | Most frequent directors |
| `cast` | Principal cast members | Most frequent actors |
| `country` | Country or countries of origin | Country contribution |
| `date_added` | Date added to the platform | Year and month of addition |
| `release_year` | Original release year | Age and release trend of content |
| `rating` | Age or content rating | Audience profile |
| `duration` | Minutes for movies; seasons for TV shows | Length and series depth |
| `listed_in` | Genre or category labels | Genre strength |
| `description` | Short summary of the title | Background context for a title |

### 1.1.4 Data quality and missing values

The identifier, type, title, release year, genre and description fields are complete for all 8,807 titles. The fields used for the central catalogue questions are therefore in good condition. Missing values are concentrated in the people and country fields. The director is missing for 2,634 titles, the cast is missing for 825 titles and the country is missing for 831 titles. By contrast, only 10 titles are missing the date added, 4 are missing a rating and 3 are missing a duration. The practical meaning is that the results for catalogue mix, release year, genre, rating and duration rest on almost the full dataset. The results for countries, directors and actors rest on the titles for which those fields are recorded, and they should be read with that limitation in mind.

Table 1.03: Missing values by column

| Column | Missing values | Interpretation for the analysis |
|---|---:|---|
| `show_id` | 0 | Complete |
| `type` | 0 | Complete |
| `title` | 0 | Complete |
| `director` | 2,634 | Director rankings cover recorded directors only |
| `cast` | 825 | Actor rankings cover recorded cast only |
| `country` | 831 | Country counts cover recorded countries only |
| `date_added` | 10 | Addition pattern is almost complete |
| `release_year` | 0 | Complete |
| `rating` | 4 | Rating pattern is almost complete |
| `duration` | 3 | Duration pattern is almost complete |
| `listed_in` | 0 | Complete |
| `description` | 0 | Complete |

A further data-quality point concerns fields that can contain more than one value. A title may be associated with more than one country, more than one genre, more than one director or several cast members. In the notebook, these comma-separated fields were split and expanded before counting. This means that a co-production can contribute to the count for each of its listed countries, and a title labelled as both a drama and an international movie can contribute to both genre counts. The resulting country and genre totals are therefore counts of labels attached to titles, not a partition of the 8,807 titles into mutually exclusive groups. This method is appropriate for asking which countries and genres are most represented, but the counts should not be added together as though each title had only one country or one genre.

## 1.2 Business Questions

### 1.2.1 Questions to be answered

The analysis answers the following eight business questions:

1. What is the catalogue mix between movies and TV shows?
2. Which countries produce or contribute the most content in the catalogue?
3. How has content release changed over the years, and how does the movie trend compare with the TV show trend?
4. When is content added to the platform, by year and by month?
5. What are the most common genres in the catalogue?
6. How are titles distributed by rating, and which audience does the catalogue mainly serve?
7. What is the distribution of movie duration, and how many seasons do TV shows usually have?
8. Which directors and actors appear most frequently in the catalogue?

### 1.2.2 Significance of the questions

The significance of these questions is that each one corresponds to a decision that a Streaming Services Provider must make repeatedly. The movie and TV show mix affects the balance between one-time viewing and continuing viewing. A movie can be watched in one sitting. A television series can create a reason to return over several days or weeks, especially when it has more than one season. If television shows are much fewer than movies, management should ask whether the catalogue gives subscribers enough continuing stories.

Country of origin matters because subscribers do not all want the same cultural and linguistic content. A strong catalogue in one country does not automatically serve another market. The country analysis shows where the provider already has depth and where a large market may justify more local or regional content. In this catalogue, the position of India is especially important because it is already second only to the United States.

Release year, date added, rating and duration matter because they show whether the catalogue is current, when launches are concentrated, which ages it serves and how much continuing viewing each title offers. Genre matters because it describes the promise made to the subscriber. A catalogue strong in international content and drama has a different identity from one strong in comedy, documentary or family entertainment. Genre strength can be used in positioning and recommendation, while genre weakness can show where a section of the audience is underserved.

Directors and actors matter because recognisable names can help a subscriber choose a title. However, frequency in a catalogue is not the same as popularity or quality. A director or actor may appear often because many of their titles were acquired, not because those titles are the most watched. The author’s judgement in this case is that star names do not matter as much as content quality. The analysis therefore treats frequent names as catalogue information, not as proof that future investment should follow star names alone.

### 1.2.3 Methodology and approach

The methodology used in this chapter is exploratory data analysis, supported by descriptive statistics and visualisation. The work was carried out in a Python notebook in Google Colab. The main libraries were pandas for data loading, cleaning, grouping and counting; NumPy for numerical support; and Matplotlib and Seaborn for charts. The notebook was run by the author, and the charts and numerical outputs reproduced in this chapter come from that run. Categories were counted with frequency tables and percentages where balance mattered; multi-value fields were split before counting; dates were converted before year and month were extracted; and movie minutes were separated from TV seasons before duration was summarised. Bar charts were used for categories, a line chart for years and a histogram for movie duration.

### 1.2.4 Alignment with the course structure

This case aligns with the data exploration and visualisation part of the course and demonstrates an important principle: the method must match the business question and the type of data. A bar chart is suitable for comparing counts across categories. A line chart is suitable for showing change over years. A histogram is suitable for showing the distribution of a numeric variable such as movie duration. Percentages are needed when the question is about balance, while raw counts are needed when the question is about scale. The analysis uses both where appropriate.

### 1.2.5 Real-life applications

In real life, the results of an exploration of this kind would be used in content planning meetings, catalogue reviews and marketing planning. A content team could use the format mix to decide whether to commission or acquire more television series. A regional team could use the country analysis to argue for more content for a large market. A scheduling or marketing team could use the month-of-addition pattern to plan major launches. A product team could use genre and rating information to check whether the home screen and recommendation rows represent the catalogue fairly. A family-content team could use the rating distribution to identify whether children’s and family material needs strengthening.

## 1.3 Analysis

### 1.3.1 Q1. Movies versus TV shows: what is the catalogue mix?

The first question asks whether the catalogue is balanced between movies and TV shows. The method was to count the values in the `type` column and convert those counts into percentages. The result is clear. There are 6,131 movies and 2,676 TV shows in a catalogue of 8,807 titles. Movies form 69.6% of the catalogue, while TV shows form 30.4%. In other words, a little more than two out of every three titles are movies, and a little less than one out of every three titles is a TV show.

Table 1.04: Catalogue mix by type

| Type | Titles | Share of catalogue |
|---|---:|---:|
| Movie | 6,131 | 69.6% |
| TV Show | 2,676 | 30.4% |
| Total | 8,807 | 100.0% |

![Movies vs TV Shows](figures/chapter1/fig1_01.png)

Figure 1.01: Number of movies and TV shows in the catalogue.

The author’s interpretation is that TV shows are less, so the platform should grow TV shows to balance the catalogue. The business reason is that a TV series keeps subscribers returning over many weeks, while a movie is usually watched once. This does not mean that movies are unimportant. Movies provide variety, a complete story in one sitting and a large number of choices for different moods and occasions. The point is one of balance. If only 30.4% of titles are television shows, the catalogue offers fewer continuing stories than one-time viewing choices. For a subscription service, continuing stories can be valuable because they give the subscriber a reason to come back after the first viewing session.

At the same time, the analysis does not prove that a 50:50 mix would be ideal. The dataset contains no viewing hours, completion rates, subscriber retention or cost information. It is possible that movies are cheaper to acquire, or that subscribers watch movies more than series. The correct conclusion from this evidence is narrower: the present catalogue is clearly weighted towards movies, and management should examine whether more television content would improve balance and continuing engagement.

### 1.3.2 Q2. Which countries produce the most content?

The second question asks which countries contribute the most titles. The method was to remove missing country values, split titles with more than one listed country, expand those values into separate rows and count the titles associated with each country. Because a title can be associated with more than one country, the counts represent country associations rather than mutually exclusive groups. Country is missing for 831 titles, so the ranking covers titles with recorded country information.

Table 1.05: Top countries represented in the catalogue

| Rank | Country | Titles |
|---:|---|---:|
| 1 | United States | 3,689 |
| 2 | India | 1,046 |
| 3 | United Kingdom | 804 |
| 4 | Canada | 445 |
| 5 | France | 393 |
| 6 | Japan | 318 |
| 7 | Spain | 232 |
| 8 | South Korea | 231 |
| 9 | Germany | 226 |
| 10 | Mexico | 169 |

![Top 10 Countries](figures/chapter1/fig1_02.png)

Figure 1.02: Top ten countries by number of titles represented in the catalogue.

The horizontal bar chart shows two features. First, the United States is dominant. Its count is much larger than that of any other single country. Second, India has a clear second position. India has 242 more titles than the United Kingdom in this ranking, even though both are far behind the United States. The catalogue is therefore international, but it is not evenly international. It has one very large source country, one substantial second country and then a longer list of smaller contributors.

The author’s interpretation is that India is a big market, so the platform should make more Indian content. This judgement is supported by the catalogue evidence in two ways. India is already represented strongly enough to show that Indian content is an established part of the catalogue, not a small experimental category. At the same time, the gap between India and the United States shows that there is still room to grow the Indian catalogue if the provider wants to serve that market more deeply.

The limitation is that country counts do not show demand. They show supply in the catalogue. A country may have many titles because those titles were available for licensing, because production volume is high, or because the provider has invested there. The analysis cannot show whether subscribers in India watch those titles, whether subscribers elsewhere watch Indian titles, or which Indian languages and genres perform best. Those questions would require viewing data. For catalogue planning, however, the present result is still useful: India is the second-largest country represented, and that scale justifies treating Indian content as strategically important.

### 1.3.3 Q3. How has content release changed over the years?

The third question examines the release-year trend for movies and TV shows. The method was to group titles by `release_year` and `type`, count the titles in each year and format, and plot the result as a line chart from 2000 onwards. The notebook also printed the yearly counts for the most recent twenty years in the data. Release year is complete for all titles, so this trend covers the full catalogue.

The catalogue contains titles released from 1925 to 2021, but the distribution is heavily weighted towards recent years. In 2010, the catalogue contains 154 movies and 40 TV shows from that release year. By 2018, those figures had risen to 767 movies and 380 TV shows. In 2020, there were 517 movies and 436 TV shows. The TV show line therefore rises faster in the later years and nearly catches up with the movie line by 2020. The printed table also shows the sharp increase after 2015: in 2015 there were 398 movies and 162 TV shows; in 2016, 658 movies and 244 TV shows; and in 2017, 767 movies and 265 TV shows.

Table 1.06: Selected release years by type

| Release year | Movies | TV Shows |
|---:|---:|---:|
| 2010 | 154 | 40 |
| 2015 | 398 | 162 |
| 2016 | 658 | 244 |
| 2017 | 767 | 265 |
| 2018 | 767 | 380 |
| 2019 | 633 | 397 |
| 2020 | 517 | 436 |
| 2021 | 277 | 315 |

![Releases by Year: Movie vs TV Show](figures/chapter1/fig1_03.png)

Figure 1.03: Titles by release year, separated into movies and TV shows.

The author’s interpretation is that recent content is the focus and old content is less. The evidence supports that reading. Although the earliest title dates from 1925, the bulk of the catalogue comes from recent years. The provider is not primarily offering a historical archive. It is offering a catalogue weighted towards contemporary content. That is consistent with a subscription service that must appear current to subscribers who compare it with other services and with newly released entertainment.

There are two cautions. First, release year is not the same as the year a title was added to the platform. A title released in 2010 may have been acquired much later. The release trend describes the age of the content, not the acquisition history of the provider. Second, older titles may have left the catalogue when licences expired. The small number of old titles may therefore reflect rights and licensing as well as original production. Even with those cautions, the descriptive conclusion remains clear: the catalogue that subscribers see is dominated by recent material, and television has become much more prominent in that recent material.

### 1.3.4 Q4. When is content added to the platform?

The fourth question examines when titles were added to the platform. This is different from the release-year question. A title may be released in one year and added to the catalogue in another. The method was to convert `date_added` into a date, extract the year and month of addition, count additions by year and plot additions by calendar month. Only 10 titles are missing the date added, so the pattern is based on almost the full catalogue.

Additions were very small in the early years recorded in the data and increased sharply after 2015. There were 82 additions in 2015. That number rose to 429 in 2016, 1,188 in 2017, 1,649 in 2018 and 2,016 in 2019. Additions remained high in 2020, with 1,879 titles, and were 1,498 in 2021 in the dataset. The catalogue therefore grew rapidly in the later years. This pattern is consistent with the release-year finding that the catalogue is mainly recent, but it adds a separate point: the platform itself added titles at a much faster rate after 2015.

Table 1.07: Titles added to the platform by year, selected years

| Year added | Titles added |
|---:|---:|
| 2015 | 82 |
| 2016 | 429 |
| 2017 | 1,188 |
| 2018 | 1,649 |
| 2019 | 2,016 |
| 2020 | 1,879 |
| 2021 | 1,498 |

Table 1.08: Highest and lowest months for titles added

| Month added | Titles added | Reading |
|---|---:|---|
| July | 827 | Highest month |
| December | 813 | Second-highest month |
| February | 563 | Lowest month |

![Titles Added by Month](figures/chapter1/fig1_04.png)

Figure 1.04: Titles added to the platform by calendar month.

The author’s interpretation is that the platform should launch big content in the July and December holiday periods. July and December are periods when many viewers have school holidays, annual leave or festive time at home, depending on the market. A major launch at such a time can be promoted as holiday viewing and may reach households when they have more time to watch. The fact that July and December already have the highest additions suggests that the provider’s addition pattern is aligned with those periods, whether by deliberate strategy or by the timing of licensing and release schedules.

### 1.3.5 Q5. What are the most common genres?

Genre labels in `listed_in` were split and expanded because one title can carry several labels. International Movies is the largest label, with 2,752 titles, followed by Dramas with 2,427 and Comedies with 1,674. International TV Shows has 1,351 titles and Documentaries has 869. Action & Adventure, TV Dramas, Independent Movies, Children & Family Movies and Romantic Movies complete the top ten.

Table 1.09: Top genre labels in the catalogue

| Rank | Genre label | Titles |
|---:|---|---:|
| 1 | International Movies | 2,752 |
| 2 | Dramas | 2,427 |
| 3 | Comedies | 1,674 |
| 4 | International TV Shows | 1,351 |
| 5 | Documentaries | 869 |
| 6 | Action & Adventure | 859 |
| 7 | TV Dramas | 763 |
| 8 | Independent Movies | 756 |
| 9 | Children & Family Movies | 641 |
| 10 | Romantic Movies | 616 |

![Top 10 Genres](figures/chapter1/fig1_05.png)

Figure 1.05: Top ten genre labels by number of titles.

The author’s interpretation is that international and drama content is the strength of the catalogue. The two largest labels support that judgement directly. The presence of International TV Shows in fourth place also shows that the international strength is not limited to movies. This connects with the country analysis: the catalogue contains substantial content from India and several other countries, and the genre labels show that international material is a defining feature rather than a small side category.

Because titles can have multiple genre labels, these counts overlap. They should not be treated as shares of a single-genre classification. The correct reading is that international and drama labels are attached to more titles than any other labels. For content planning, that strength can be used in positioning and recommendation. It also raises a balance question: if drama and international content are already deep, additional investment there should be selective and based on quality or a specific audience need, rather than simply adding more of the same.

### 1.3.6 Q6. Ratings distribution: who is the content for?

The rating analysis counted titles by `rating`. Only four titles are missing a rating. TV-MA is the largest rating, with 3,207 titles. TV-14 follows with 2,160 titles. TV-PG has 863 titles and R has 799. The family and children’s ratings named in the author’s interpretation are smaller: TV-Y7 has 334 titles, TV-Y has 307 and TV-G has 220.

Table 1.10: Selected ratings in the catalogue

| Rating | Titles | Broad audience reading |
|---|---:|---|
| TV-MA | 3,207 | Mature audience |
| TV-14 | 2,160 | Teen and older audience |
| TV-PG | 863 | Parental guidance |
| R | 799 | Restricted / adult-oriented film rating |
| PG-13 | 490 | Teen and older audience |
| TV-Y7 | 334 | Older children |
| TV-Y | 307 | Young children |
| PG | 287 | Parental guidance |
| TV-G | 220 | General / family audience |
| NR | 80 | Not rated |

![Ratings by Type](figures/chapter1/fig1_06.png)

Figure 1.06: Ratings distribution separated by movies and TV shows.

The author’s interpretation is that family and kids content should be increased. The business reason is household use. A subscription may be bought by an adult but used by a family. If children find little suitable content, or if parents cannot easily find material to watch with children, the service may be less valuable to that household. Increasing family and children’s content would also balance a catalogue that is already strong in adult drama and international material.

### 1.3.7 Q7. Movie duration and TV seasons

Movies and TV shows were separated before duration was analysed. For movies, the numeric running time was extracted from `duration`. The summary is based on 6,128 movies with a usable duration value. The mean movie duration is about 100 minutes and the median is 98 minutes. The first quartile is 87 minutes and the third quartile is 114 minutes, so the middle half of movies lies roughly between one-and-a-half hours and just under two hours. The minimum is 3 minutes and the maximum is 312 minutes, which shows that there are unusual short and very long titles at the extremes.

Table 1.11: Movie duration summary in minutes

| Statistic | Minutes |
|---|---:|
| Count | 6,128 |
| Mean | 99.6 |
| Standard deviation | 28.3 |
| Minimum | 3 |
| First quartile | 87 |
| Median | 98 |
| Third quartile | 114 |
| Maximum | 312 |

![Movie Duration (minutes)](figures/chapter1/fig1_07.png)

Figure 1.07: Distribution of movie duration in minutes.

For TV shows, the numeric number of seasons was extracted from `duration`. Most shows have only one season. There are 1,793 one-season shows out of 2,676 TV shows, which is about 67%. A further 425 shows have two seasons and 199 have three seasons. The counts then fall steadily: 95 shows have four seasons, 65 have five, 33 have six, 23 have seven, 17 have eight, 9 have nine and 7 have ten in the printed top part of the distribution.

Table 1.12: TV shows by number of seasons, selected counts

| Seasons | TV shows |
|---:|---:|
| 1 | 1,793 |
| 2 | 425 |
| 3 | 199 |
| 4 | 95 |
| 5 | 65 |
| 6 | 33 |
| 7 | 23 |
| 8 | 17 |
| 9 | 9 |
| 10 | 7 |

The author’s interpretation is that the platform should make longer series. This follows from two findings together. TV shows are only 30.4% of the catalogue, and about two-thirds of those shows end after one season. A one-season show can still be excellent, and some stories are designed to be complete in one season. However, a catalogue in which most series do not continue offers fewer long-term viewing commitments. Longer series can keep subscribers engaged across more viewing sessions and can build attachment to characters and story worlds.

### 1.3.8 Q8. Top directors and actors

Director and cast fields were split and expanded so that each named person could be counted. Director information is missing for 2,634 titles and cast information is missing for 825 titles, so these rankings cover recorded names only. Rajiv Chilaka is the most frequent director, with 22 titles, followed closely by Jan Suter with 21. Raúl Campos has 19 titles. Suhas Kadav and Marcus Raboy each have 16, Jay Karas has 15, and Cathy Garcia-Molina has 13. Martin Scorsese, Youssef Chahine and Jay Chapman each have 12 titles in the top ten.

Table 1.13: Most frequent directors in the catalogue

| Rank | Director | Titles |
|---:|---|---:|
| 1 | Rajiv Chilaka | 22 |
| 2 | Jan Suter | 21 |
| 3 | Raúl Campos | 19 |
| 4 | Suhas Kadav | 16 |
| 5 | Marcus Raboy | 16 |
| 6 | Jay Karas | 15 |
| 7 | Cathy Garcia-Molina | 13 |
| 8 | Martin Scorsese | 12 |
| 9 | Youssef Chahine | 12 |
| 10 | Jay Chapman | 12 |

Table 1.14: Most frequent actors in the catalogue

| Rank | Actor | Titles |
|---:|---|---:|
| 1 | Anupam Kher | 43 |
| 2 | Shah Rukh Khan | 35 |
| 3 | Julie Tejwani | 33 |
| 4 | Takahiro Sakurai | 32 |
| 5 | Naseeruddin Shah | 32 |
| 6 | Rupa Bhimani | 31 |
| 7 | Om Puri | 30 |
| 8 | Akshay Kumar | 30 |
| 9 | Yuki Kaji | 29 |
| 10 | Amitabh Bachchan | 28 |

The author’s interpretation is that star names do not matter as much as content quality. The frequency evidence supports a cautious version of that judgement. Recognisable names may help a subscriber notice or choose a title, but the catalogue is broad and no single name accounts for a large share of it. A strategy based only on acquiring titles with famous names would ignore story, genre, language, audience fit and production quality. The better use of this analysis is descriptive: it shows whose work is already represented and confirms the international character of the catalogue. It does not prove that the most frequent names are the most watched or the most profitable.

## 1.4 Insights and Recommendations

### 1.4.1 Main results and justification

The first main result is that the catalogue is movie-heavy. Movies form 69.6% of the 8,807 titles, while TV shows form 30.4%. The justification for growing TV shows is balance and continuing engagement. A series can bring a subscriber back over multiple sessions, whereas a movie is usually watched once. The recent release trend shows that television has already become more prominent, nearly catching movies by release year in 2020, so the recommendation is to continue that movement rather than treat the catalogue as fixed.

A further result is that recent content is the focus. Although release years extend back to 1925, titles increase sharply after 2015. Additions to the platform also rise from 82 in 2015 to 2,016 in 2019. The catalogue should therefore be managed as a current, changing product. Older titles may still have value, but they are not the main character of the catalogue.

The rating result is that adult and teen ratings dominate. TV-MA has 3,207 titles and TV-14 has 2,160, while TV-Y7, TV-Y and TV-G together have 861. The recommendation is to increase family and kids content so that households have a stronger reason to keep the service.

The people result is that no single creative name dominates the catalogue. Rajiv Chilaka leads directors with 22 titles and Anupam Kher leads actors with 43, but those counts are small beside 8,807 titles. The recommendation is to prioritise content quality over star names alone.

Table 1.15: Summary of findings and recommendations

| Area | Evidence | Recommendation |
|---|---|---|
| Format mix | Movies 69.6%; TV shows 30.4% | Grow TV shows to balance the catalogue |
| Country | India second with 1,046 titles | Make more Indian content |
| Recency | Sharp rise after 2015; TV nearly caught movies by 2020 releases | Keep the catalogue current and continue television growth |
| Timing | July 827 and December 813 additions; February 563 | Launch big content in July and December holiday periods |
| Genre | International Movies 2,752; Dramas 2,427 | Protect and present the international and drama strength |
| Audience | TV-MA 3,207 and TV-14 2,160; child-focused ratings much smaller | Increase family and kids content |
| Series depth | About 67% of TV shows have one season | Make longer series where justified |
| Creative names | Top actor 43 titles; top director 22 titles | Prioritise content quality over star names alone |

### 1.4.2 Implications for the business

For product and recommendation design, the genre and rating findings imply that international, drama, Indian and family content should be easy to discover. A catalogue strength has limited value if subscribers cannot find it. Similarly, a smaller family catalogue needs clear labelling and parental controls so that households can trust what they select.

For regional strategy, India should not be treated as a minor territory. Its second-place position in the catalogue, together with prominent Indian directors and actors, indicates an existing base on which to build. Further work should examine language, genre and viewing within Indian content before deciding exactly what to produce or acquire.

### 1.4.3 Limitations

The main limitation is that the dataset describes supply, not demand. It contains no viewing hours, starts, completions, search behaviour, subscriber acquisition, churn, revenue, licence cost or production cost. Therefore, the chapter can identify catalogue imbalance, but it cannot calculate return on investment. A category with many titles may be heavily watched or largely ignored. A category with few titles may be weak because demand is low, or it may be an opportunity because demand is unmet.

Missing values are a second limitation. Director is missing for 2,634 titles, country for 831 and cast for 825. Rankings for people and countries are therefore incomplete. The missing values are unlikely to change the broad conclusion that the United States is first and India second, given the size of the gaps, but exact ranks lower in the list should be read cautiously.

A further limitation is time. The dataset ends with release years up to 2021 and additions recorded up to 2021. The catalogue may have changed since then. The final year may also be incomplete in the snapshot. Recommendations should therefore be checked against the current catalogue before money is committed.

### 1.4.4 Alternative explanations

Several alternative explanations should be considered before acting. The movie-heavy mix may reflect licensing economics rather than subscriber preference. Movies may be easier or cheaper to acquire in large numbers, while original television series require longer production commitments. If that is the case, growing TV shows may be more expensive than the title counts suggest.

The July and December addition peaks may be caused by licensing batches, contract start dates or release schedules outside the provider’s control. They may not be a deliberate holiday strategy. Similarly, the small number of older titles may reflect expired rights rather than a decision that old content has no value.

The high share of one-season shows may also have a benign explanation. Some series are designed as limited series, some are new and have not yet had time for a second season, and some may have been cancelled because viewing was weak. Longer series are valuable only when the story and audience justify them.

### 1.4.5 Key learnings, methodology and tools

The main learning from this case is that a catalogue can be understood through a sequence of simple, well-chosen questions. Counting format, country, genre and rating revealed the shape of the catalogue. Grouping by release year and date added revealed how it changed over time. Summarising duration revealed the typical viewing commitment and the limited depth of most television series. Counting directors and actors showed that the catalogue is broad rather than dominated by a few names.

The tools used were Python in Google Colab, with pandas for data manipulation, NumPy for numerical support, and Matplotlib and Seaborn for visualisation. These tools made the analysis reproducible in a notebook.
