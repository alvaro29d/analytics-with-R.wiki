# Pre-Processing

Read the dataase with argument stringsAsFactors=FALSE, always need to add this extra argument when working on a text analytics problem so that the text is read in properly.
>tweets = read.csv("tweets.csv", stringsAsFactors=FALSE)

Create a class variable
>tweets$Negative = as.factor(tweets$Avg <= -1)

Set the locale for English language for the current R session
>Sys.setlocale("LC_ALL", "C")

