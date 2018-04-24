NAME : VINAY CHANDRA VASAMSETTI

CLASS ID : 52

DEEPLEARNING ASSIGNMENT 2

***


### `Introduction`
***
In class, we learned about the properties of convolutional neural networks (CNN) and how one can be used to create a text classifier that can determine which of two classes a given line of text belongs to. This binary classification of text can be very useful in the real world, such as when companies wish to classify tweets regarding the company as being either positive or negative. Knowing how useful binary text classification can be, the next question must be whether classifying text into one of many categories can be just as useful. The purpose of this lab is to explore the idea of multi-class classification using a CNN and its implementation in Tensorflow.

### `Objectives`
***
The objective of this lab is to explore multi-class classification using convolutional nerual networks in Tensorflow to determine which of several categories a given string of text belongs to. In order to meet our objective we will use a data consisting of text files grouped together by subject to train our network. Once the network has been trained we will see whether it is able to correctly predict which subject a never before seen text file belongs to, based on its features. 

### `Approaches`
To achieve our objective, the in-class CNN example will be improved upon to accommodate not only multiple classes, but a corpus of files for each class as well. Allowing more than one file to be used for training a class will let us increase the data set size more easily. The design of the CNN used will remain the same as that of the in-class example so that we may compare the results of the two approaches. In future attempts we may wish to tune some parameters to achieve higher accuracy.

### `Workflow`
***

Process Data
A data set consisting of 5 or more classes needs to be obtained.   
The in-class example must be altered to accept more than two classes and more than one file per class.   
Each file must be cleaned and labeled before being fed to the CNN.   

### `Train Network`
***

The text input and labels are to be fed to the network in batches.   
The words from the input are embedded to create feature vectors which will get applied to weights in the network and the weights will be updated over many iterations to determine the most important features.
   
### `Evaluate`
***

A portion of the data set is used to test the accuracy of the network after a specified number of steps.   
The network predicts the correct class of given feature vectors which is then compared to the correct label.   

### `Data Set`
***

20 newsgroups was used as the data set and originally contained 20 categories with 1000 articles within each category. Related categories were condensed down to 7 total categories and only approximately 10 articles were kept for each category to ensure the model could be trained in a reasonable amount of time.

### `Parameters`
***

Parameters were kept the same as the in-class example:
Batch Size: 64 lines of text processed at a time    
Epochs: 200 iterations over the training data    
Steps Before Evaluation: 100 batches processed before calculating accuracy and loss    
Steps Before Checkpoint: 100 batches processed before writing to file    
Stored Checkpoints: 5 of the last checkpoints retained    

### `Evaluation`Graph`  & Discussion`
***
 The structure of the CNN is consistent with the in-class example since our objective was to observe how well the same CNN would perform when classifying between multiple distinct classes.  

### `Accuracy`
***
![](https://github.com/vvinay75/pythondeeplearning/blob/master/DL_LABASSIGN-2/Documentation/tensorboard1.png?raw=true)
 It is expected that the test accuracy will be much lower than the training accuracy but our results show a significant difference between the two. The training accuracy achieves adequate rates while the test accuracy is nowhere near acceptable.

### `Loss`
 
***
![](https://github.com/vvinay75/pythondeeplearning/blob/master/DL_LABASSIGN-2/Documentation/tensorboard2.png?raw=true)
The training loss appears to show a desirable effect by starting high, as expected, and quickly decreasing before leveling off to an almost static rate. However, the test loss shows a much less desirable result. While the test loss does decrease in the beginning, it quickly reaches its lowest point, which is still very high, before beginning to increase. This shows that our network is not improving with more and more iterations and that some parameters need to be tuned to achieve better results.

### `Conclusion`
***


While the in-class example was successfully altered to accommodate multi-class classification, using the previous parameter and hyper-parameter values, and a relatively small data set, seems to result in a text classifier which is only slightly better than random guessing (~ 60% accuracy). Because there are more files available from the original data set that were not used in order to keep training time to a minimum, the easiest way to improve accuracy would be to add those files back into the data set used. However, before this is done, it would be wise to run several more experiments with different variations of parameter values on the reduced data set, to conclude the optimal tuning without wasting effort training the larger data set. In sum, our objective was met by showing that a binary text classifier could be used as a base for a multi-class text classifier. In future work, the focus will shift to reducing the loss and improving the accuracy of the classifier.
