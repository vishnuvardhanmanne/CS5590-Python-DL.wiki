# ** LICENSE PLATE RECOGNITION SYSTEM **
## Python Project Increment 2
##  Team Members:
 Vishnu Vardhan Manne-------CLASS ID(15)

 Sai Jaswanth Gattidi-----------CLASS ID(07)

 Vandith Thotla-----------------CLASS ID(25)



##  Introduction:
With rapidly increasing traffic on roads there is a real need for efficient traffic management systems which not only detects and tracks a vehicle but identifies them using license plates. The license plate recognition plays key role in automatic traffic monitoring and law enforcement of traffic. This system helps in identification of a vehicle entering into secured premises. So, license plate recognition system is very important for unattended parking lots, toll collection and in areas where security issues are very critical.

## Status:
* At the end of increment_1, we obtained a data frame object that contains all the required details for extracting the license plate images from the vehicle images.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/1.png)

* Here, (xmin,ymin) indicates top left co-ordinates of the bounding box and (xmax,ymax) indicates bottom right co-ordinates of the bounding box.
* Now we have to extract the license plate images from the vehicle images then do image pre-processing, character segmentation, character recognition and finally train the model with the all the numbers from 0-9 and alphabets from A-Z and check the model accuracy for a given license plate.
* Firstly, with the help of label point’s we have drawn a bounding box around the license plate on the vehicle image:

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/2.PNG)

* Then we have created a directory called ‘Plate Images’ and extracted all the license plate images from the vehicle images.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/3.PNG)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/4.png)

* To make the character extraction easy we do some pre-processing to the extracted license plate image:

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/5.PNG)

* First, we adjust the dimension of the license plate by resizing it so that all the characters are clear.
* Then we will convert the image to a grey scaled image having values ranging between 0 and 255. Here 0 indicates black and 255 indicates white color.
* The grey scaled image is converted into binary image by setting threshold value in which each pixel can be either 0(black) or 1(white).
* Finally, we made the image boundaries white to remove out of frame pixels.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/6.PNG)

* After processing the license plate we used cv2.findcontours to find the all the possible contours in the image. Then we have calculated the dimensions of the bounding rectangles and extracted the characters from the bounding rectangles.

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/7.PNG)

![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/Images/8.PNG)

## Remaining part of the Project:
* We need to train our CNN (convolution neural network) model with the numbers from 0 to 9 and alphabets from A to Z and will test the model to see how accurately the model is working.
## Contribution:
1. Vishnu vardhan Manne--------34%
2. Sai Jaswanth Gattidi -----------33%
3. Vandith Thotla------------------33%
