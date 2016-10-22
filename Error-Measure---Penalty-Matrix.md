
Key idea use asymetric penalties


Create the base line classification matrix to compute the accuracy 
>table(ClaimsTest$bucket2009,ClaimsTest$bucket2008)


Create a penalty matrix
> PenaltyMatrix = matrix(c(0,1,2,3,4,2,0,1,2,3,4,2,0,1,2,6,4,2,0,1,8,6,4,2,0),yrow=TRUE, nrow=5)

Predicted
     [,1] [,2] [,3] [,4] [,5]
[1,]    0    1    2    3    4
[2,]    2    0    1    2    3
[3,]    4    2    0    1    2
[4,]    6    4    2    0    1
[5,]    8    6    4    2    0


Combine the classification matrix with the Penalty Matrix to compute the error
>as.matrix(table(ClaimsTest$bucket2009,ClaimsTest$bucket2008)) * PenaltyMatrix)

>sum(as.matrix(table(ClaimsTest$bucket2009,ClaimsTest$bucket2008)) * PenaltyMatrix) / nrow(ClaimsTest)
