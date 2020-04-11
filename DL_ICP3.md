# Name:
Vishnu vardhan reddy Manne

# Class ID:
15


### 1. In the code provided there are three mistake which stops the code from running successfully; find those mistakes and explain why they need to be corrected to be able to get the code run.
* The first mistake is that the input_dim was not defined. So i have given input_dim=np.prod(X_train.shape[1:]. Since we have 2000 num_words I have given 2000 as the input_dim 
* Second is the version of the tensorboard.
* Third mistake is that since we have 3 labels or classes we cannot use sigmoid. Sigmoid is used when we have 2 classes. So I have used softmax. 

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP3/DL_ICP3_1.PNG)

### 2. Add embedding layer to the model, did you experience any improvement

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP3/DL_ICP3_2.PNG)

###  3. Apply the code on 20_newsgroup data set we worked in the previous classes from sklearn.datasets importfetch_20newsgroupsnewsgroups_train =fetch_20newsgroups(subset='train', shuffle=True, categories=categories,) 

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP3/DL_ICP3_3.PNG)

* We have 20 news groups and so i have given 20 as the number of neurons in the output dense layer.

### 4.Plot the loss and accuracy using history object

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP3/DL_ICP3_4.PNG)

### Bonus question 1.Predict over one sample of data and check what will be the prediction for that. 

* The actual value and the predicted value are the same. So which means our model is working fine.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP3/DL_ICP3_5.PNG)

### Bonus question 2.Plot loss and accuracy in Tensorboard

* Have loaded the logs into the specified folder(logs) in the drive and downloaded it into the local system.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP3/DL_ICP3_6.PNG)

* Then I have installed the tensorboard

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP3/DL_ICP3_6(1).PNG)

* Then I have used the tensorboard command to plot the loss and accuracy.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/DL_ICP3/DL_ICP3_6(2).PNG)

