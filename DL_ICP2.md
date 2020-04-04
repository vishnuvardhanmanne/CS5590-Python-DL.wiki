# Name:
Vishnu vardhan reddy Manne

# Class ID:
15

### 1. Using the history object in the source code, plot the loss and accuracy for both training data and validation data.
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP2/DL_ICP2_1(1).PNG) 

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP2/DL_ICP2_1(2).PNG)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP2/DL_ICP2_1(3).PNG)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP2/DL_ICP2_1(4).PNG)

Here acc(accuracy), loss are of the training data and val_acc(validation accuracy), val_loss(validation Loss) are of the Validation data.

### 2.Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP2/DL_ICP2_2.PNG)

Here first i am finding the image at a particular index inorder to ensure the predicted label is correct. Then i am taking the image at that index and then predicting the label for that index. The index which i have used is ;4' and the image at that index is '9' and the predicted label is '9'. 

### 3. We had used 2 hidden layers and relu activation: a. Try to change the number of hidden layer and the activation to tanh or sigmoid and report what happens.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP2/DL_ICP2_3(1).PNG)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP2/DL_ICP2_3(2).PNG)

Here i have increased the number of hidden layers to 4 and used the activation functions : 'relu', 'tanh', 'sigmoid', 'softmax'. I have observed that there is a slight decrease in the accuracy.

### 4. Run the same code without scaling the images, how the accuracy changes.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP2/DL_ICP2_4.PNG)

In the previous model i have scaled the data before building the model, compiling and fitting it. In this question i have removed the scaling and we can observer in the output that loss is increased to '12.50' from '0.27' and also the accuracy is decreased. So in order to achieve high accuracy and low loss we need to scale the data before building the model.

### Bonus: 5. Convert the sequential model to API model.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP2/DL_ICP2_Bonus.PNG)

In the sequential model we build the model layer by layer. Here in API we feed the output of input layer as input to the next hidden layer. In the similar manner the output of the hidden layer is given as input to the next hidden layer. Then i have build the model, compiled it and fitted it.