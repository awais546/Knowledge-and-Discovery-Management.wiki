# **Knowledge Discovery and Management ICP-1**

## **Introduction**

The purpose of this ICP was to get aware of the environment of **InelliJ** and how to setup it for a new project.

## **Task**

The task of this ICP are as follows 
* to make a new Scala project.
* import a new Repository from Maven.
* push the folder/files on github

### **New Project**

In order to make a new project open IntelliJ. Go to File->New->Project.

![](https://user-images.githubusercontent.com/44099157/73227739-1ab1f400-413a-11ea-9840-53ce5f00428f.JPG)

Select Scala->sbt.

![](https://user-images.githubusercontent.com/44099157/73227740-1ab1f400-413a-11ea-9bf3-4fbe082cbe2b.JPG)

Give the name of the project and create it. The project will be created.

### **Import Repository**

To import a Library from Maven open the below link.

https://mvnrepository.com/

Search for the desired repository. Select the desired version. Then click on the sbt tab and copy the text.

Paste the text in the build.sbt file.

![](https://user-images.githubusercontent.com/44099157/73228557-901ec400-413c-11ea-8dc5-0c065d04642d.JPG)

![](https://user-images.githubusercontent.com/44099157/73228558-901ec400-413c-11ea-9c91-524701291de7.JPG)

### **Push to GitHub**

In order to push the file on Github follow the following steps.

* Create a new repository in your GitHub account.
* Open the Git Bash in the folder where all the files of the project are present.
* Run the following commands
     1. git init
     2. git remote add link of the repository
     3. git add -A
     4. git commit -m "message"
     5. git push -u original master
![](https://user-images.githubusercontent.com/44099157/73228881-792ca180-413d-11ea-836c-0efe98c9db13.JPG)

![](https://user-images.githubusercontent.com/44099157/73228879-792ca180-413d-11ea-808f-d6742c82b294.JPG)

