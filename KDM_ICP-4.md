# **Knowledge Discovery and Management**

## **Introduction**

In this lab we learned about integration of **Spark** with python and setting the environment in Pycharm. In this lab we set up the environment and discussed various transformations and action techniques on RDDs. After getting the basic knowledge of pyspark RDDs and dataframes we performed some tasks which are given below.

## **Tasks**

* Read a csv file into dataframe.
* Perform three tranformations on csv
* Perform three actions

### **Read File**

_**df = sql.read.csv("data.csv", inferSchema = True, header = True)**_

![](https://user-images.githubusercontent.com/44099157/74598574-4ccbbd00-5039-11ea-8699-1a8129954688.JPG)

### **Transformations**

In the first transformation I am selecting three columns and then filtering it on the basis of Senior citizen, gender and Internet service. The code is given below.

_**df2 = df1.filter((df1['gender'] == 'Male') & (df1['SeniorCitizen']==1) & (df1['InternetService']=='Fiber optic'))**_

![](https://user-images.githubusercontent.com/44099157/74598575-4ccbbd00-5039-11ea-816c-0470b48c12d8.JPG)

In the second transformation I am making a new column by using withcolumn command. This columns combines the streaming tv and streaming movie telling us wheter the customer does any of the both streaming or not.

_**df_check = df.withColumn('No Streaming(Tv and Movies)',when((col('StreamingTV')=='No') & (col('StreamingMovies')=='No'),'No streaming').otherwise('Stream'))**_

![](https://user-images.githubusercontent.com/44099157/74598576-4ccbbd00-5039-11ea-847b-39a7a6f48981.JPG)

In the third transformation I am making a new dataframe using filter command with a like operator inside. This column checks whether there is a word "year" present in the column or not. This line helps us making a dataframe of those customers who are on yearly subscription.

_**df_year = df.filter(df.Contract.like('%year%'))**_

![](https://user-images.githubusercontent.com/44099157/74598577-4d645380-5039-11ea-9de7-266d7e30242d.JPG)

### **Actions**

The first action I am performing is sum function on total charges. This action combines group by aggregate and sum function.

total_charge = df.groupBy().agg(F.sum("TotalCharges")).collect()

![](https://user-images.githubusercontent.com/44099157/74598572-4c332680-5039-11ea-8566-722145109172.JPG)

In the second action I am taking the first 10 rows of the dataframe and then converting it back to dataframe.

_**df_first = df.take(10)**_
_**df_convert = sql.createDataFrame(df_first)**_

![](https://user-images.githubusercontent.com/44099157/74598573-4ccbbd00-5039-11ea-9c4e-c1f938f2fda2.JPG)

In the third action I am taking the count of the dataframe.

df1.count()

![](https://user-images.githubusercontent.com/44099157/74598571-4c332680-5039-11ea-9bac-a411bf9f96af.JPG)