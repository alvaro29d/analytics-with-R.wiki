Does not assume a linear model

Represented by a tree

##Crear el modelo

Instalar librerías
>install.packages("rpart")

>library(rpart.plot)

Method class, creates a clasification tree instead of a regresion tree, minbucket is used to prevent overfiting
>StevensTree= rpart(Reverse ~ ., data=train, method="class", minbucket=25)

Plot the tree
>prp(StevensTree)

Predict for a classification tree
>PredictCART = predict(StevensTree, newdata= Test, type="class")

Confusion Matrix
>table(test$Reverse, PredictCART)

Plot Curve ROC
>library(ROCR)

>PredictROC = predict(StevensTree, newdata=test)

PredictROC ahs 2 variables, in this case we use the second one.
>pred = prediction(PredictROC[,2],test$Reverse)

>perf = performance(pred,"tpr","fpr")

>plot(perf)


##Random Forest

install and load library
>install.packages("randomForest")

>library(randomForest)

Create model, nodesize is used to select the maxsize of the leafs (like the minbucket in CART), ntree is the numbers of trees created
>StevensForest = randomForest(Reverse ~ Circuit+ Petitioner+ Respondent+ LowerCourt + Unconst, data=Train, nodesize=25, ntree=200)

If you get the warning message, for a classification problem you should convert the class variable to factor
>Warning message:
>In randomForest.default(m, y, ...) :
>  The response has five or fewer unique values.  Are you sure you want to do regression?

Convert class variable to factor with the command:
>Train$Reverse = as.factor(Train$Reverse)

