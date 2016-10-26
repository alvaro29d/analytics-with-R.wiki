##Scatter PLOT

[Save plot to a file](http://www.stat.berkeley.edu/~s133/saving.html)

scatter plot
>plot(WHO$GNI, WHO$FertilityRate)

scatter plot represented with a line (for periods)
>plot(CocaCola$Date, CocaCola$StockPrice, type="l")

add more data to a scatter plot with color and dashed (lines)
>lines(ProcterGamble$Date, ProcterGamble$StockPrice, col="red", lty=2)

add more data to a scatter plot with color (points)
>points(ProcterGamble$Date, ProcterGamble$StockPrice, col="red")

add points of a subset of the data
>points(boston$LON[boston$CHAS == 1], boston$LAT[boston$CHAS == 1], col="blue")

plot the point as a character using pch
>points(boston$LON[boston$CHAS == 1], boston$LAT[boston$CHAS == 1], col="blue", pch=19)

add a vertical line to the plot in certain date, lwd=2 draws a thick line
>abline(v=as.Date(c("2000-03-01")), lwd=2)

add limits to the y axis with ylim, select subset of the data to plot (CocaCola$Date[301:432])
>plot(CocaCola$Date[301:432], CocaCola$StockPrice[301:432], type="l", col="red", ylim=c(0,210))

###PLOT Linear MODEL

plot training datapoints of a linear model (latlonlm$fitted.values)
>points(boston$LON[latlonlm$fitted.values>=21.2], boston$LAT[latlonlm$fitted.values>=21.2], col="blue", pch="$")


###PLOT TREE MODEL

train the tree model
>latlonrpart = rpart(MEDV ~ LAT + LON, data=boston,minbucket=50)

plotTree
> plot(latlonrpart)

plot legend of the tree
> text(latlonrpart)

compute predicted values
>fittedvalues = predict(latlonrpart)

plot original values
>points(boston$LON,boston$LAT)

plot predicted values
>points(boston$LON[fittedvalues >= 21.2], boston$LAT[fittedvalues>=21.2], col="blue", pch="$")

plot lines to represent the model nodes (horizontal and negative lines)
>abline(v=-71.07)

>abline(h=42.28)

##Histograms

creaste a Histogram
>hist(WHO$CellularSubscribers)

define number of divisions in the histogram
>hist(mvt$Date, breaks=100)


##BoxPlot

[Tutorial boxplots](https://www.r-bloggers.com/box-plot-with-r-tutorial/)

Box plots ‘y ~ grp’, where ‘y’ is a numeric vector of data values to be split into groups according to the grouping variable ‘grp’ (usually a factor).
>boxplot(WHO$LifeExpectancy ~ WHO$Region)

To add labels
>boxplot(WHO$LifeExpectancy ~ WHO$Region, xlab="", ylab="Life Expectancy", main="Life Epectancy of Countries by Region.")
