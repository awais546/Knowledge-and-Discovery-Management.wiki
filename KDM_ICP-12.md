# **Knowledge Discovery and Management**

## **Introduction**

In this lab we studied about the Recurrent neural network. The lab included basic working or RNN followed by an example of determining which emails are Spams and which are not. The dataset was present in a CSV file containing two columns. First columns represents two classes namely 'ham' and 'spam'. The number of hams emails in the dataset are **4828** and spans are **747**. 

## **Task**

We have to modify the dataset using the following methods

* oversampling (increasing the number of rows in minority class)
* under sampling (decreasing the number of rows in the majority class)

## **Spam and Ham count**

### **Without any sampling**
Before sampling we can see that the ratio of spam and ham emails are as follows.

![](https://user-images.githubusercontent.com/44099157/80480526-75641300-8916-11ea-9d14-b3a5843a3e04.JPG)

### **Oversampling**
Oversampling is done in the Spam class. The number of spam email are doubled and the result is shown in the following screenshot.

![](https://user-images.githubusercontent.com/44099157/80480527-75641300-8916-11ea-98ca-351d94d1bb41.JPG)

### **Undersampling**
Undersampling is done in Ham class. The number of Ham email are decreased by 2500 and the result is shown in the following screenshot.

![](https://user-images.githubusercontent.com/44099157/80480528-75641300-8916-11ea-870e-77a35fbfc2c6.JPG)

Three models are made separately for normal, oversampled and undersampled datasets. After that they are trained on the respective training data.

![](https://user-images.githubusercontent.com/44099157/80480524-75641300-8916-11ea-8c3a-69522f04b21f.JPG)

![](https://user-images.githubusercontent.com/44099157/80480522-74cb7c80-8916-11ea-835b-acbf01081824.JPG)

### **Accuracy**

Accuracy of all the models are given below. In the following screenshot we can see that the accuracy is increased after modifying the dataset using oversampling and undersampling. 

![](https://user-images.githubusercontent.com/44099157/80480521-74cb7c80-8916-11ea-9c50-cfebcc84c4f4.JPG)
