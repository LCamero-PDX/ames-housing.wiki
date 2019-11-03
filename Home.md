This project is multivariate regression assignment from my Master's program at Northwestern University. 

**Introduction:**

``In this report, our objective is to provide approximations of values for the typical home in Ames, Iowa. We used a data set from the Ames Assessor’s Office for individual resident properties sold in Ames, Iowa from 2006 to 2010. We are beginning to build regression models to estimate the home sale price.
First, we defined the sample population by using drop conditions to limit our sample population to the observations that best serve our purpose. We then created a waterfall to exclude these drop conditions and defined our sample population.
Next, we completed simple linear regression models after observing our variables in an exploratory data analysis (EDA) and selected two variables that we believe will be good predictors of sale price using descriptive statistics. We fit two simple linear regression models and assessed their goodness of fit.
After analyzing and selecting our two predictor variables, we combined our two simple linear regression models into a multiple regression model and assessed the goodness of fit of this output. We, furthermore, examined the goodness of fit of our model by neighborhood to evaluate which neighborhood the model would perform best in.
Finally, we transformed the response variable from sale price to the natural logarithm of sale price and compared the new model outputs to the untransformed version of our response variable to understand which form of sales price should be utilized in our model. The EDA and models were built in R programming language.

**Data:**
We used a data set from the Ames Assessor’s Office for individual resident properties sold in Ames, Iowa from 2006 to 2010. In the data survey and data quality check, we observed several housing qualities that could be excluded from our analysis to better target the population and created a waterfall drop condition subset of our data. Our eligible population required that we have one family homes in normal sales condition on a paved road. Similarly, houses in the refined data set had to be built after 1920 with a general living area of less than 800 square feet and have typical home functionality. Narrowing our population decreased our number of observations from 2,930 to 1,688.

**Data Survey:**
In our data survey, we used our data dictionary to observe the different categorical variables to eliminate some units and better target the type of home value we would like to predict. We chose a normal sales condition since other conditions might not provide the real value of the house. This eliminated 423 observations. We selected single family homes built after 1920 on paved roads since we are targeting the typical home. Targeting single family homes decreased our population by 505 records. 01: Not SFR 505 02: Non-Normal Sale 423 03: Street Not Paved 6 04: Built Pre-1920 121 05: Not typical functionality 137 06: LT 800 SqFt 50 99: Eligible Sample 1688

**Initial Exploratory Data Analysis:**
We considered eliminating records based on sale price since there is a large jump between the 75th percentile and the 100th percentile, but after observing records on homes sole for greater than $600,000, we observed that those homes had extra amenities and concluded that these were outliers.
We detected questionable data with the variables wood deck square feet, finished basement square feet, and total rooms above ground with extreme one-off outliers illustrated in the image below.
We have compared the outputs of changing our response variable and using the natural log of sales prices. We compared how three potential predictor variables changed with this transformation and found the results with the natural log of sales price to be more manageable. Below is an illustration of the comparison between sale price and the natural log of sale price in relation to overall quality.

**Sample Definition:**
In the data survey and data quality check, we observed several housing qualities that could be excluded from our analysis to better target the population and created a waterfall drop condition subset of our data. Our eligible population required that we have one-family homes in normal sales condition on a paved road. Similarly, houses in the refined data set had to be built after 1950 with a general living area greater than 800 square feet and have a basement. Narrowing our population decreased our number of observations from 2,930 to 1,470 as shown in Figure 1.

**Exploratory Data Analysis:**
We have explored ten variables to assess which two would be the best possible predictors for the response variable. Initially, we thought Lot Area would be a good predictor since it is a continuous variable and would vary and affect the value of the home. Figure 2 illustrates that extreme outliers and positive skewness complicate this assumption. Clearly, lot area does not have a strong correlation with sale price.
Figure 2: EDA of Lot Area with blue line as lowess smoother and red line depicting ordinary least squares
We looked at the quality index we had created next. The quality index was a metric that we had calculated by taking the two ordinal variables of overall condition and overall quality and multiplying them. As you can see in Figure 3, this variable illustrates almost a normal distribution with a slight positive skew and a higher correlation to sales price.
Figure 3: EDA of Quality Index with blue line as lowess smoother and red line depicting ordinary least squares
Finally, we observed the total square feet variable that we had created by adding the basement finished and unfinished square feet with the above ground living area and assesed our new variable and its relationship with sales price to find that this also visually appears to be a good predictor variable with homoscedastic variance. The total square feet is positively skewed with the median square feet being around 2,000.
Figure 4: EDA of Total Square Feet with blue line as lowess smoother and red line depicting ordinary least squares
Simple Linear Regression Models:
Using our chosen predictor variables of total square feet and quality index we fit two simple linear regression models and assessed their goodness of fit. We assess the goodness of fit of our models using the Q-Q plot to check if the residuals follow a normal distribution and the predictor versus residuals scatterplot to see if there is a relationship.
Model #1: Quality Index:
The scatterplot for the Predictor and the residuals illustrates a funnel. This means that the span of the residuals is increasing as the predictor value increases and suggests that we may want to transform a variable. The Q-Q plot in figure 6 illustrates normality between -1 and 1, but the residuals do not follow a normal distribution above and below this range. The R-squared for this model is 0.3743, much higher than the Lot Area variable which was another criteria used to pick these two predictor variables.
Figure 5: Descriptive Statistics of simple linear regression on Quality Index
Figure 6: Q-Q plot and Residual vs. Predictor plot for Quality Index simple linear regression with blue line as lowess smoother and red line depicting ordinary least squares
Model #2: Total Square Feet
The scatterplot for the Predictor and the residuals is visually correlated with the lowess line and the OLS line very close in the range of 1000 to 4000. The Q-Q plot in figure 6 illustrates normality between -2 and
2, but the residuals do not follow a normal distribution above and below this range. The R-squared for this model was 0.6266. We may need to transform a variable.
Figure 7: Descriptive Statistics of simple linear regression on Total Square Feet
Figure 8: Q-Q plot and Residual vs. Predictor plot for Quality Index simple linear regression with blue line as lowess smoother and red line depicting ordinary least squares
Model #3: Multiple Linear Regression Model
Looking at the Q-Q plot in Figure 10, we see that the multiple regression works better than either of the simple linear regressions because the residuals follow a normal distribution between -3 and 2. Similarly, the adjusted R-squared in Figure 9 is 0.7163 which is higher than either of the R-squared outputs in Model 1 and Model 2. Although the model has improved by adding a variable in this case, we will not always get the same outcome and must test the adjusted R-squared when creating a multiple regression model.
Figure 9: Descriptive Statistics of simple linear regression on Total Square Feet and Quality Index
Figure 10: Q-Q plot for Total Square Feet and Quality Index
Log SalePrice Response Models:
We will now transform our response variable and refit our models to test if the natural log of sales price produces a better fit for our predictors than the untransformed.
Model #4: Quality Index and the natural log of Sales Price:
As shown in Figure 11, transforming the sales price using the natural log improves the fit of the model for the Quality Index. The Q-Q plot shows that the residuals are very close to forming a normal distribution. In addition, the R-Squared is 0.4033 which is higher than the untransformed model. Quality index has the most improved fit after the transformation in comparison to the other two models.
Figure 11: Goodness of Fit test comparing Sales Price and the Natural Log of Sales Price
Model #5: Total Square Feet and the natural log of Sales Price:
Figure 12 illustrates an improvement in the fit of the model after transforming our response variable as well. We see an improved linearity when comparing the OLS line and the lowess line in the predictor versus residuals scatterplot. We also can see an in increase in normality of the residuals shown in the Q-Q plot. Our R-squared statistic has decreased from 0.6266 to 0.5958.
Figure 12: Goodness of Fit test comparing Sales Price and the Natural Log of Sales Price
Model #6: Multiple Regression and the natural log of Sales Price:
Finally, we observe how our multiple regression performs using a natural log of sales price. We see that our adjusted R-squared has decreased from 0.7163 to 0.708. Our Q-Q plot shows us that our normality for our residuals has improved since our residuals are linear.
Figure 13: Q-Q Plot Sales Price and the Natural Log of Sales Price

Comparison and Discussion of Model Fits:
Interpreting the two summary statistics of the multiple linear regression, we can see that the model performed better when we used the natural log of our response variable. The Adjusted R-Squared was higher at 0.8526 rather than 0.8332. Similarly, our standard error decreased. To compare the Mean Absolute Error (MAE) and the Mean Squared Error (MSE) normalized, we must convert the Sale Price back to the untransformed version. Once converted, we can see that the natural log of Sale Price is a better overall response variable for the model since both the MAE and MSE are lower than the untransformed model. Generally, if the values of a variable range over one order of magnitude, using a log transformation will be beneficial. None of our other variables vary as greatly as the Sales Price, so we will only manipulate the response variable for this model.
Figure 16: Summaries of MLR with Sales Price and the log of Sales Price as response variables
Conclusions:
We have discovered that the quality index and the total square feet are good predictor variables in the objective to estimate the value of homes in Ames, Iowa. We have observed that a multiple regression using both variables will provide us a better estimation since the model is better fit. Additionally, we have discovered that our models improve if we transform the response variable, sales price, by taking its natural log. Since we have seen an improvement in our model by adding predictor variables, we may want to include another variable and test the fitness of that model.



