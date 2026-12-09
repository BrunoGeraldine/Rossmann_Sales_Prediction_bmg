# Rossmann Sales Prediction

<p align="center">
  <img width="1000" height="200" src="https://user-images.githubusercontent.com/87772120/141830775-ca0b346c-9936-4e12-bcde-7032c9be1616.png">
</p>

**Warning:** This is a hypothetical project. The business problem, its context, and the CEO's questions do not represent a real-life business situation. The project was developed for learning purposes and to gain practical experience with Data Science and Machine Learning techniques.

Rossmann is one of the largest drugstore chains in Europe, operating more than 3,000 stores across seven European countries. Following the success of its brand, Rossmann plans to renovate all its stores. However, sales forecasts are currently based on an Excel spreadsheet that uses average sales figures. Considering this approach outdated and insufficient, the company's management is looking for a better solution.

A meeting was held with Rossmann's managers, directors, and CEO to discuss the renovation plans. To make these renovations possible, the business team would need sales forecasts for all stores for the next six weeks. Since forecasts were currently based only on average sales, it was difficult to estimate individual store sales and understand sales fluctuations across locations. Therefore, the company decided to hire a Data Scientist to identify and develop a suitable solution.

During the meeting, the Data Scientist explained the sales forecasting process and the different methods that could be applied. At the end of the meeting, the Data Scientist was assigned the task of developing a Machine Learning-based sales forecasting model to answer the company's business question.

The main objective of this project is to answer the following question:

**"How much will each store sell over the next six weeks?"**

<p align="left">
  <img width="90" height="30" src="https://user-images.githubusercontent.com/87772120/141834545-f9186e6f-b2e6-4cd8-ae45-60df39a57d8e.png">
</p>

<p align="left">
  <img width="90" height="30" src="https://user-images.githubusercontent.com/87772120/148815386-40bfef66-6fda-44f5-99fb-2c3675176acf.png">
</p>

<p align="left">
  <img width="90" height="30" src="https://user-images.githubusercontent.com/87772120/148815830-d8ed34a3-0272-4d1f-b4dc-6eb11848deaf.png">
</p>

# Business Assumptions

The following assumptions were made regarding the business problem:

- Since competitor information was not always available, particularly the dates when competitors opened and their promotional periods, store-related dates were used to derive time-based features. The assumption was that time-related variables could be important for explaining sales behavior.
- Customer-related data was excluded because customer behavior was considered difficult to predict within the scope of this project. This information could be addressed in a separate project to complement the current analysis.
- Days when stores were closed were excluded.
- Only records where **Sales** was greater than zero were considered.

## Attribute List

| Attribute | Description |
|---|---|
| Id | An identifier representing a (Store, Date) pair within the test dataset. |
| Store | A unique identifier for each store. |
| Sales | The sales volume for a given day. |
| Customers | The number of customers on a given day. |
| Open | Indicates whether the store was open: 0 = closed, 1 = open. |
| StateHoliday | Indicates a state holiday. Most stores close on state holidays, with a few exceptions. All schools are closed on holidays and weekends. Values: a = public holiday, b = Easter holiday, c = Christmas, 0 = no holiday. |
| SchoolHoliday | Indicates whether the (Store, Date) record was affected by public school closures. |
| StoreType | Identifies one of four different store models: a, b, c, or d. |
| Assortment | Describes the assortment level: a = basic, b = extra, c = extended. |
| CompetitionDistance | Distance in meters to the nearest competitor. |
| CompetitionOpenSince[Month/Year] | Approximate month and year when the nearest competitor opened. |
| Promo | Indicates whether the store is running a promotion on a given day. |
| Promo2 | A continuous and consecutive promotion program for certain stores: 0 = the store is not participating, 1 = the store is participating. |
| Promo2Since[Year/Week] | Indicates the year and week when the store started participating in Promo2. |
| PromoInterval | Describes the consecutive intervals when Promo2 promotions restart, identifying the months in which each promotion cycle begins. For example, "Feb, May, August, November" means that a new cycle starts in February, May, August, and November each year. |

# Solution Strategy

The project was organized into the following steps:

**Step 01. Data Description:** Use statistical metrics to identify data points outside the scope of the business problem.

**Step 02. Feature Engineering:** Create new features from the original variables to better represent the phenomenon being modeled.

**Step 03. Data Filtering:** Filter rows and select columns that do not provide useful information for modeling or fall outside the business scope.

**Step 04. Exploratory Data Analysis:** Explore the dataset to identify insights and better understand how variables affect model learning.

**Step 05. Data Preparation:** Prepare the data so that Machine Learning algorithms can learn the relevant patterns.

**Step 06. Feature Selection:** Select the most relevant features for training the model.

**Step 07. Machine Learning Modeling:** Train and evaluate Machine Learning models.

**Step 08. Hyperparameter Fine-Tuning:** Find the best parameter values for the model selected in the previous step.

**Step 09. Convert Model Performance into Business Value:** Translate model predictions and performance into business-oriented results.

**Step 10. Model Deployment:** Make the model available in a cloud environment so that other users or services can access its predictions and support business decisions.

# Top 5 Data Insights

**Hypothesis 1:** Stores with a larger assortment should generate higher sales.

**FALSE:** Stores with a larger assortment generate lower sales.

<p align="left">
  <img width="1000" height="400" src="https://user-images.githubusercontent.com/87772120/148779512-f3bfdfd9-b82d-49b7-ad80-177ec7a8a821.png">
</p>

**Hypothesis 2:** Stores with competitors located closer to them should generate lower sales.

**FALSE:** Stores with competitors located closer to them generate higher sales.

<p align="left">
  <img width="1000" height="400" src="https://user-images.githubusercontent.com/87772120/148780086-b0a56917-efec-4ff8-a994-d4db7e883613.png">
</p>

**Hypothesis 3:** Stores with competitors that have been operating for a longer time should generate higher sales.

**FALSE:** Stores with competitors that have been operating for longer tend to generate lower sales.

<p align="left">
  <img width="1000" height="400" src="https://user-images.githubusercontent.com/87772120/148773814-70b3a362-3b5a-47fe-9b68-3fb2ed5e5112.png">
</p>

**Hypothesis 6:** Stores with more consecutive promotions should generate higher sales.

**FALSE:** Stores with more consecutive promotions generate lower sales.

<p align="left">
  <img width="1000" height="400" src="https://user-images.githubusercontent.com/87772120/148778946-22395915-d45b-4bbb-a771-53f2d7dab072.png">
</p>

**Hypothesis 10:** Stores should generate higher sales after the 10th day of each month.

**TRUE:** Stores generate higher sales after the 10th day of each month.

<p align="left">
  <img width="1000" height="400" src="https://user-images.githubusercontent.com/87772120/148776316-9dce4761-bca6-4632-92e6-2548a2de6b7f.png">
</p>

# Machine Learning Models Applied

The following algorithms were tested:

- Average Model
- Linear Regression
- Regularized Linear Regression – Lasso
- Random Forest Regressor
- XGBoost Regressor

# Machine Learning Model Performance

## Single Model Performance

| Model | MAE | MAPE | RMSE |
|---|---:|---:|---:|
| Random Forest Regressor | 684.564904 | 0.100777 | 1019.742124 |
| XGBoost Regressor | 843.112293 | 0.122
