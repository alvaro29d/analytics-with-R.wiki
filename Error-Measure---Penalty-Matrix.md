
Key idea use asymetric penalties



|   | Predicted     |               |       |
|---| ------------- |-------------  | ----- |
s   | 0      | right-aligned | $1600 |
s   | col 2 is      | centered      |   $12 |
s   | zebra stripes | are neat      |    $1 |


Compute the accuracy 

Create a penalty matrix
> PenaltyMatrix = matrix(c(0,1,2,3,4,2,0,1,2,3,4,2,0,1,2,6,4,2,0,1,8,6,4,2,0),yrow=TRUE, nrow=5)
