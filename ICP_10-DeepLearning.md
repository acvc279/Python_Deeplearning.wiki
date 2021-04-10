### VIDEO LINK:https://drive.google.com/file/d/1dIklqHFcH9xOV37OqqrhZRNYwwA6tK3T/view?usp=drivesdk
### Q1: In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run.
First Import all the required libraries then impot the data. Remove unwanted values from the data.
* Tokenizing the data ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/1.PNG)
* geting vacablury from the data ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/2.PNG)
* target encoding ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/3.PNG)
* split train and test the data ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/4.PNG)
* error 1:NameError ![](https://github.com/acvc279/Python_Deeplearning/blob/main/ICP_10%20Deeplearning/Screenshots/Q1error.PNG)
* error 2 and 3: ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/6.PNG)
* output: ![](https://github.com/acvc279/Python_Deeplearning/blob/main/ICP_10%20Deeplearning/Screenshots/Q1.1.PNG)
### Q2: Add embedding layer to the model, did you experience any improvement?
First import all the required libraries then load the data. Remove unwanted label from data. read the data.
* tokenizing the data ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/1.PNG)
* target encoding ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/3.PNG)
* embadding the data ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/21.PNG)
* building a sequential model ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/22.PNG)
* we found the decrease in accuracy the val_acc is around 49 ![](https://github.com/acvc279/Python_Deeplearning/blob/main/ICP_10%20Deeplearning/Screenshots/Q2.PNG)
### Q3: Apply the codeon 20_newsgroup data set we worked in the previous 
### classesfromsklearn.datasets importfetch_20newsgroupsnewsgroups_train =fetch_20newsgroups(subset='train', shuffle=True, categories=categories,)
load the data from fetch_20newgroups
* tokinnizing the data ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/1.PNG)
* embadding the data ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/21.PNG)
* building the model ![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp10/22.PNG)
* output: ![](https://github.com/acvc279/Python_Deeplearning/blob/main/ICP_10%20Deeplearning/Screenshots/Q3.PNG)
Learned from these icp: embbeding and activation functions