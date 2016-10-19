###For a Classification problem

Install "caTools"
>install.packages("caTools")

load library
>library(caTools)

Set seed for the random generator
>set.seed(88)

Sample the data (train, test), first parameter ensures the result it's well-balanced, and 0.75% of observations is send to the train dataset
>split = sample.split(quality$PoorCare, SplitRatio = 0.75)

To create the train and test set
>qualityTrain = subset(quality, split == TRUE)

>qualityTest = subset(quality, split == FALSE)

###For a dependant continuous variable

>spl = sample(1:nrow(data), size=0.7 * nrow(data))

>train = data[spl,]

>test = data[-spl,]
