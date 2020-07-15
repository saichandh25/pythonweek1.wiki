**DL-ICP3**

In this ICP we have deal with different topics like Bag of words model, Word embedding, Types of word embeddings, Skip-gram model, Overfitting and underfitting in machine learning, etc.

**Problem-1.**In the code provided, there are three mistakes which stops the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

**Solution:**

Three main problems identified while executing code are:

1.input dimension is set to 2000 since it is not given

2.no of neurons should be 3 since there are only 3 target columns in the data set

3.for the better results I change the activation function to **softmax**

![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/1.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/2.PNG)

**Problem-2**.Add embedding layer to the model, did you experience any improvement?

Solution:

For this task, it is the same as in the previous step, and we tokenize the data and get vocabulary terms from the use of the pad sequences. Then added embedding layer and tested how correctly they modified before applying dense layer to the network. The snapshot coding is workable below.

![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/3.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/4.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/5.PNG)
**Problem-3**.Apply the code on 20_newsgroup data set we worked in the previous classes

Solution:
Here I changed dataset to fetch_20newsgroups and applied same code as task-2. Then checked for accuracy changes happened. Below is the screenshot of working code.

![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/6.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/7.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/8.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/9.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/10.PNG)


Bonus question 1.Plot the loss and accuracy using history object 2.Predict over one sample of data and check what will be the prediction for that

![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/11.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/12.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/13.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/14.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP3/Document/15.PNG)
