# ** LICENSE PLATE RECOGNITION SYSTEM **
## Python Project Increment 3
##  Team Members:
 Vishnu Vardhan Manne-------CLASS ID(15)

 Sai Jaswanth Gattidi-----------CLASS ID(07)

 Vandith Thotla-----------------CLASS ID(25)

## Status 
* At the end of increment 2 we have extracted the characters from the license plate.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/8.PNG)

## Convolutional Neural Network:
* Convolutional neural networks is generally used for analyzing visual images. They are also known as shift invariant or space invariant artificial neural networks.
* We have created a convolutional neural network consisting of three layers to recognize the characters after training.
* The model consist of a sequential object and consist of a convolutional layer with 32 output layers and Relu activation function.
* Then we have added a Max-pooling layer of window size (2,2). Max pooling will reduce the spatial size of the representation and it will also reduce the number of parameters and computation in the network. The Maxpooling will help preventing the model from overfitting. 

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images1/12.png)

* Then we have added a Dropout layer with a dropout rate of 0.4% which means only 60% of the data will be retained.
* Dropout will prevent the neural networks from overfitting by ignoring the randomly selected neurons during the training.
*Then we have flattened our data in which the data from the previous layer is taken and is converted into a single dimension data.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images1/13.png)

* Then we have added 2 more dense layers one with activation function relu and other one with the activation function softmax. Here we are using softmax as the activation function because the output consist of more than two possible outcomes.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images1/14.png)

* We have used categorical_crossentropy as the loss function and Adam as the optimization function.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images1/15.png)

* After training the model we got 94.10% accuracy and 95.46% as validation accuracy.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images1/16.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images1/17.png)

## Image Data Generator:

* The image data generator has three methods to read the images from folders.
* Here we will be using flow from directory for handling lot of images that will load images in the form of batches.
* Here we are using image data generator to generate more data using image augmentation techniques.
* We need to set the directory path and target size for the input images.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images1/18.png)

## Testing the Model:

* Finally, for testing the model we have given the license plate image as input and iterated over the characters on the plate and stored the result into a list.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images1/19.png)

* Image showing the prediction of the license plate characters.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images1/20.png)