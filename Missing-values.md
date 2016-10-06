There are 3 options

- Remove missing observations
- Remove missing variables
- fill missing data with average values

##Multiple Imputation

Install and load library 'mice'
>install.packages("mice")

>library("mice")

select a subset of variables from the dataset (polling)
>simple = polling[c("Rasmussen","SurveyUSA","PropR","DiffCount")]

set seed
>set.seed(144)

compute missing values
>imputed = complete(mice(simple))

copy imputed values to original dataset
> polling$Rasmussen = imputed$Rasmussen

> polling$SurveyUSA = imputed$SurveyUSA


###Other Example

'not.fully.paid' as dependent variable
>library(mice)

>set.seed(144)

>vars.for.imputation = setdiff(names(loans), "not.fully.paid")

>imputed = complete(mice(loans[vars.for.imputation]))

>loans[vars.for.imputation] = imputed