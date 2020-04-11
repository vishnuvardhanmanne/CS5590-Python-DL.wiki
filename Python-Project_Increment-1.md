# ** LICENSE PLATE RECOGNITION SYSTEM **
## Python Project Increment 1
##  Team Members:
 Vishnu Vardhan Manne-------CLASS ID(15)

 Sai Jaswanth Gattidi-----------CLASS ID(07)

 Vandith Thotla-----------------CLASS ID(25)

##  Introduction:
With rapidly increasing traffic on roads there is a real need for efficient traffic management systems which not only detects and tracks a vehicle but identifies them using license plates. The license plate recognition plays key role in automatic traffic monitoring and law enforcement of traffic. This system helps in identification of a vehicle entering into secured premises. So, license plate recognition system is very important for unattended parking lots, toll collection and in areas where security issues are very critical.
# Status:
*	We took “Indian Number Plates” dataset for license plate recognition of the vehicles.
*	Source: https://dataturks.com/projects/devika.mishra/Indian_Number_plates.
*	The dataset contains two columns: Content and annotation
*	Content: It contains the Url’s for the vehicle’s images
*	Annotation: It contains label’s (License plate location points), image height   and image width of the vehicles.
*	Labels will help us to get the License plate from the vehicle image.
*	After connecting the Google drive with the Google Colab we have imported the required libraries, read the json file present in the Drive and deleted ‘extras’ field from the dataset and displayed the data frame object ‘df’.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/p1.png)

* Then we have extracted License plate points, height and width of the vehicles from the annotation column.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/p2.png)

* Then we have downloaded all the vehicle images by using the Url’s present in the ‘content’ column of the dataset. A local directory ‘Vehicle images’ is created and all the images are stored in that directory.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/p3.png)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/p4.png)

*  We stored all the License plates and their location points in lists.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/p5.png)

* Printed the values of xmin, ymin, xmax and ymax for the vehicles.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/p6.png)

* Here xmin,ymin,xmax and ymax are four co-ordinates that represents a rectangular region in an image.
* For example consider xmin,ymin,xmax and ymax are (3,1,9,6) then it can be represented as:

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/p7.png)

* In the similar manner all the co-ordinates that represent rectangular region (vehicle number plates) can be plotted.
* Then we have calculated the width and height of the vehicle number plates.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/p8.png)

* So, finally we obtained a data frame object that contains all the required details for training the model and then to check how accurately the model is working.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/p9.png)

## Remaining part of the Project:
* We will divide the data frame one for the training and other for the validation to check how accurately the model is working.
* We need to train our CNN (convolution neural network) model with the training data.
* We need to fetch the labels and vehicle number plates from the lists.
* The dataset which we have chosen contains the Vehicle number plate location points on the vehicle. Here we are taking those points and detecting the vehicle number plate. So, for the next phase we want to learn how those points are located by taking a single vehicle image and detect the vehicle number plate. Here, we need to read that single image and convert it into grayscale image. Then the grayscale image is converted into binary image in which each pixel is either black or white which further helps us to detect the vehicle number plate. 

## Contribution:
1. Vishnu vardhan Manne--------34%
2. Sai Jaswanth Gattidi -----------33%
3. Vandith Thotla------------------33%


