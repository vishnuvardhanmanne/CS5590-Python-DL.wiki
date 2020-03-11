# Team Members:
 Vishnu Vardhan Reddy Manne 

 Sai Jaswanth Gattidi

 Vandith Thotla
# Introduction:
This Lab assignment will help us to get experienced with some of the concepts in python like tuples, dictionaries, OOPS concepts and BeautifulSoup package. This lab work also contains the application of some of the machine learning algorithms like Navie Bayes, SVM, KNN, Multiple regression and K-Means clustering.
# Objectives:
The objectives of this Lab are:
* To get all the possible subsets without any null or duplicate combinations in a given set.
* Creating multiple dictionaries and merging them and then sorting the merged dictionary content based on value.
* Writing a python program to create Airline Booking Reservation system with classes Flight, Person, Employee, Passenger by using Inheritance and Method Overriding concepts
* Using beautifulsoup4 and requests package to get the contents of a webpage and then printing all the course codes and their respective course descriptions from the webpage.
* Picking any dataset that includes both numeric and non-numeric data and performing exploratory data analysis (EDA) on the chosen dataset like handling null values, finding the correlation between the features, replacing the null values with mean, encoding the non-numeric features. Applying the classification Algorithms: Naïve Bayes, KNN, and SVM on the chosen dataset and reporting the classification algorithm with the best result.
* Picking the dataset of our choice and performing exploratory data analysis and then applying the K-means on the dataset and visualizing the clusters using matplotlib or seaborn. Reporting the K value using Elbow method and evaluating the k value using silhouette score.
* To take an input file and read it and apply Tokeniation, Lemmatization and finding the trigrams for the words, top10 most repeated trigrams, extracting sentences with most repeated trigrams and concatenating them and printing the result.
* To pick a dataset and apply Multiple regression and reporting the R squared, and RMSE values before and after performing the Exploratory data analysis on the chosen dataset.
# Approaches/Methods:
1. 
## Code: 
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/1.1.png)
## Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/1.2.png)
* Here itertools is a module that implements a number of iterator building blocks. 
* We create an empty list and then, we take the number of elements as input to the array from the terminal. Then we will append the elements taken as input from the terminal to the empty list created. 
* Then we will iterate for i in the range of 0 to n (which is size of the list) and print all the combinations of elements in the given array of size n.
* Here we get some of the duplicate combinations so we use list(set(a)) in order to eliminate them. Then we will get all the possible subsets without any null and duplicate combinations.

2.
## Code:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/2.1.png)
## Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/2.2.png)
* Here we create two dictionaries dict1 & dict2 and we merge the contents of dictionary2(dict2) to dictionary1(dict1) using the update function.
* Then in order to sort the dictionary content based on value we create a sorted list of tuples and then will iterate over this sorted list of values and print the key value pairs in sorted order of values.

3.
## Code:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/3.1.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/3.2.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/3.3.png)
## Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/3.4.png)
* We have created an Airline class that will take input from the terminal like source, destination, and preferred airlines then airline class will generate the flight number for the provided details.
* Employee class will display the details of the employee. Employee class will use inheritance concept and overrides the printing method of the Airline class.
* Traveller class will take all the details of the traveller. Baggage class would take the number of check-in bags from the traveller and calculate the baggage fare. TicketCost class takes the inputs from all the classes and calculates the fare of the ticket. A method in TicketCost would display all the ticket details.

4.
## Code:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/4.1.png)
## Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/4.2.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/4.3.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/4.4.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/4.5.png)
* Using Beautifulsoup we will first get the content of the webpage and converted all the html content to plain text.
* Then we have inspected the webpage and we get to know that courseblock represents the subject name, code represents the subject code and courseblockdesc gives the description of the subject. 
* Then we find all the div tags with class:courseblock. Then we have printed all the course code and their respective descriptions from the given URL.

5(a).
## Code & Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/5.1.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/5.2.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/5.3.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/5.4.png)
* In this program we will first import the required libraries.
* We have taken cars.csv as the sample dataset which contains both the numeric and non-numeric data. We have applied exploratory data analysis  and cleaned the dataset by handling all the null values by filling them with the mean values and encoded the non-numeric features using Label encoder.
* Then we have visualized all the correlation features and plotted them using seaborn. Then by using Train_test_split method we have divided the dataset into train and test datasets with test dataset of size = 0.2 of the cars.csv dataset.

5(b).
## Code & Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/5b.1.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/5b.2.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/5b.3.png)
* After Splitting the dataset into train and test datasets we have applied all the three classification algorithms: K-nearest neighbors, Naïve bayes, and support vector machines and fitted the models with the training data.
* Calculated the accuracy score for each of the classification algorithm and found that ‘k-Nearest neighbors’ with k=3 has the highest accuracy 85.1 when compared with other two classification algorithms ‘support vector machines’ (70.10), and ‘Naïve bayes’ (72.12)


6(a).
## Code & Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/6.1.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/6.2.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/6.3.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/6.4.png)
* We have taken cars.csv as the sample dataset which contains both the numeric and non-numeric data. We have applied exploratory data analysis  and cleaned the dataset by handling all the null values by filling them with the mean values and encoded the non-numeric features using Label encoder.
* Then we have visualized all the correlation features and plotted them using seaborn. 
* Used K-means clusterings to get the best value for k which is 2 by using the elbow method.

6(b).
## Code & Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/6b.1.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/6b.2.png)
* Calculated the Silhouette score for k=2,3,4 and when the number of clusters k=2 we got the highest silhouette score which is 0.656

7(a).
## Code & Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/7.1.png)
* Import the nltk library and then read the given nlp_input.txt file with encoding cp1252.
* Used file.read() to get the complete data in the give file and printed the result.

7(b).
## Code & Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/7b.1.png)
* We have used word_tokenize function for tokenizing text into words. 
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/7b.2.png)
* We have imported wordnetlemmatizer and applied lemmatization on each word.

7(c,d).
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/7c.1.png)
* Imported the ngrams library and the value of n should be 3 in order to obtain all the trigrams.
* To extract the top 10 most repeated trigrams first we used FreqDist function to obtain the word frequency of trigrams. Then have used most_common(10) function to get the top 10 trigrams.

7(e,f,g):
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/7d.1.png)
* We have used sent_tokenize to get every sentence and created an empty array to append each sentence. Then we have iterated sentence with trigrams to get sentence with most trigrams with most recurrence and concatenated the result and printed the output.

8.
## Code & Output:
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/8.1.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/8.2.png)
![](https://github.com/vishnuvardhanmanne/CS5590-Python-DL/blob/master/screenshots/8.3.png)
* Imported the required libraries and we have used glass.csv dataset. Dropped the target variable ‘Type’ from training data and used linear regression for fitting the model. Before applying the Exploratory data analysis we have calculated the RMSE and R squared scores.
* Now we have cleaned the dataset by applying exploratory data analysis and used linear regression for fitting the model again. Now again we have calculated the RMSE and R squared scores.
* Before applying EDA the R_squared and RMSE values are 0.75 and 1.12.
* After applying EDA the R_squared and RMSE values are 0.78 and 1.08.
* The R_squared value is increased and RMSE value is decreased slightly after cleaning the dataset.

# Workflow:
The work flow for all algorithms in this lab assignment is as follows:
* Created Python files using PyCharm IDE and used Google colab.
* Downloaded the datasets from Kaggle.
* Pre-processing of the data.
* Split the data into train and test using train_test_split().
* Trained the model with that data.
* Metrics calculation and plotting the data using matplotlib and seaborn.
# Datasets:
* Cars.csv
* Glass.csv
# Evaluation & Discussion:
We ensured that all the objectives of the lab assignment are met.
# Conclusion:
We have completed the assignment on fundamentals of python and have trained the classifier with models like SVM, KNN, Naive Byes. We have also applied K-means clustering and used Elbow method and silhouette score to find the best k value and also applied Multiple regression technique to dataset and evaluated R2, RMSE scores before and after EDA successfully.
