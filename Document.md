# **Exploratory Data Analysis (EDA)**

Exploratory Data Analysis on the customer spending dataset was to gain insights into the distribution of features, identify correlations between different variables and visualize the relationships between features

The key statistical measures are shown in the table below

|        | Age                | Annual Income          | Spending Score  | Estimated Savings  | Credit Score | Loyalty Years |            
| ------ | ------------------ | ---------------------- | ---------------------- | ------------ | ------------- | ---------- |
| count  | 200.000000         | 200.000000             | 200.000000             | 200.000000   | 200.000000    | 200.000000 |
| mean   | 38.850000          | 60.560000              | 50.200000              | 40.247950    | 743.680000    | 5.930000   |
| std    | 13.969007          | 26.264721              | 25.823522              | 21.333448    | 155.176727    | 1.570808   |
| min    | 18.000000          | 15.000000              | 1.000000               | 6.460000     | 300.000000    | 2.000000   |
| Q1     | 28.750000          | 41.500000              | 34.750000              | 28.800000    | 697.000000    | 5.000000   |
| median | 36.000000          | 61.500000              | 50.000000              | 36.410000    | 833.000000    | 6.000000   |
| Q3     | 49.000000          | 78.000000              | 73.000000              | 44.967500    | 850.000000    | 7.000000   |
| max    | 70.000000          | 137.000000             | 99.000000              | 120.560000   | 850.000000    | 9.000000   |

![Distribution of spending score](Figures/1_Distribution_of_spnding%20score.png)
*Distribution of spending score*

This density plot (figure 1) illustrates the probability distribution of the Spending Score among customers. The plot exhibits a bell curve shape, with the highest density concentrated around a spending score value of 50. This suggests that most customers’ spending score fall within this range, indicating that the most common spending behavior by customers is moderate, falling squarely in the middle of the spectrum.

The smooth, bell-shaped taper on both sides towards the extremes scores near 0 and 100, reveals that exceptionally low and high spenders are progressively less frequent. This unimodal distribution is advantageous for regression-based predictive models, as it implies a continuous and centralized relationship with predictor variables.

![Correlation Heat map](Figures/2_Correlation%20heatmap.png)

*Correlation Heat map for Numerical Variables*

Loyalty years  (0.53) and Estimated savings (-0.52) are the the variables with the strongest correlation with spending score. Age(-0.33) and Credit score(-0.3)  have  moderate correlation to spending score. This reveals that younger, loyal customers who save less tend to be the highest spenders. Annual income(0.0099) appears to have almost no correlation to spending score, suggesting that financial capacity does not directly translate to higher spending behavior in this dataset.

Financial variables are also seen to have strong correlations with each other 
- Annual income and Credit score (0.75), Credit score and Estimated savings  (0.69), Annual income and Estimated savings (0.81)
This indicates multicollinearity between the financial variables.

## **Visualizations**
![Bar and box plots](Figures/3_bar%20and%20boxplots.png)

- *Bar plot of Loyalty years vs spending score* 
- *box plot of preferred category vs spending score*

The bar plot in Figure 3tracks how the Average Spending Score changes with a customer's Loyalty years. The trend reveals a clear positive relationship that appears to plateau. There is a steep increase in average spending score from new customers (2 years) to those with moderate tenure (5-6 years), indicating that loyalty is earned and rewarded with greater spending. The trend plateaus at 7 years suggesting a point of diminishing returns on loyalty. The initial years are crucial for building spending engagement, but after a certain threshold, spending habits become entrenched and no longer increase with time

The box plot in figure 3 analyses the relationship between customers' Preferred Product Category and their Spending Score.  Higher spenders typically comprise of people who prefer luxury while those who prefer budget spend the least. Luxury is an interesting category as it has the highest median score and also the smallest interquartile range (IQR).   The distribution of the different categories clearly indicate that they significantly affect spending behaviour

![Scatter plots of Numeric variables](Figures/4_scatterplots.png)

*Scatter plots of Numeric variables against Spending score*

The most sticking thing is how the different preferred category align in this plots, proving how essential they are to spending score.
- Estimated savings, Age and  Credit score have a negative relationship with spending score which decreases respectively.
- Annual income as already seen from the correlation heatmap it has no relationship with spending score.

![scatter plots of financial variables](Figures/5_scatter%20plots%20of%20financial%20variables.png)

*scatter plots of financial variables*

Figure 5 visualizes the relationship between financial variables. Their is a strong linear relationship between the variables.
This suggests that if a regression model is to be fitted one of the variables have to be dropped to eliminate multi collinearity.

![Bar plots of Gender and Age group](Figures/6_Bar%20plots%20of%20Gender%20and%20Age%20group%20against%20Spending%20score.png)

*Bar plots of Gender and Age group against Spending score*
- The bar plot for gender indicates that females spend slightly more than their male counterparts
- The bar plot of Age group shows that each age group spends distinctively from one another. This suggests that further analysis on age group is necessary to uncover the spending patterns and power for each age group

# **Statistical Analysis**
## (A) Hypothesis Testing

1. Is the average spending score between Males and females different?
    - H0: Their is no difference
    - H1: Their is a difference
    - Alpha = 0.05
    - Test: independent ttest

**Results :**
T-Statistic: -0.8190 and  P-Value: 0.4137
- The P-Value of 0.4137 > 0.05 hence we fail to reject H0, concluding that their is no significant difference in average spending between males and females
- 0.4137 is 8 times greater than our alpha of 0.05. This means their is a 41% probability that the diffrence occured purely by chance
- This confirms the results of the mean score Females(51.53) and Males(48.51), a diffrence of 3 points
- On a scale of 1-100 the diffrence translates to 3% of the entire scale, practicaly negliable. It is hard to argue that is a meaninful real world diffrence


2.  Are all the numeric variables significant predictors of spending score?
    - H0: Their is no linear relationship
    - H1: Their is linear relationship
    - Alpha = 0.05 or 95%
    - Test: peason correlation

**Results :** 

| variable          | correlation | p-value |
| ----------------- | ----------- | ------- |
| Age               | -0.3272     | < 0.001 |
| Annual Income     | 0.0099      | 0.8893  |
| Estimated Savings | -0.5155     | <0.001  |
| Credit Score      | -0.2959     | < 0.001 |
| Loyalty Years     | 0.5333      | <0.001  |
- As already confirmed by the correlation heatmap Annual income has almost zero correlation. The test proves its insignificance as it has a p-value of 0.8893 way above 0.05, we fail to reject the null hypothesis and conclude that their is no statistically significant linear relationship with spending score

- For the other numerical variables, they all have p-values less than 0.05 indicating they are all significant predictors of spending score hence We reject H0 and conclude their is statistically significant linear relationship with spending score

## (B) Gender against Preferred Category
1. How does both gender compare in terms of number purchases per category
2. What is the average spending per category for each gender

![preferred category against spending score](Figures/7_Bar%20charts%20of%20%20preferred%20category%20against%20spending%20score.png)

*bar charts of  preferred category against spending score*
### **Insights**
1. Budget
     -  Females make about 59% of the purchases in budget yet males score slightly higher in average spending
     -  This suggests that males who shop in the budget category still tend to pick high-priced budget items compared to females who shop more frequently but at lower values
2.  Electronics
     - Females lead in purchases at around 54% and also slightly lead in average spending scores
     - In this category women dominate in both purchases and in value of spending indicating that they shop Electronic products more often than males and they also purchase high value products than men.
3. Fashion
     - Females dominate in count of purchases with 53% and also dominate in average spending scores.
     - Similar to Electronics females are consistent in both volume and value but this time round the difference in value is much higher than in Electronics compared to men
     - Fashion is a female-driven category in every dimension
4. Luxury
     - Females make up almost 60% of the purchases but when it comes to scores males score higher in average spending despite making up only 40% of the purchases
     - This is an interesting finding as their  is fewer male luxury purchases but each purchase is of a higher value
*Overall :*

- While females dominate purchase frequency across all categories, males tend to spend more per transaction
- This pattern suggests that males are selective but high-value buyers, while females are consistent and frequent buyers. 
- What is the average spending per category for each gender

## (C) Age Group against Preferred Category
1. How does both the different age groups compare in terms of number purchases per category
2. What is the average spending per category for each age group

| Category    | 18-25 | 26-35 | 36-50 | 51-65 | 65+  |
| ----------- | ----- | ----- | ----- | ----- | ---- |
| Budget      | 14.81 | 22.22 | 33.33 | 25.93 | 3.7  |
| Electronics | 3.85  | 0.00  | 55.13 | 26.92 | 14.1 |
| Fashion     | 43.90 | 56.10 | 0.00  | 0.00  | 0.0  |
| Luxury      | 24.07 | 57.41 | 18.52 | 0.00  | 0.0  |

*Percentage of purchases by age group*

| Preferred Category<br> | 18-25 | 26-35 | 36-50 | 51-65 | 65+   |
| ---------------------- | ----- | ----- | ----- | ----- | ----- |
| Budget                 | 44.00 | 39.67 | 22.44 | 14.86 | 14.00 |
| Electronics            | 49.33 | 0.00  | 35.84 | 39.43 | 50.27 |
| Fashion                | 39.28 | 45.26 | 0.00  | 0.00  | 0.00  |
| Luxury                 | 81.31 | 83.48 | 84.30 | 0.00  | 0.00  |

*Average spending score by age group*
### **Insights**
1. Budget
    -  This is the only category with representation across all 5 age groups making it the most diverse category
    - *36-50* dominates with 33.33% of purchases followed by *51-65* at 25.93%. The younger age groups *18-25 and 26-35* also performs well with a 14.81%   and 22.22% respectively.
    - On the value of purchases the average spending declines consistently with age from 44*18-25* all the way down to 14*65+*, confirming younger budget customers buy higher valued budget items despite being fewer in numbers

2. Electronics
    -  Purchases for Electronic products are heavily concentrated in the *36-50* age group with 55.13%. This points to middle aged adults as the primary Electronic buyers.*51-65* also have a decent representation of 26.92% placing the as the second target for Electronic products
    - The *26-35* age group makes zero purchases, a surprising gap given this generation is typically mostly tech-engaged
    - Despite age group *65+ and 18-25* having low purchases of 14.1% and 3.85% respectively, they lead in  value of their purchases.
    - Age group *51-65* maintains a relative stable spending score and the plot twist age group *36-50* falls behind in value of their purchases
    - This suggests that older electronic customers invest in higher-value products and young customers *18-25* purchase high value Electronics pointing to why the age group *26-35* has no purchases

3. Fashion
    -  Exclusively a young category 43.9% from *18-25* and 56.1% from *26-35*, with zero purchases from age 36 and above
    - The value of the purchases inclines consistently with age, meaning older young adults buy more expensive fashion items
    - This suggests fashion is driven by young professionals who have disposable income than students.

4. Luxury
    -  Purchases are concentrated in the *26-35* category with a 57.41% followed by *18-25* with a 24.07% and *36-50* with a 18.52%
    - The most sticking insights is that value of spending increases with age as reflected by the inclining average spending score: 81.31 -> 83.48 -> 84.30.
    - This indicates that older customers in this category spend more per purchase despite being fewer.
    - Zero purchases from age groups 51 and above confirms that luxury is a young generation preference in this dataset
### *Overall*
- Age is a powerful predictor of shopping behaviour
- Fashion and Luxury are exclusively youth-driven categories(under 50)
- Electronics and Budget serve older customers and budget is the only universally inclusive category.

# **(D) Revenue Potential Scores**
### **Formular**:
### Revenue = Population X %S(count, cat) X AS(avg, cat)
### where
- Population = Total population within a specific age group
- %S(count, cat) = The percentage of customers in an age group who purchased in a category
- AS(avg, cat) = The average spending score on a specific category
- Revenue  = The total revenue potential for a specific age group within a specific category

| Category    | 18-25    | 26-35     | 36-50     | 51-65    | 65+     |
| ----------- | -------- | --------- | --------- | -------- | ------- |
| Budget      | 24762.32 | 52888.04  | 46371.36  | 10788.95 | 621.60  |
| Electronics | 7216.98  | 0.00      | 122503.27 | 29720.76 | 8505.68 |
| Fashion     | 65526.90 | 152345.16 | 0.00      | 0.00     | 0.00    |
| Luxury      | 74371.00 | 287555.21 | 96796.63  | 0.00     | 0.00    |

*Revenue potential per category by age group*

![bar charts of revenue potential](Figures/8_bar%20charts%20of%20revenue%20potential.png)

*bar charts of revenue potential*
### **Insights**
#### Left Chart - Revenue Potential by category
- Luxury dominates with a revenue potential nearly 450,000. This is more than double the revenue potential of fashion of about 220,000.
- Electronics sits comfortably at third place and Budget is the lowest at about $140,000 despite being the only category spanning all age groups
- This indicates that supermarkets should stock and invest heavily on Luxury products as they generate the highest revenue potential despite having fewer customers
### Right Chart - Revenue Potential by Age Group
***26-35*** is the most valuable age group by far at about $490,000, driven almost entirely by the Luxury category. ***35-50*** group comes second at about $260,000 which is more balanced across categories. 

Key Observations:
- ***18-25-*** decent potential mostly from Fashion and Luxury
- ***26-35-*** Luxury and Fashion driven, highest overall potential
- ***36-50-*** more balanced, Electronic and Luxury contribute strongly
- ***51-65 and 65+ -*** very low potential almost negligible
### Business Recommendation
They should prioritize Luxury product stock and direct marketing efforts towards the 26-35 age group for maximum revenue return. The 36-50 group is a strong secondary target, particularly for Electronics. Customers aged 51 and above represent minimal revenue potential and require a different lower-investment strategy focused purely on Budget items


# **ANALYZING CUSTOMER SPENDING SCORE USING MULTIPLE LINEAR REGRESSION**

|                                | coef     | std error | t value | p value | 0.025   | 0.975   |
| ------------------------------ | -------- | --------- | ------- | ------- | ------- | ------- |
| const                          | -17.3878 | 4.599     | -3.781  | < 0.001 | -26.476 | -8.300  |
| Estimated Savings              | -0.2548  | 0.048     | -5.346  | <0.001  | -0.349  | -0.161  |
| Credit Score                   | 0.0168   | 0.004     | 3.757   | <0.001  | 0.008   | 0.026   |
| Loyalty Years                  | 11.9301  | 0.991     | 12.043  | <0.001  | 9.973   | 13.887  |
| Age Group_26-35                | -8.7263  | 2.523     | -3.459  | 0.001   | -13.712 | -3.741  |
| Age Group_36-50                | -23.9396 | 3.926     | -6.098  | <0.001  | -31.697 | -16.182 |
| Age Group_51-65                | -42.2411 | 5.175     | -8.163  | <0.001  | -52.466 | -32.016 |
| Age Group_65+                  | -52.9915 | 6.191     | -8.559  | <0.001  | -65.226 | -40.757 |
| Preferred Category Electronics | 10.8872  | 2.951     | 3.690   | <0.001  | 5.056   | 16.718  |
| Preferred Category Fashion     | 12.1760  | 3.813     | 3.194   | 0.002   | 4.642   | 19.710  |
| Preferred Category Luxury      | 25.9453  | 4.238     | 6.122   | <0.001  | 17.571  | 34.319  |

## Model Performance
The model explained 93.1% (R-squared = 0.93) of the variance in spending score with an adjusted R-squared of 0.926, confirming the model generalizes well and is not overfitted. The F-statistic of 227.9 with a p-value of <0.001 confirms the model is highly statistically significant as a whole
##### *Loyalty Years (coef=18.69)*
The strongest positive predictor in the dataset, each additional year increases the spending score by about 18.69 points holding other variables constant
##### *Estimated Savings (coef=-5.42)*
Each additional unit increases in savings reduces spending score by 5.42 points. Customers who save more spend less, which is intuitively logical
##### *Credit Score(coef=2.59)*
A small but positive effect. Higher credit score customers tend to spend slightly more.
##### *Age Group*
All groups spend significantly less than the baseline group of (18-25) and the effect worsens with age
  1. 26-35: -8.73 points
  2. 36-50: -23.94 points
  3. 51-65: -42.24 points
  4. 65+ : -52.99 points
##### *Preferred Category*
All categories spend more than the baseline (budget)
   1. Electronic: +10.89 points
   2. Fashion: +12.18 points
   3. Luxury: +25.95points

### Conclusion

Loyalty Years and preferred category (particularly Luxury) are the strongest drivers of spending score. Age group has a strong negative relationship with spending score. Estimated savings negatively impacts spending as expected. Together these predictors form a reliable and interpretable model for understanding and predicting customer spending behaviour.

## Prediction Accuracy
| Metrics | Value             |
| ------- | ----------------- |
| MSE     | 63.38717493471751 |
| RMSE    | 7.961606303675    |
| MAE     | 6.614135007861381 |
- RMSE of 7.96 means the model's predictions are on average 8 points off on a scale of 1-100 roughly 8% error
- MAE of 6.61 means the typically absolute error is about 6-7 points
- Both metrics are consistent with each other suggesting no extreme outliers are heavily distorting predictions


## Model Assumptions
1. Linearity
    - The residuals vs fitted values plot shows points scattered randomly around the zero line with no clear funnel shape or a curve.
    - The lowess curve runs very close to zero throughout with a very slight curve at the lower end.
    - This suggests that the assumption is substantially met
2. Normality
     - The Q-Q plot shows points follow the red reference line very closely with minor deviations at the tail ends.
     - The assumption is met as its further supported by the model summary showing Prob(Omnibus): 0.902,  Skew: 0.080, Prob(JB): 0.859 and Kurtosis: 2.858 all confirming the residuals are approximately normaly distributed

3. Homoscedasticity
     - Breusch-pagan test was used and it generated a p-value: 0.0082927 which is less than 0.05 proving the assumption is violated
     - To correct this, I applied HC3 robust standard errors to the model. This adjusts the standard errors and ensures reliable inference without changing the model coefficients or R-Squared

4. Independence of Errors
    - The residuals produced a Durbin-Watson value of 2.124. This is ver close to the ideal value of 2 indicating no autocorrelation in the residuals
    - The Assumption of Independence of Errors is fully met

5. Multicollinearity
     - All the VIF values were below 10 indicating no severe multicollinearity exists among the predictors
 