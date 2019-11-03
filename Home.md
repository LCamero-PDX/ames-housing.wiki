This project is multivariate regression assignment from my Master's program at Northwestern University. 

**Introduction:**

In this report, our objective is to provide approximations of values for the typical home in Ames, Iowa. First, we defined the sample population by using drop conditions to limit our sample population to the observations that best serve our purpose. We then created a waterfall to exclude these drop conditions and defined our sample population.

Next, we completed simple linear regression models after observing our variables in an exploratory data analysis (EDA) and selected two variables that we believe will be good predictors of sale price using descriptive statistics. We fit two simple linear regression models and assessed their goodness of fit.

After analyzing and selecting our two predictor variables, we combined our two simple linear regression models into a multiple regression model and assessed the goodness of fit of this output. We, furthermore, examined the goodness of fit of our model by neighborhood to evaluate which neighborhood the model would perform best in.

Finally, we transformed the response variable from sale price to the natural logarithm of sale price and compared the new model outputs to the un-transformed version of our response variable to understand which form of sales price should be utilized in our model. The EDA and models were built in R programming language.

**Data:**

We used a data set from the Ames Assessor’s Office for individual resident properties sold in Ames, Iowa from 2006 to 2010. In the data survey and data quality check, we observed several housing qualities that could be excluded from our analysis to better target the population and created a waterfall drop condition subset of our data. Our eligible population required that we have one family homes in normal sales condition on a paved road. Similarly, houses in the refined data set had to be built after 1920 with a general living area of less than 800 square feet and have typical home functionality. Narrowing our population decreased our number of observations from 2,930 to 1,688.

**Conclusions:**

We have discovered that the quality index and the total square feet are good predictor variables in the objective to estimate the value of homes in Ames, Iowa. We have observed that a multiple regression using both variables will provide us a better estimation since the model is better fit. Additionally, we have discovered that our models improve if we transform the response variable, sales price, by taking its natural log. Since we have seen an improvement in our model by adding predictor variables, we may want to include another variable and test the fitness of that model.



