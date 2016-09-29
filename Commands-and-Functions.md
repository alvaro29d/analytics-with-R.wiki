#Commands and functions

### Variables and Functions

To access help
>? [function]

To call a function, example square root of 2
>sqrt(2)

To save a value to a variable
>var = sqrt(2)

or

>var <- sqrt(2)

variable names
- Not use space in variables
- use capital and lower case letters or periods
- dont start variable names with letters
- case sentsitive

To list the variables in the current session
>ls()

---

###Vectors

Define a vector
>c(2,3,5,8,13)

Ex.:
>Country = c("Brazil","China","India","Switzerland","USA")

>LifeExpectancy = c(74,76,65,83,79)

Dont mix characters with numbers in a vector

Access member of a vector (India)
>Country[3] 

To create sequences of numbers use the function seq
seq(FIRT,LAST,STEP)
>seq(0,100,2)

---

###Dataframe

To create a dataframe with vectors
>CountryData =data.frame(Country,LifeExpectancy)

Add a variable to the dataframe
>CountryData$Population = c(199000,1390000,1240000,7997,318000)

Add new observations
>Country = c("Australia","Greece")

>LifeExpectancy = c(81,82)

>Population = c(23050,11125)

>NewCountryData = data.frame(Country,LifeExpectancy,Population)

Combine both dataframes
>AllCountryData = rbind(CountryData,NewCountryData)

merge by fields
>CPS = merge(CPS, MetroAreaMap, by.x="MetroAreaCode", by.y="Code", all.x=TRUE)

The first two arguments determine the data frames to be merged (they are called "x" and "y", respectively, in the subsequent parameters to the merge function). by.x="MetroAreaCode" means we're matching on the MetroAreaCode variable from the "x" data frame (CPS), while by.y="Code" means we're matching on the Code variable from the "y" data frame (MetroAreaMap). Finally, all.x=TRUE means we want to keep all rows from the "x" data frame (CPS), even if some of the rows' MetroAreaCode doesn't match any codes in MetroAreaMap (for those familiar with database terminology, this parameter makes the operation a left outer join instead of an inner join).

###Load Datafile

Set working directory
>setwd("/path/to/directory")

Display current working directory
>getwd()

Load file to variable
>WHO = read.csv("WHO.csv")

To see the structure of the data
>str(WHO)

Types of data: FACTOR, int,num

To see a summary of the variables
>summary(WHO)

factor -> show the count
numeric || int -> min, 1st Qu, Median, Mean, 3rd Qu, Max NA's(missing values)

Subset the data @Params (dataframe, criteria)
>WHO_Europe = subset(WHO, Region == "Europe")

Subset several conditions
>Top5 = subset(mvt, Location=="Loc1" | Location=="Loc2" | Location=="Loc3")

or

>TopLocations = c("Loc1", "Loc2", "Loc3")
>Top5 = subset(mvt, Location %in% TopLocations)

refresh factor variable (meta-data)
>Top5$Location = factor(Top5$Location)

To write the data to the hard drive
>write.csv(WHO_Europe, "nameOfTheOutputFile.csv")

To remove a dataset from R
>rm(nameOfTheVariable)

Remove missing data
>pisaTrain = na.omit(pisaTrain)

##Partition DataFile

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

##Data Analysis
###Summary Statistics and Scatterplots

To use one variable
>WHO$Under15

Mean
>mean(WHO$Under15)

Standard Deviation
>sd(WHO$Under15)

Summary of a varible
>summary(WHO_Under15)

To see which is the country with the min value, returns the row number
>which.min(WHO$Under15)

To see which is the country with the max value, returns the row number
>which.max(WHO$Under15)

To display a variable by the row number
>WHO$Country[86]

#Scatter PLOT

[Save plot to a file](http://www.stat.berkeley.edu/~s133/saving.html)

scatter plot
>plot(WHO$GNI, WHO$FertilityRate)

scatter plot represented with a line (for periods)
>plot(CocaCola$Date, CocaCola$StockPrice, type="l")

add more data to a scatter plot with color and dashed (lines)
>lines(ProcterGamble$Date, ProcterGamble$StockPrice, col="red", lty=2)

add more data to a scatter plot with color (points)
>points(ProcterGamble$Date, ProcterGamble$StockPrice, col="red")

add a vertical line to the plot in certain date, lwd=2 draws a thick line
>abline(v=as.Date(c("2000-03-01")), lwd=2)

add limits to the y axis with ylim, select subset of the data to plot (CocaCola$Date[301:432])
>plot(CocaCola$Date[301:432], CocaCola$StockPrice[301:432], type="l", col="red", ylim=c(0,210))

###Filter

filter the data
>Outliers = subset(WHO, GNI > 10000 & FertilityRate > 2.5)

To count rows
>nrow(Outliers)

Extract variables from the dataset
>Outliers[c("Country","GNI","FertilityRate")]

###Plots and Summary Tables

Histograms
>hist(WHO$CellularSubscribers)

define number of divisions in the histogram
>hist(mvt$Date, breaks=100)

---

[Tutorial boxplots](https://www.r-bloggers.com/box-plot-with-r-tutorial/)

Box plots ‘y ~ grp’, where ‘y’ is a numeric vector of data values to be split into groups according to the grouping variable ‘grp’ (usually a factor).
>boxplot(WHO$LifeExpectancy ~ WHO$Region)

To add labels
>boxplot(WHO$LifeExpectancy ~ WHO$Region, xlab="", ylab="Life Expectancy", main="Life Epectancy of Countries by Region.")

Tables are like a summary
>table(WHO$Region)

Sort result table
>sort(table(mvt$LocationDescription))

Add information (variables) to table, this computes the mean of the first variable
>tapply(WHO$Over60, WHO$Region, mean)

To avoid empty data use
>tapply(WHO$LiteracyRate, WHO$Region, min, na.rm=TRUE)

Example: Mean stockPrice by Month
>tapply(IBM$StockPrice, months(IBM$Date), mean)

Using tapply to compute proportions with missing values
>sort(tapply(is.na(CPS$MetroAreaCode), CPS$State, mean))

Using tapply to compute proportions giving certain values
>sort(tapply(CPS$Race == "Asian", CPS$MetroArea, mean))

Para contar usando tapply (count)
>sort(tapply(CPS$Country == "India",CPS$MetroArea,sum,na.rm=TRUE))

---
##Dates

Convert input data to Date (parse)
>DateConvert = as.Date(strptime(mvt$Date, "%m/%d/%y %H:%M"))

Convert date to month
>mvt$Month = months(DateConvert)

Convert date to day of the week
>mvt$Weekday = weekdays(DateConvert)
