###Formulas 

>P(y = 1) = 1 / ( 1 + e^(Bo + B1X1 + B2X2 + ...) )

>Odds = e^(Bo + B1X1 + B2X2 + ...)

>logit = log(Odds) = log(e^(Bo + B1X1 + B2X2 + ...)) == (Bo + B1X1 + B2X2 + ...)

The bigger the Logit is, the bigger P(y = 1)


###Create the model

To create the model
>QualityLog = glm(PoorCare ~ OfficeVisits + Narcotics, data=qualityTrain, family=binomial)

###Coefficients

- Estimate
  * positive values indicates more probability p(y = 1)

- AIC
  * Measure of the quality of the model like the Adjusted R-squared
  * Only usefull between model of the saem dataset
  * Minimum value better

###Predict

Predictions, type="response" return probabilities
>predictTrain = predict(QualityLog, type="response")

To evaluate results
>summary(predictTrain)

>tapply(predictTrain, qualityTrain$PoorCare, mean)

###Threshold

|               | Predicted = 0       | Predicted = 1        |
| ------------- |:-------------------:| :-------------------:|
| **Actual=0**  | True Negatives (TN) | False Positives (FP) |
| **Actual=1**  | False Negatives (FN)| True Positives (TP)  |
