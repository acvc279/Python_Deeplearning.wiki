### VIDEO LINK: https://drive.google.com/file/d/1CamJP3AyKgrbAm1oGBj4jaO9KSYsW0-h/view?usp=drivesdk
### Q1. Change the classifier in the given source code to 
### a. SVMand see how accuracy changes
### b. Setthe tfidf vectorizer parameter to use bigram and see how the accuracy changes TfidfVectorizer(ngram_range=(1,2))
### c. Settfidf vectorizer argument to use stop_words='english'and see how accuracy changes
First import all the required packeges, then get the twentytrain to do vectorizer by doing this:![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/1.11.PNG)
then set the vectorrizer with given range and also declare anther with given argument:![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/1.1.PNG)
Undergone to fit model to find the better accuracy for training:![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/1.2.PNG)
Then find the MultinomialNB accuracy,MultinomialNB accuracy on bigram and MultinomialNB accuracy when adding the stopwords.
![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/1.3.PNG)
After doing these we find SVM and seen how the accuraccy changes:![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/1.4.PNG)
### Q2 Extract the following web URL text using BeautifulSoupand save the result in a file “input.txt”.
Impored all the required libraries then extract the web URL in a function:
![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/2.1.PNG)
Then create a file and append all the data in to it.
### Apply the following on the “input.txt” file: •Tokenization •POS •Stemming •Lemmatization •Trigram •Named Entity Recognition.
Import Natual language toolkit then read the extracted file:
![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/3.1.PNG)
Implemmented word streaming and scentence streaming:
![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/3.2.PNG)
Implemented streaming(converts the word in to a base form):![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/3.3.PNG)
Implementing POS And Lemmatization(Converts the word in to a meaningful base form):
![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/3.4.PNG)
Implenting Trigram(Sequence of words):
![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/tri.PNG)
Implementing Named entity recognization(classifies the data in to catagories):
![](https://github.com/acvc279/Wiki-Images/blob/main/Images/ICP_7/3.last.PNG)
Here the output:
![](https://github.com/acvc279/Python_Deeplearning/blob/main/ICP_7/Screenshots/Q2(2).PNG)
Learned from these ICP:Natural language toolkit