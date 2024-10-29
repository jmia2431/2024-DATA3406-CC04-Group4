# 2024-DATA3406-CC04-Group4-Assignment2

## Driving Question
Do they have at least 15 minutes of moderate activity at the typical times that people travel to and from work?

## Importance of the Driving Question
This question is important because understanding activity levels during commuting times can provide insights into the integration of physical activity into daily routines, which is crucial for promoting healthier lifestyles.

## Team Members and Roles
- **Pengfei Zhong(Clark)** - Manager & README Coordinator [Click to Pengfei's Wiki Page](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/Pengfei's-Page)
- **Jinghang Miao(Mia)** - Tracker [Click to Mia's Wiki Page](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/Mia's-Page)
- **Shiying Yu** - Ed Tracker & Grading requirements Coordinator [Click to Shiying's Wiki Page](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/Shiying's-page)
- **Alex Garman Christensen** - Doomsayer & Information Researcher [Click to Alex's Wiki Page](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/Alex's-Page)
- **Edison Leung** - Product Notebook Coordinator & GitHub Expert [Click to Edison's Wiki Page](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/Edison's-Page)
- **Zahra Fathullah** - Recorder [Click to Zahra's Wiki Page](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/Zahra's-page)

## Ethical Analysis
[Click to the Ethical Analysis](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/5.-Ethical-analysis)

## Group Processes
[Click to the Individual Contributions]([https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/7.-Individual-Contribution](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/4.-Individual-Contribution))

[Click to the Meeting Minutes](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/6.-Meeting-minutes)


## Group Reflection on Processes and Product Notebook
[Click to the Reflection Report](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/wiki/4.-Group-reflection-on-group-processes-and-product-notebook)

## Product Notebook Code
[Click to the Product Notebook](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/blob/main/Product_Notebook%20.ipynb)

[Click to the Product Notebook HTML Version](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/blob/main/Product_Notebook_HTML.html)
## Product Notebook Results and Answer to the Driving Question
[Click to the Product Notebook](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/blob/main/Product_Notebook%20.ipynb)

[Click to the Product Notebook HTML Version](https://github.sydney.edu.au/eleu5921/2024-DATA3406-CC04-Group4/blob/main/Product_Notebook_HTML.html)
### Pipeline of Data Analysis
1. Datasets `dailySteps_merged`, `hourlySteps_merged` and `minuteStepsWide_merged` are loaded in and filtered down to meet our assumptions for answering our driving question.
2. An **interactive boxplot** is produced to identify outliers for each user, which are then removed.
3. The filtered dataset is compared to the original dataset in our **adherence analysis** to determine which users' data quality is too poor to be considered in further analysis.
4. **Average 15 minute steps/min** are calculated **per day per user**, and **per day across all users** to determine which users meet the activity goal and whether the overall userbase meets the activity goal.
5. An **interactive heatmap calendar plot** uses the previous average 15 minute steps/min across all users to visualise whether the overall userbase meets the activity goal.
6. An **interactive histogram** visualises per user their regularity in meeting the activity goal, with regularity exceeding 70% considered successful activity goal achievement.
7. A **pie chart** is also used to visualise how many users meet the activity goal on a regular base (>70% of days) -- we then use this chart to **answer** our driving question.

### Adherence Analysis
1. How was it done?
   - The original number of unique dates in the minute_steps dataset was compared to the number of unique dates after filtering.
2. What was found from the analysis
   - Percentages of overlap of these dates was calculated per user.
3. How that affects the results
   - Users with less than 50% overlap of dates and/or less than 10 days left were removed from the filter dataframe.
   - This removal improves the quality of the data used in our analysis, as users with patchy data are removed.

### Final Commentary on Results
Two graphs -- a **histogram and pie chart** -- were produced to assess whether users achieved 15 minutes of moderate activity (100 steps/min) during commute hours for at least 70% of their days recorded. The analysis revealed that **10.7%** of users meet the 70% threshold, while **89.3%** did not. That is, 3 of 28 users achieved the activity goal regularly. This indicates that a vast majority of users do not engage in regular moderate activity during typical commute hours. <br>
This result was intimated by the **heatmap calendar plot** which showed that **no days had all users achieving the activity goal**, with the userbase's highest average top steps/min for 15 minutes at **74 steps/min**. <br>
This trend indicates that interventions may be required to improve this figure.
