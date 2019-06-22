## NAME : VIKAS NARRAVULA 
## CLASS ID: 27
### Youtube link :https://www.youtube.com/watch?v=CLF87NxcSiM
### 1.Delete all the outlierdata for the GarageArea field (for the same data set in the use case: House Prices).* for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies.

Code is written in such a way that first we have to read the csv file to the train program in the pychram .There is a speficid data in the csv file from where program takes the input.

![](https://github.com/narravulavikas/python-/blob/master/ICP5/4.png)

![](https://github.com/narravulavikas/python-/blob/master/ICP5/8.png)

Now we have to plot the graph with garage field and sales price with the given data file(tarin.csv).so, this will show all the all the values including the outlier data.the graph is plotted with red color dots.

![](https://github.com/narravulavikas/python-/blob/master/ICP5/2.png)

Now in the below code the range is decreased to 1000 and all the values above the range are neglected. The graph will be plotted with garage field and the sales price . The above graph is plotted with a blue dots with range of 1400.

![](https://github.com/narravulavikas/python-/blob/master/ICP5/3.png)

### 2. Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 .You need to delete the null values in the data set**You need to find the top 3 most correlated features to the target label(quality).

First we have to load the csv file to the program so that the data can be read by the program from the data base(winequality.csv).

![](https://github.com/narravulavikas/python-/blob/master/ICP5/5.png)

So the main target is the quality in the table .There are many columns in the tables on which the quantity is dependent by various percentages. To find the correlation of the quantity we have taken the top3 materials from the table.which are alcohol , sulphates and citric acid.

![](https://github.com/narravulavikas/python-/blob/master/ICP5/6.png) 

Now we have to remove all the null values in the table , so that the null values may not trouble the program execution. To remove the null values we have written a code.If the program find the NULL values it removes them from the tables.

![](https://github.com/narravulavikas/python-/blob/master/ICP5/6.png)

After removing the null values it will show the results that how many tables has the null values and how many it have removed from the table.

![](https://github.com/narravulavikas/python-/blob/master/ICP5/1.png)

Multi linear regression , Y as quantity and x as alcohol and sulphate. And we have dropped the rest columns from the table.
We have written the code to find the R2 and RMSE.
RMSE(root mean square) is nothing but the difference between the actual values and predicted values . If the difference is large then the errors are high and if the difference is lower than there are less errors.
So rms value should be high and the value of R2 should be larger.
R2 the value of dependent and independent relation should be high.

![](https://github.com/narravulavikas/python-/blob/master/ICP5/7.png)

![](https://github.com/narravulavikas/python-/blob/master/ICP5/1.png)

### OUTPUT

![](https://github.com/narravulavikas/python-/blob/master/ICP5/1.png)
As shown in the output the value of R2 is high and the value of RMSE is low.




