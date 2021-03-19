VIDEO LINK: 
### Q1: Plot the loss and accuracy for both training data and validation datausing the history object in the source code.
First, Import all the necessary libraries than load the test and train data. 
Displying the first image in training data:
```plt.imshow(train_images[0,:,:],cmap='gray')
plt.title('Ground Truth : {}'.format(train_labels[0]))
plt.show()
```
Start process the data.
convert each image of shape 28*28 to 784 dimensional which will be fed to the network as a single feature:
```
dimData = np.prod(train_images.shape[1:])
train_data = train_images.reshape(train_images.shape[0],dimData)
test_data = test_images.reshape(test_images.shape[0],dimData)
```
convert data to float and scale values between 0 and 1:
```
train_data = train_data.astype('float')
test_data = test_data.astype('float')
```
scale the data and then change the labels from integer to one-hot encoding.
creating sequential network: ```
model = Sequential()
model.add(Dense(512, activation='relu', input_shape=(dimData,)))
model.add(Dense(512, activation='relu'))
model.add(Dense(10, activation='softmax'))
```
Compile it and evalute the accuracy and loss which is of 97% and 16%.
Here is the plots of accuracy and loss: 