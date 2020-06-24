# 1.Delete all the outlierdata for the GarageArea field (for the same data set in the use case: House Prices).* for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies. 

answer:
here i imported all the required libraries
plotted the scattered plot without removing the outliers
using the interquartile approach i removed the outliers and plotted again scatter plot
source code
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP5/Documentation/task1.PNG)
output
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP5/Documentation/task1out1.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP5/Documentation/task1out2.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP5/Documentation/task1out3.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP5/Documentation/task1out4.PNG)

2. Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score.https://umkc.box.com/s/ohp4ys6b1gv1qa8wxh7infnzw13vjeso**You need to delete the null values in the data set**You need to find the top 3 most correlated features to the target label(quality)
ans: here I calculated the correlation every column with respect to the quality columns printed in descending order
and plotted the histogram for the quality
using the linearRegression approach calculated the R2_score and mean_square_errors using the imported libraries
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP5/Documentation/task2.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP5/Documentation/task2out1.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP5/Documentation/task1out2.PNG)