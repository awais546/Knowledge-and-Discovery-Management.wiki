# **Knowledge Discovery and Management**

## **Introduction**

In this ICP our major goal was to get aware of some of the basic NLP libraries of Python. For this ICP we are using two python NLP libraries.

1. Stanford Core NLP
2. NLTK

## **Stanford Core NLP**

To download Stanford core NLP use the following link.

https://stanfordnlp.github.io/CoreNLP/

After downloading extract the folder and download the English version of the library from the same site. Paste the jar file in the same folder.
Set the python environment by installing stanford core nlp library using the following pip command.

_**pip install stanfordcorenlp**_

After the installation go to the folder of the standford core nlp and run the following command in command prompt.

_**java -mx4g -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer-port 9000 -timeout  15000**_

The above command will start the server.

## **Tasks**

For this ICP we had to perform the NLP operations on a text file. The operations had to be performed via Stanford core NLP and NLTK separately. The tasks are as follows.

* Perform Tokenization
* Part of Speech Tagger
* Co referencing
* Sentiment Analysis

The screenshots and the code for the tasks performed are as follows.

### **Tokenization**

The project contain one text file. Some of the text screenshot is given below.

![](https://user-images.githubusercontent.com/44099157/73707151-4431c900-46c0-11ea-83b4-e4125115b1d5.JPG)

To run the tokenization download the _**punkt**_ through following command

_**nltk.download('punkt')**_

To get the tokenize list run the following command

_**tokens = nltk.word_tokenize(each)**_

![](https://user-images.githubusercontent.com/44099157/73707147-43993280-46c0-11ea-843d-336ccce9872c.JPG)

In order to tokenize through stanfordcorenlp library run the following command.

_**nlp.word_tokenize(each)**_

![](https://user-images.githubusercontent.com/44099157/73707149-4431c900-46c0-11ea-9ca4-285514664efe.JPG)

### **Parts of Speech Tagger**

Parts of speech tagger can be done through NLTK by using the following command.

_**tagged = nltk.pos_tag(tokens)**_

![](https://user-images.githubusercontent.com/44099157/73707150-4431c900-46c0-11ea-9f6f-4d165d15a3b7.JPG)

In order to tagged the POS through stanfrod core nlp use the following code.

_**nlp.pos_tag(each)**_

![](https://user-images.githubusercontent.com/44099157/73707148-43993280-46c0-11ea-98fc-568b569a3f12.JPG)

### **Sentiment Analysis**

In order to do the sentiment analysis using Stanford core nlp. Using the following piece of code.

![](https://user-images.githubusercontent.com/44099157/73711692-4d756280-46cd-11ea-8d23-538cf6c216ab.JPG)

The result is as follows.

![](https://user-images.githubusercontent.com/44099157/73711611-06876d00-46cd-11ea-8c1f-67c75659f44a.JPG)