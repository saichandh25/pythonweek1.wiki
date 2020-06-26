**Lesson Overview:**
      In this lesson, we will focus on clustering techniquesClustering using KMeansand Dimension reduction using PCA

**Use Case Description:**
      1. KMeans Clustering and PCA 

**Programming elements:**
      KMeans Clustering and Data Analysis

**Steps in the order**

1. I imported all the required libraries 
2. Read the Data set and updated null values with mean values using lambda function
3. Using the Elbow approach I calculated the K value for KMean algorithm
4. I defined a function-cluster to calculate the Silhouette score and to plot scatter plot 
5. using the function cluster I calculated and plotted for unscaled data
6. I scaled the raw data using the preprocessing method and calculated for the scaled data
7. Now using the PCA I converted the n-dimensional into 2 dimensions scaled data I calculated for score and plotted the scattered plot 
8. The results are below 

        Cluster without scaled
        silhouette_score: 0.4952520483743718

        clusters with scaled data
        silhouette_score: 0.39345347611460313

        after applying the PCA on scaled data
        silhouette_score: 0.5823683319176663

![](https://github.com/saichandh25/pythonweek1/blob/master/ICP6/Documentation/1.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP6/Documentation/2.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP6/Documentation/3.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP6/Documentation/4.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP6/Documentation/5.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP6/Documentation/6.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP6/Documentation/7.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/ICP6/Documentation/8.PNG)