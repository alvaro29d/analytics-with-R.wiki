
Key idea use asymetric penalties


Create the base line classification matrix to compute the accuracy 
>table(ClaimsTest$bucket2009,ClaimsTest$bucket2008)

 N      |  1 |     2 |     3 |     4 |     5
 ---|---|---|---|---|---
  1| 110138|   7787|   3427|   1452|    174
  2|  16000|  10721|   4629|   2931|    559
  3|   7006|   4629|   2774|   1621|    360
  4|   2688|   1943|   1415|   1539|    352
  5|    293|    191|    160|    309|    104


Create a penalty matrix
> PenaltyMatrix = matrix(c(0,1,2,3,4,2,0,1,2,3,4,2,0,1,2,6,4,2,0,1,8,6,4,2,0),yrow=TRUE, nrow=5)

N|     [,1]| [,2]| [,3]| [,4]| [,5]
---|---|---|---|---|---
[1,]|    0|    1|    2|    3|    4
[2,]|    2|    0|    1|    2|    3
[3,]|    4|    2|    0|    1|    2
[4,]|    6|    4|    2|    0|    1
[5,]|    8|    6|    4|    2|    0


Apply the Penalty Matrix to the classification matrix to compute the error
>as.matrix(table(ClaimsTest$bucket2009,ClaimsTest$bucket2008)) * PenaltyMatrix

N   |     1|     2|     3|     4|     5
---|---|---|---|---|---
  1|     0|  7787|  6854|  4356|   696
  2| 32000|     0|  4629|  5862|  1677
  3| 28024|  9258|     0|  1621|   720
  4| 16128|  7772|  2830|     0|   352
  5|  2344|  1146|   640|   618|     0

Compute the accuraxy -> Sum the errors divided by number of observacions
>sum(as.matrix(table(ClaimsTest$bucket2009,ClaimsTest$bucket2008)) * PenaltyMatrix) / nrow(ClaimsTest)

###Build CART model w/PenaltyMatrix

To create a CART model using the PenaltyMatrix
>ClaimsTree = rpart(bucket2009 ~ age + arthritis + alzheimers + cancer+ copd+ depression+ diabetes+ heart.failure + ihd+ kidney+ osteoporosis+ stroke+bucket2008 + reimbursement2008, data=ClaimsTrain, method="class", cp=0.00005, parms=list(loss=PenaltyMatrix))

Plot the tree
> prp(ClaimsTree)

Predict
> PredictTest = predict(ClaimsTree, newdata = ClaimsTest, type="class")

Create the table to compute the accuracy
> table(ClaimsTest$bucket2009, PredictTest)

Compute the Penalty error
> sum(as.matrix(table(ClaimsTest$bucket2009,PredictTest))* PenaltyMatrix)/nrow(ClaimsTest)

