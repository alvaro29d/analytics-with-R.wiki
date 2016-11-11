Does not assume a linear model

Represented by a tree

##Crear el modelo

Instalar librerías
>install.packages("rpart")

>library(rpart.plot)

###Classification tree
Method class, creates a clasification tree instead of a regresion tree, minbucket is used to prevent overfiting
>StevensTree= rpart(Reverse ~ ., data=train, method="class", minbucket=25)

Plot the tree
>prp(StevensTree)

Predict for a classification tree
>PredictCART = predict(StevensTree, newdata= Test, type="class")

Predict probabilities, remove type="class"
>PredictCART = predict(StevensTree, newdata= Test)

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

Convert class variable to factor with the command: this is required for a multiclass classification problem
>Train$Reverse = as.factor(Train$Reverse)

###Random forest models are harder to interpret than classification trees, in order to underestand the impact of the variables we can:

- Count the number of splits made with the variables and plot the results

>vu = varUsed(MODEL, count=TRUE)

>vusorted = sort(vu, decreasing = FALSE, index.return = TRUE)

>dotchart(vusorted$x, names(MODEL$forest$xlevels[vusorted$ix]))

- Meassure the average reduction of impurity of the variables

>varImpPlot(MODEL)

#CrossValidation

We use Cross-validation to select a smart Complexity Value (instead of min-bucket or nodesize) 

Install and load the packages:
>install.packages("caret")

>install.packages("e1071")

>library(caret)

>library(e1071)

To perform cross validation we con compute the Complexity Parameter(cp) similar to R^2 or AIC
Small cp leads to overfiting
Big cp leads to a to simple model 

## Steps

1. Define number of folds, method = cv(CrossValidation), number = numberOfFolds
>numFolds = trainControl(method="cv", number=10)

2. Pick the posible values for the Complexity Parameter cp
>cpGrid = expand.grid(.cp=seq(0.01,0.5,0.01))

3. Perform CrossValidation, method (rpart if we want to crossvalidate a cart model)
>train(Reverse ~ Circuit+ Issue+Petitioner + Respondent+ LowerCourt + Unconst, data=Train, method="rpart", trControl=numFolds,tuneGrid=cpGrid)

Returns the final value used for the model cp=0.18, this is the cp value we will use in the CART model

4. Create CART model
>StevensTreeCV = rpart(Reverse ~ Circuit + Issue + Petitioner + Respondent + LowerCourt + Inconst, data=Train, method="class", cp=0.18)

5. Make Predictions
>PredictCV = predict(StevensTreeCV, newdata=Test, type="class")

6. compute Accuracy
>table(Test$Reverse, PredictCV)

3b. Alternatively you can use the best tree of the train method:
>tr = train(Reverse ~ Circuit+ Issue+Petitioner + Respondent+ LowerCourt + Unconst, data=Train, method="rpart", trControl=numFolds,tuneGrid=cpGrid)

4b. "Create" CART model
>best.tree = tr$finalModel

5b. Make predictions
>best.tree.pred = predict(best.tree, newdata=test)

6b. Compute SSE
>sum((best.tree.pred - test$MEDV)^2)

