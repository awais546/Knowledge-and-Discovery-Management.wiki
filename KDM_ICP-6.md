# **Knowledge Discovery and Management**

## **Introduction**

In this ICP we studied a technique to figure out the topics of the a given corpus. To determine the topics in the corpus we use method or a technique knows as LDA. In this ICP we have imported a some libraries in order to use the LDA. The libraries are as follows.

* **NLTK (For pre-processing of text)**
* **Pandas (For reading and writing of the file)**
* **Gensim (Library for importing the LDA in order to determine the topics in corpus)**

In this technique we are reading a file (csv). Then we only select the necessary columns of which we want to find the topics. For example in the csv file containing the data of tweets we can pick the column of text tweets only. After that we can remove the stop words. We can also add some new stop words.

![](https://user-images.githubusercontent.com/44099157/76171178-7074b580-6156-11ea-8e6f-fa8c65841b11.JPG)

After this we can import the Gensim model. This model will be trained on the corups and we have to define some parameters through which we can change the results. The parameters are as follows.

* **Number of passes (Number of epochs to train the model)**
* **Number of words**
* **Number of topics**

## **Result # 1**

In this we picked the parameters are as follows.
* Passes = 15
* Words = 4
* Topics = 7

The result is as follows.

![](https://user-images.githubusercontent.com/44099157/76170914-7c5f7800-6154-11ea-88e5-dba84b92319c.JPG)

This first test shows that topics are somehow independed. Some of the topics are intersecting. Most of the topics lie close to on another.

## **Result # 2**

In this we picked the parameters are as follows.
* Passes = 15
* Words = 4
* Topics = 10

![](https://user-images.githubusercontent.com/44099157/76170915-7c5f7800-6154-11ea-9c82-f484d2424750.JPG)

In this we increased the number of topics but we kept the other parameters same as in the first example. The result shows that increasing the number of topics increase the overlapping.

## **Result # 3**

In this we picked the parameters are as follows.
* Passes = 30
* Words = 4
* Topics = 10

![](https://user-images.githubusercontent.com/44099157/76170917-7cf80e80-6154-11ea-81d7-b90c45054582.JPG)

In this example we increased the number of passes (epochs) of training the model. The result shows that overlapping is still there but the topics are now a little bit far from each other.

## **Result # 4**

In this we picked the parameters are as follows.
* Passes = 5
* Words = 4
* Topics = 4

![](https://user-images.githubusercontent.com/44099157/76170910-7a95b480-6154-11ea-8486-6cc5f043c024.JPG)

In this example we have decreased each parameter and the result shows that topics are far from each other but some of the topics have a a very big overlapping.

## **Result # 5**

In this we picked the parameters are as follows.
* Passes = 20
* Words = 4
* Topics = 4

In this example we have increased the number of passes but kept the number of words and number of topics low. This is showing a good result as all the topics are now independent and showing no overlapping. 

