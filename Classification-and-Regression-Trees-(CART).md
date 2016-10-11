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
