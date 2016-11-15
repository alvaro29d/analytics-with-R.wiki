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

predict test
>predictTest = predict(QualityLog, type="response",newdata=test)

To evaluate results
>summary(predictTrain)

>tapply(predictTrain, qualityTrain$PoorCare, mean)

##Threshold

Confusion matrix (classification matrix)

|               | Predicted = 0       | Predicted = 1        |
| ------------- |:-------------------:| :-------------------:|
| **Actual=0**  | True Negatives (TN) | False Positives (FP) |
| **Actual=1**  | False Negatives (FN)| True Positives (TP)  |


True positive rate - Measures the percentage of actual positive P(y = 1) cases classified correctly.
>Sensitivity = TP / (TP + FN)

True negative rate - Measures the percentage of actual negative P(y = 0) cases classified correctly
>Specificity = TN / (TN + FP)

False Negative Error Rate
>FN/(TP + FN)

False Positive Error Rate
>FP/(TN + FP)

Overall accuracy
>(TN + TP)/N

Overall error rate
>(FP + FN)/N


###Example:

**Threshold = 0.5**

Used to calculate the baseline model

> table(qualityTrain$PoorCare, predictTrain > 0.5)

|   | FALSE | TRUE |
|---|---|---|
|  0    | 70    | 4 |
|  1    | 15   | 10 |

>Sensitivity = 10/25 =  0.4

>Specificity = 70/74 = 0.9459459

Accuracy
>Accuracy = (70 + 10)/(70 + 4 + 15 + 10)

BaseLine model Accuracy
>BaseAccuracy = (70 + 4)/(70 + 4 + 15 + 10)

---

**Threshold = 0.7**

(Higher = sensitivity goes down, specificity up)

> table(qualityTrain$PoorCare, predictTrain > 0.7)

|   | FALSE| TRUE|
|---|---|---|
|  0| 73| 1
|  1| 17| 8

>Sensitivity = 8/25 =  0.32

>Specificity = 73/74 = 0.9864865

---

**Threshold = 0.2**

(Lower = sensitivity goes up, specificity down)

> table(qualityTrain$PoorCare, predictTrain > 0.2)

| |   FALSE| TRUE|
|---|---|---|
|  0    |54   |20|
|  1     |9   |16|

>Sensitivity = 16/25 =  0.64

>Specificity = 54/74 = 0.7297297


##ROC (Receiver Operator Characteristic) Curve

Shows how the Sensitivity and (1 - Specificity) interact with diferent theshold value

point (0,0) threshold = 1; Sensitivity = 0, Specificity = 1
point (1,1) threshold = 0; Sensitivity = 1, Specificity = 0


Install and load ROCR library
> install.packages("ROCR")

> library(ROCR)

First argument: Prediction made with the model, second argument: true outcomes
> ROCRpred = prediction(predictTrain, qualityTrain$PoorCare)

Defines what we like to plot in the ROC plot (true positive rate, false positive rate)
> ROCRperf = performance(ROCRpred, "tpr","fpr")

Plot the Roc Curve
> plot(ROCRperf

add colors and threshold labels (increments of the labels, and posicion of the labels)
> plot(ROCRperf,colorize=TRUE, print.cutoffs.at=seq(0,1,0.1), text.adj=c(-0.2,1.7))


### Area Under the ROC Curve (AUC)

Meassure of the quality of prediction - The AUC of a model has the following nice interpretation: given a random patient from the dataset who actually received poor care, and a random patient from the dataset who actually received good care, the AUC is the perecentage of time that our model will classify which is which correctly.

>Pure guessing AUC = 0.5

>best AUC (all area) = 1 

Compute UAC
>auc = as.numeric(performance(ROCRpredTest, "auc")@y.values)


#Joint Possibilities

create a dataframe with the possibilities
>Possibilities = data.frame(sex=c(0,0,1,1),control=c(0,1,0,1))

Use the ':' operand to create the joined variable
>LogModel2 = glm(voting ~ sex + control + sex:control, data=gerber, family="binomial")

Use the model with the 'possibilities'
>predict(LogModel2, newdata=Possibilities, type="response")


