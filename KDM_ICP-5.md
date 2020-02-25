# **Knowledge Discovery and Management**

## **Introduction**

In this ICP we covered the concepts of calculating TF and TF-IDF with the integration of multiple techniques e.g lemmatization and ngrams. This ICP was done by the integration of different libraries namely Pyspark, Pandas, NLTK etc. The tasks and its results given in the following document.

## **Task**

This ICP included multiple tasks which are as follows.
**TF-IDF**

* Find out the top TF-IDF words for the 5 document input.
* Find out the top TF-IDF words for the lemmatized input
* Find out the top TF-IDF words for the n-gram based input.

**W2V-TF-IDF**

* Try without NLP
* Try with Lemmatization
* Try with NGrams

### **Find out the top TF-IDF words for the 5 document input.**

The files are present in the input folder as shown in the following screenshot.

![](https://user-images.githubusercontent.com/44099157/75224101-7a1d1700-576d-11ea-9d55-dbb10824ca17.JPG)

The code to read the files is given below.

![](https://user-images.githubusercontent.com/44099157/75224100-7a1d1700-576d-11ea-8339-810d1284dbb8.JPG)

The code to calculate the TF is given below.

![](https://user-images.githubusercontent.com/44099157/75224096-7a1d1700-576d-11ea-9345-a57b99a910c6.JPG)

The code to calculate the IDF is given below.

![](https://user-images.githubusercontent.com/44099157/75224099-7a1d1700-576d-11ea-8107-98c2f26871ab.JPG)

I have calculated the top 5 words. The result is as follows.

![](https://user-images.githubusercontent.com/44099157/75224109-7b4e4400-576d-11ea-8f8d-ead9ada8806a.JPG)

### **TF-IDF words for the lemmatized input**

The code for the lemmatization is ass follows.

![](https://user-images.githubusercontent.com/44099157/75224102-7ab5ad80-576d-11ea-9baf-db9b1ad8fec8.JPG)

After lemmatization the sentences will become as follows.

![](https://user-images.githubusercontent.com/44099157/75224105-7ab5ad80-576d-11ea-9762-cf51260a3dcc.JPG)

The result of the final tf-idf with lemmatization is as follows.

![](https://user-images.githubusercontent.com/44099157/75224093-79848080-576d-11ea-9642-25d99e9882a5.JPG)

### **TF-IDF words for the n-gram based input**

The code for calculating the n-gram is as follows. I am using the bi-grams that is why I am using the constant 2.

![](https://user-images.githubusercontent.com/44099157/75224108-7ab5ad80-576d-11ea-944b-d1011d943551.JPG)

The result of tokenization is given below.

![](https://user-images.githubusercontent.com/44099157/75224107-7ab5ad80-576d-11ea-830f-163aa7175a35.JPG)

The result of the final code is given as below.

![](https://user-images.githubusercontent.com/44099157/75224095-79848080-576d-11ea-89c9-23b96448033c.JPG)


### **Try without NLP**

In order to import the word2vec library use the following code.

_**from pyspark.ml.feature import Word2Vec**_

For fitting the word2vec use the following code.

![](https://user-images.githubusercontent.com/44099157/75228541-d71ccb00-5775-11ea-8922-94b98fb14862.JPG)

The result of fit can be shown as follows.

![](https://user-images.githubusercontent.com/44099157/75228534-d5eb9e00-5775-11ea-8c14-2902a257d930.JPG)

The final result of the synonyms is as follows.

![](https://user-images.githubusercontent.com/44099157/75228537-d6843480-5775-11ea-93ac-657b21c29d8f.JPG)

### **Try with Lemmatization**

In all these tasks we are using the same code. In order to do the lemmatization we are using the lemmatize input sentences from the task 1-a and the using the code of word2vec fit to produce the result.

![](https://user-images.githubusercontent.com/44099157/75228535-d5eb9e00-5775-11ea-9b66-a85d80aeb271.JPG)

The final result of the synonyms are as follows.

![](https://user-images.githubusercontent.com/44099157/75228539-d6843480-5775-11ea-8f78-f19af7201abd.JPG)

### **Try with NGrams**

For this we are using the ngram input from the task 1-c. We are also using the same word2vec fit code to produce the result for our bi grams. Following is the result of the fitting model.

![](https://user-images.githubusercontent.com/44099157/75228536-d6843480-5775-11ea-9fdc-90daff37458b.JPG)

The final result of the synonyms for ngram is as follows.

![](https://user-images.githubusercontent.com/44099157/75228540-d6843480-5775-11ea-8561-e6ff699984a3.JPG)