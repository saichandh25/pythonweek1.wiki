DL-ICP4

In this ICP we dealt with convolutional neural network(CNN), padding in CNN, Pooling layer and an use case of Image classification.

Problem1: Follow the instruction below and then report how the performance changed.(apply all at once)

• Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

• Dropout layer at 20%.

• Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

• Max Pool layer with size 2×2.

• Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

• Dropout layer at 20%.

Problem-2: predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

• Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

• Max Pool layer with size 2×2.

• Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.

• Dropout layer at 20%.

• Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.

• Max Pool layer with size 2×2.

• Flatten layer.

• Dropout layer at 20%.

• Fully connected layer with 1024 units and a rectifier activation function.

• Dropout layer at 20%.

• Fully connected layer with 512 units and a rectifier activation function.

• Dropout layer at 20%.

• Fully connected output layer with 10 units and a Softmax activation function

Problem-2: predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

Problem-3: Visualize Loss and Accuracy using the history object

In this mission, all the necessary libraries were initially imported from keras and 10 datasets were loaded which contains 60,000 images of a similar size as 32323. Normalized the data to convert the output element into binary with one hot encoding. Structure with convolutionary layers must pause and make sure that our model doesn't overfit, preceded by max pooling and flattening and completely linked network. Compile our model now and add info. Test the consistency of the loss and consistency of the plots so that after adding more layers, we can compare results.With the inclusion of more layers and the accuracy measurement, we find that the score is down from 59.57% to 51.34%.I saved prepared model and loaded saved model and predicted images before I predicted test data images. The pictures and their real names are projected below and it checks whether the prediction was correctly predicted. The algorithm to simulate functions below.

![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/1.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/2.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/3.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/4.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/5.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/6.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/7.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/8.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/9.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/10.PNG)
![](https://github.com/saichandh25/pythonweek1/blob/master/DL-ICP4/document/11.PNG)
