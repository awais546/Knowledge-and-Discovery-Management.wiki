# **Knowledge Discovery and Management**

# **Introduction**

In this lab we learned about basics of deep neural network and made a basic Convolutional nueral network. For this lab we took a dataset which was present in Keras library as MNIST dataset. This dataset has images of numerical values from 0 to 9. We had to predict the accuracy of our model using this dataset and also predict on this trained model.

## **Task**

* **Make a CNN and train it on a dataset (MNIST)**
* **Determine the accuracy**
* **Train the model on another dataset and write its observations**

For making CNN we are using 8 filters and the filter size is 3 with pool size 2. For this we are using 2 epochs.
In order to import the MNIST dataset you can use the following line.

_**from keras.datasets import mnist**_

![](https://user-images.githubusercontent.com/44099157/80055310-fb332900-84e6-11ea-8e63-908e53100c6c.JPG)

For this we are using keras.

![](https://user-images.githubusercontent.com/44099157/80055306-fa9a9280-84e6-11ea-8a40-3942fdd406f0.JPG)

In the next part of the task we had to train the model using another dataset. For this part of the task I am using PyTorch. The dataset I am using is Fashion MNIST dataset. This dataset contains the images of cloths. To import the libraries use the following imports.

_**import torch**_
_**from torchvision import datasets, transforms**_

I am using the following line to make the model.

**model = nn.Sequential(nn.Linear(28*28,128),nn.ReLU(),nn.Linear(128,64),nn.ReLU(),nn.Linear(64,10),nn.LogSoftmax(dim=1))**

The number of Epochs I am using for this is 5. The loss is calculated and shown in the following screenshot.

![](https://user-images.githubusercontent.com/44099157/80055307-fb332900-84e6-11ea-9f85-7e007d6a7887.JPG)

A sample image is shown the following screenshot.

![](https://user-images.githubusercontent.com/44099157/80055309-fb332900-84e6-11ea-907c-ba9e505d26dc.JPG)

The result of the fashion mnist can be shown as follows

![](https://user-images.githubusercontent.com/44099157/80055304-fa9a9280-84e6-11ea-9723-9dc4f495194b.JPG)

![](https://user-images.githubusercontent.com/44099157/80055302-fa01fc00-84e6-11ea-8455-53ee9295dd29.JPG)