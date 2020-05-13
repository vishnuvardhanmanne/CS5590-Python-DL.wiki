                                                         FINAL REPORT



# Team Members:

 Vishnu Vardhan Manne-------CLASS ID(15)

 Sai Jaswanth Gattidi-----------CLASS ID(07)

 Vandith Thotla-----------------CLASS ID(25)

# Introduction:

This Lab assignment majorly focuses to make us familiar with the Keras Library, and also helps us to get hands-on with concepts such as CNN (Convolution Neutral Network), Word Embedding, LSTM, Auto encoders, Optimizers, Image Dimension Reduction, etc. This lab work also involves the visualization over Tensor Board and the usage of tensorflow graphs, modules and sessions.

# Objectives:

Objectives for this Lab are as follows:
1. Build a Sequential model using keras to implement Linear Regression with any data set of your choice except the datasets being discussed in the class or used before
a.	Show the graph on Tensor Board
b.	Plot the loss and then change the below parameter and report your view how the result changes in each case
a.	learning rate
b.	batch size
c.	optimizer
d.	activation function

2. Implement the Logistic Regression on the following dataset https://www.kaggle.com/ronitf/heart-disease-uci.
a. Normalize the data before feeding it to the model
b. Show the Loss on TensorBoard
c. Change three hyperparameter and report how the accuracy changes

3. Implement the image classification with CNN model on anyone of the following datasets 
https://www.kaggle.com/slothkong/10-monkey-species https://www.kaggle.com/prasunroy/natural-images

4. Implement the text classification with CNN model on the following movie reviews dataset   
https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data

5. Implement the text classification with LSTM model on the following movie reviews dataset.
https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data
6. Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results. Tune the hyperparameters to attain good accuracy and show the results.

7. Apply Autoencoders on MNIST dataset and show the encoding and decoding on a particular image. Make sure you document each and every line of the code.

# Datasets Used:

1. Breast Cancer 
(https://www.kaggle.com/merishnasuwal/breast-cancer-prediction-dataset)
2. Heart Disease UCI 
(https://www.kaggle.com/ronitf/heart-disease-uci)
3. Natural Images
(https://www.kaggle.com/prasunroy/natural-images)
4. Movie Reviews
(https://www.kaggle.com/nltkdata/movie-review)

# Github and Wiki Links:

Code: 
https://github.com/vishnuvardhanmanne/CS5590-Python-DL

Wiki: 
https://github.com/vishnuvardhanmanne/CS5590-Python-DL/wiki/Python-Lab_2-Assignment

# Approach/Methods:

## 1 Solution:

### Code and Outputs:

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/1.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/2.png)

Initially, to implement the Linear Regression we are creating a Sequential Model Function with loss function as Mean_squared_error and Adam Optimizer with a learning rate of 0.01

KerasRegressor, a Wrapper  class, which is an interface of the Scikit-Learn Library which we are implementing for the given Sequential Function to find the loss and the error of the model.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/3.png)

Plotting the accuracy and loss on Tensor Board by creating log files in the Google Colaboratory.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/4.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/5.png)

By changing the hyperparameter “Learning rate”, we observe that the model’s response in the training process defers, as we have lowered the learning rate the training process of the model to acquire utmost accuracy has been lowered too and left with an overall accuracy of 53.52%.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/6.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/7.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/8.png)

By changing the hyperparameter “Batch size”, we observe that the overall gtradients is not quite stable and is a bit noisy as we lower the batch size from 150 to 20.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/9.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/10.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/11.png)

By changing the hyperparameter “Optimizer”, we observe that it doesn’t compute on the entire dataset as we have used SGD. SGD is a Gradient descent which operates on subsets of data. 

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/12.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/13.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/14.png)

By changing the hyperparameter “Activation Function” from Relu to tanh, we see that there is not much of difference in the final accuracy of the model but the Scalars in the Tensor Board consists of much more noise than before.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/15.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/16.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/17.png)

## 2 Solution:

### Code and Outputs:

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/18.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/19.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/20.png)

Initially, we are normalizing the dataset (normalizing all the dataset’s features) and then to perform Logistic regression we are creating a Sequential Model using softmax activation with loss function as categorical_crossentropy and Adam Optimizer with a learning rate of 0.01
Plotting the accuracy and loss on Tensor Board by creating log files in the Google Colaboratory.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/21.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/22.png)

By changing the hyperparameter “Learning rate”, we observe that the model’s response in the training process defers, as we have lowered the learning rate the training process of the model to acquire utmost accuracy has been lowered too and left with an overall accuracy of 39.65 %.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/23.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/24.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/25.png)

By changing the hyperparameter “Batch size”, we observe that the overall graph is a bit noisy and the execution time for each epoch also increased as we lower the batch size from 50 to 5.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/26.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/27.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/28.png)

By changing the hyperparameter “Optimizer”, we observe that it doesn’t compute on the entire dataset as we have used SGD. SGD is a Gradient descent which operates on subsets of data. 

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/29.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/30.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/31.png)

By changing the hyperparameter “Activation Function” from Relu to tanh, we see that there is not much of difference in the final accuracy of the model.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/32.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/33.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/34.png)

## 3 Solution:

### Code and Outputs:

Initially, we used Natural-images as our dataset.
We have imported the required libraries such as Tensorflow, numpy etc.
We have downloaded the data from the link provided in the above Objectives and uploaded the data to Google Drive to utilize it in the program.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/35.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/36.png)

The data is then split into different lists x & y
After splitting, we have reshaped the image data into the shape (28, 28, 3)
The image is then plotted using Normalization of each pixel by 255.0 for an easier computation.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/37.png)

In this image classification, we used Sequential Model with layers i.e., one Con2D layers and one Maxpooling layer and then softmax as the activation function (because we have more than 2 classes)
We then compiled this model, by using binary_crossentropy and then fitted the model. 

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/38.png)

We fit the model for 10 epochs and then predicted the image for test data as shown above.
Finally, we plotted the graph for various parameters like accuracy, validation accuracy, loss and validation loss.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/39.png)

## 4 Solution:

### Code and Outputs:

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/40.png)

First, we have connected the Google Colab with Google drive and then we have imported all the required libraries. 
Then, we have read the ‘train.tsv’, ‘test.tsv’ files present in the google drive into train_data1 and test_data1 variable’s respectively.
Then we have printed the shape and head of both the train and test files.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/41.png)

Then, we have converted the content in ‘Phrase’ column to lower case by using the lambda function and dropped the unnecessary columns(PhraseId , SentenceId) and then dropped the target column Phrase from the training data and stored it into label1 variable.
Then we have applied tokenization on training and test data for converting the text into words and performed padding in order to obtain strings of equal length for tokens.
After performing padding operation we have printed the shape of train and test data.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/42.png)

We have used the label encoder for normalization and splitted the data using the train-test-split- method.
Then we have created a CNN model and  also applied max_pooling (to reduce size of spatial representation), dropout(dropout rate of 0.2) functions on the model. 
A few more layers are added then we have compiled the model with loss function = ‘categorical-crossentropy’ and optimizer = ‘adam’

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/43.png)

The accuracy for this model is 67.97% and the validation_accuracy is 64.40%. Then, we have plotted a graph for accuracy, validation_Accuracy, loss, validation_loss.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/44.png)

Then we have predicted the sentiment for a sentence using the model created and got the label predicted as 2 
Then we have tested it by reading the data from samplesubmission.csv and found that the predicted label and the actual label are equal

## 5 Solution:

### Code and Outputs:

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/45.png)

First, we have connected the Google Colab with Google drive and then we have imported all the required libraries. 
Then, we have read the ‘train.tsv’, ‘test.tsv’ files present in the google drive into train_data1 and test_data1 variable’s respectively.
Then we have printed the shape and head of both the train and test files.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/46.png)

Then, we have converted the content in ‘Phrase’ column to lower case by using the lambda function and dropped the unnecessary columns(PhraseId , SentenceId) and then dropped the target column Phrase from the training data and stored it into label1 variable.
Then we have applied tokenization on training and test data for converting the text into words and performed padding in order to obtain strings of equal length for tokens.
After performing padding operation we have printed the shape of train and test data.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/47.png)

We have used the label encoder for normalization and splitted the data using the train-test-split- method.
Then we have created a LSTM model and added an embedding layer.
Then we have compiled the model with loss function = ‘categorical-crossentropy’ and optimizer = ‘adam’

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/48.png)

The accuracy for this model is 63.88% and the validation_accuracy is 63.40%. Then, we have plotted a graph for accuracy, validation_Accuracy, loss, validation_loss.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/49.png)

## 6 Solution:

### Code and Outputs:

We can observe from the models in Question4(CNN) and Question5(LSTM) that the accuracy of CNN model is little more when compared with the LSTM model

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/50.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/51.png)

We have taken the CNN model created in Question4 and changed the hyper parameters inorder to get higher accuracy. 
We have changed the loss function from categorical-crossentropy to binary-crossentropy and gave learning rate as 0.001 and changed the batch size to 50. 
After making this change’s to the model we can observer that validation accuracy has been increased from 64.40 % to 86.16 %.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/52.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/53.png)

We have taken the LSTM model created in Question5 and changed the hyper parameters inorder to get higher accuracy.
 We have changed the loss function from categorical-crossentropy to binary-crossentropy and gave learning rate as 0.01 and changed the batch size to 256. 
After making this change’s to the model we can observer that validation accuracy has been increased from 63.40 % to 86.31 %.

## 7 Solution:

### Code and Outputs:

Initially, we have downloaded the MNIST dataset and by using AutoEncoders we have encoded and decoded the images.
We then imported the required libraries and we loaded the data from keras.dataset library.
Using Adadelta as optimizer and binary_crossentrophy for loss we have compiled the model then to represent the input we use encoding and for reconstruction we use decoding. 

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/54.png)

We have then fitted the model with 20 epochs and batch size of 256 and acquired an accuracy of 81.04%

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/55.png)

Adding noise to the encoded data and then reconstructing the original data. 

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/56.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Report_Images/57.png)

# Evaluation and Discussion:

1. We have successfully implemented linear regression over a sequential model, displayed the graphs on the Tensor Board also plotted them, changed the given hyperparameters and mentioned a brief comment about the changes.
2.  We have successfully implemented logistic regression over a sequential model, displayed the graphs on the Tensor Board also plotted them, changed the given hyperparameters and mentioned a brief comment about the changes.
3. Using the Convolution Neural Network (CNN) model we have performed the Image Classification.
4. Using the Convolution Neural Network (CNN) model we have performed the Text Classification.
5. Using the LSTM model we have performed the Text Classification.
6. For the Text Classification, we have provided the best of the above two models.
7. Using Autoencoders, we have performed Encoding and then Decoded the MNIST dataset on list of digits.

# Conclusion:

According to the above mentioned objectives, we have performed all the specific programs. 




