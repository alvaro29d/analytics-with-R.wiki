###linear model

>y1 = B0 + B1x1 + E1

```flow
st=>start: Start
e=>end
op=>operation: My Operation
cond=>condition: Yes or No?

st->op->cond
cond(yes)->e
cond(no)->op
```

>SSE = Sum Square Error

>RMSE = Root-Mean-Square Error = sqrt(SSE/numberObservations) ó sqrt(mean((predicted-testValue)^2))

>SST = Sum Square Total Error = baseline model, don't use variables, only mean

>R-squared = 1 - (SSE/SST) = from 0 (no improvement over baseline) to 1 (perfect predictive model)

>Correlation 
- +1 = perfect positive linear relationship
- 0 = no positive linear relationship
- -1 = perfect negatve linear relationship

###Create the Model

funcion linear regresion model 
>lm(dependentVariable ~ independentVariable, data=dataset)

>model1 = lm(Price ~ AGST, data=wine)

multiple independent variables
>model3 =  lm(Price ~ AGST +  HarvestRain + WinterRain + Age + FrancePop, data= wine)

To create a linar model using all the variables but the dependent variable
>lm(dependentVariable ~ ., data=dataset)


Ro create a model with all variables but some numeric variables
SongsLog2 = glm(Top10 ~ . - loudness, data=SongsTrain, family=binomial)

To create a model with all variables but some factor variables, the negative operand doesn't work because we might get different values in the test set that the training set has never seen.
>nonvars = c("year", "songtitle", "artistname", "songID", "artistID")

>SongsTrain = SongsTrain[ , !(names(SongsTrain) %in% nonvars) ]

Step command, automatic selects independent variables from a model
>modelStep = step(model1)

Analize linear model (residuals, B0,B1,..., R-square, Adjusted R-square)
>summary(lm)

Residuals
>model1$residuals

###Coefficients

- Estimate: Intercept(B0), independentVariables(B1,...) (Beta values y1 = B0 + B1x1 + E1)
  * A coefficient of 0 means the variable doesn't change the prediction for the dependent variable
- Std. Error
- t value
- Pr(>|t|)
- Multiple R-squared = R-squared for multiple linear regresion, always increases adding new variables
- Adjusted R-squared = Decrease when a variable doesn't add value
- Multiple R-squared - Adjusted R-squared = explains how much the model explains the variation.

###Correlation

Correlation (+1 positive, 0 no correlation, -1 negative)
>cor(wine$Age, wine$FrancePop)

Correlation beetween all variable
>cor(wine)

To make predictions you need
- training data
- test data
  * Accuracy it's called 'Out-of-sample Accuracy'

###Predict

predict command
>predictTest = predict(nameOfTheModel, newdata=testVariables)

>predictTest = predict(model1, newdata=wineTest)

Predict on train data
>predictTrain = predict(model1)

###Compute Indexes

compute Sum Square Errors 
>SSE = sum((wineTest$Price - predictTest)^2)

>SSE = sum(model1$residuals^2)

>SST = sum((wineTest$Price - mean(wine$Price))^2)

Out-of-sample R-squared
>R2 = 1 - SSE/SST

-Out-of-sample R-squared can be negative

Out-of-sampre Root Mean Square Error
>RMSE = sqrt(SSE/nrow(wineTest))

>RMSE = sqrt(mean((PredictedTest-test$dependent)^2))

###Example

To compute R2 of a model with the testing data (Out-of-sample R-squared)
>tempPredict = predict(climateStep, newdata = test)

>SSE = sum((tempPredict - test$Temp)^2)

>SST = sum( (mean(train$Temp) - test$Temp)^2)

>R2 = 1 - SSE/SST

Relative error betweeen the estimate (our prediction) and the observed value 
>Relative_error = (ObservedValue - EstimatedValue)/ObservedValue

## Factor Unordered Variables

A factor unordered variblae is represented by binary variables
The value with most occurences it's called reference variable, will have 0 on the binary variables.
All the other values will have a binary variable, with value 1 (when belongs to it) and 0.

The reference varible (raceeth, value="White") it's defined with
>pisaTrain$raceeth = relevel(pisaTrain$raceeth, "White")

## Log and exp

When the dependant variable is skewed, the farest values impact in the R^2 index, it's recomended to work with the log function of the dependent variable instead.

EX:
>plot(FluTrain$Queries, log(FluTrain$ILI))

>FluTrend1 = lm(log(ILI)~Queries, data=FluTrain)

>Correlation = cor(FluTrain$Queries, log(FluTrain$ILI))

>PredTest1 = exp(predict(FluTrend1, newdata=FluTest))


##Time Series Models

Use "zoo" package which provides a numbre of methods

Install package
>install.packages("zoo")

loadLibrary
>library(zoo)

Example:
>ILILag2 = lag(zoo(FluTrain$ILI), -2, na.pad=TRUE)

>FluTrain$ILILag2 = coredata(ILILag2)

>FluTrend2 = lm(log(ILI)~Queries+log(ILILag2), data=FluTrain)

In these commands, the value of -2 passed to lag means to return 2 observations before the current one; a positive value would have returned future observations. The parameter na.pad=TRUE means to add missing values for the first two weeks of our dataset, where we can't compute the data from 2 weeks earlier.