# Sai chand Patchala
# Class ID:34

## 1. find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.

**ANSWER** Here in this task just took the survived and sex columns and stores in different variables. calculated the correlation using .corr methode

![](https://github.com/saichandh25/pythonweek1/blob/master/ICP4/Documentation/task1.PNG)

## 2. Implement Naïve Bayes method using scikit-learn libraryUse dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kdUse train_test_splitto create training and testing partEvaluate the model on testing partusing score and classification_report(y_true, y_pred)

**Answer**  here I import all the libraries which are essential. first I select the target column stored in the variable and remaining columns and stored in anther variable 

now using the train_test_split function I divided the 80% of data set to train and remaining 20% to test 
now I called gaussianNB function and trained the dataset using fit method and predicted the value using predict methode
now print the accuracy and report using metric methods 

Accuracy is 0.37

![](https://github.com/saichandh25/pythonweek1/blob/master/ICP4/Documentation/task2.PNG)

**3. Implement linear SVMmethodusing scikit libraryUse the samedataset aboveUse train_test_splitto create training and testing partEvaluate the model on testing partusing score and classification_report(y_true, y_pred)**

**Answer**  here I import all the libraries which are essential. first I select the target column stored in the variable and remaining columns and stored in anther variable 

now using the train_test_split function I divided the 80% of data set to train and remaining 20% to test 
now I called SVM function and trained the dataset using fit method and predicted the value using predict methode
now print the accuracy and report using metric methods 

Accuracy is 0.56

![](https://github.com/saichandh25/pythonweek1/blob/master/ICP4/Documentation/task3.PNG)



# Now the conclusion among both the approaches SVM is better because it gives the accuracy of 56% when compared to Gaussian nayes 37%