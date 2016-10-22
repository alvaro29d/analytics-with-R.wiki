
Key idea use asymetric penalties


Create the base line classification matrix to compute the accuracy 
>table(ClaimsTest$bucket2009,ClaimsTest$bucket2008)

         1 |     2 |     3 |     4 |     5
 ---|---|---|---|---
  1| 110138|   7787|   3427|   1452|    174
  2|  16000|  10721|   4629|   2931|    559
  3|   7006|   4629|   2774|   1621|    360
  4|   2688|   1943|   1415|   1539|    352
  5|    293|    191|    160|    309|    104


Create a penalty matrix
> PenaltyMatrix = matrix(c(0,1,2,3,4,2,0,1,2,3,4,2,0,1,2,6,4,2,0,1,8,6,4,2,0),yrow=TRUE, nrow=5)

Predicted
     [,1] [,2] [,3] [,4] [,5]
[1,]    0    1    2    3    4
[2,]    2    0    1    2    3
[3,]    4    2    0    1    2
[4,]    6    4    2    0    1
[5,]    8    6    4    2    0


Apply the Penalty Matrix to the classification matrix to compute the error
>as.matrix(table(ClaimsTest$bucket2009,ClaimsTest$bucket2008)) * PenaltyMatrix)

Sum the errors
>sum(as.matrix(table(ClaimsTest$bucket2009,ClaimsTest$bucket2008)) * PenaltyMatrix) / nrow(ClaimsTest)
