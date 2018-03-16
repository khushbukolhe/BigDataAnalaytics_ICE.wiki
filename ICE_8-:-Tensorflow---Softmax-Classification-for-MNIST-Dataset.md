# BIG DATA ANALYTICS AND APPLICATIONS

## IN-CLASS EXERCISE #8

TensorFlow Programming: 

Write a TensorFlow program for the following Task. Implement SoftMax Classification for MNIST Dataset and report its accuracy. Show the tensor board for the task.Include the following in your wiki page 

Compare the Logistic and Softmax Regression.
Explain placeholders and feed_dict.

### Submitted by :

Team 5-1

Khushbu Kolhe (9)

Shreeya Shridhar (21)

## Tensorflow Basics

TensorFlow is a library for number crunching created and maintained by Google. It’s used mainly for machine learning (especially deep learning) tasks.TensorFlow provides many APIs.On the more technical side, TensorFlow allows you to do computations on your PC/Mac (CPU & GPU), Android, iOS and lots more places. Of course, being created by Google, it aims to bring massive parallelism to your backprop musings. The main abstraction behind all the magic is stateful dataflow graphs.

## Some concepts in tensorflow:

Placeholder: A placeholder is simply a variable that we will assign data to at a later date. It allows us to create our operations and build our computation graph, without needing the data. In TensorFlow terminology, we then feed data into the graph through these placeholders.

feed_dict: TensorFlow's feed mechanism lets you inject data into any Tensor in a computation graph. A python computation can thus feed data directly into the graph.
Supply feed data through the feed_dict argument to a run() or eval() call that initiates computation.
Placeholder simply allocates block of memory for future use. Later, we can use feed_dict to feed the data into placeholder.

## Difference Between Logistic Regression and Softmax

Logistic regression Is a binary classifier and softmax regression is one way(there are other ways) to implement an multi-class classifier. The number of output layers in softmax regression is equal to the number of class one want to predict. Softmax Regression (synonyms: Multinomial Logistic, Maximum Entropy Classifier, or just Multi-class Logistic Regression) is a generalization of logistic regression

## MNIST 
 
MNIST is a simple computer vision dataset. It consists of images of handwritten digits.It also includes labels for each image, telling us which digit it is. 


### The following steps are followed:

1) Created a softmax regression function that is a model for recognizing MNIST digits, it is based on every pixel 
    in the image.

2)  Using Tensorflow to train the model which uses large exmaples to recognize the data
    Check the model's accuracy with our test data.

3)  Model accuracy is generated in the test.

4)  Used Tensorboard for visualization - Installed tensorflow-tensorboard package.

### Screenshots:

 Traininng the model: 

![img1](https://github.com/khushbukolhe/BigDataAnalaytics_ICE/blob/master/ICE_8/DOCUMENT/Train.png)

 Testing the model: Successfully ran the test

![img1](https://github.com/khushbukolhe/BigDataAnalaytics_ICE/blob/master/ICE_8/DOCUMENT/Test.png)

The accuracy is 90%

### Visualization using Tensorboard: 

Command from the terminal: At the logs folder of the project execute the following command 

Tensorboard --logdir = train

![img1](https://github.com/khushbukolhe/BigDataAnalaytics_ICE/blob/master/ICE_8/DOCUMENT/Code.png)

Graph:

![img1](https://github.com/khushbukolhe/BigDataAnalaytics_ICE/blob/master/ICE_8/DOCUMENT/graph.png)

Cross Entropy:

![img1](https://github.com/khushbukolhe/BigDataAnalaytics_ICE/blob/master/ICE_8/DOCUMENT/tensorboard.png)

Bias and CrossHint:

![img1](https://github.com/khushbukolhe/BigDataAnalaytics_ICE/blob/master/ICE_8/DOCUMENT/biasANDcROSSHINT.png)

![img1](https://github.com/khushbukolhe/BigDataAnalaytics_ICE/blob/master/ICE_8/DOCUMENT/biasANDcROSSHINT1.png)


### Configuration

1) PyCharm

2) Tensorflow 

3) Python 3.6

### Source Code

https://github.com/khushbukolhe/BigDataAnalaytics_ICE/tree/master/ICE_8/SOURCE

### Contribution : 

We contributed equally for this assignment.

Khushbu Shashikant Kolhe(9) - 50%

Shreyaa Sridhar(21) - 50%

### References

https://www.tensorflow.org/versions/r1.1/get_started/mnist/beginners

https://www.tensorflow.org/









