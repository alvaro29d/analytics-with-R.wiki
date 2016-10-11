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

