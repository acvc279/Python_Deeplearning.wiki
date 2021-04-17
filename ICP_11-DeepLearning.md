### VIDEOLINK: 
### Q1:Follow the instruction below and then report how the performance changed.(apply all at once) 
### * •Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
### * •Dropout layer at 20%.
### * •Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
### * •Max Pool layer with size 2×2.•Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
### * •Dropout layer at 20%.•Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
### * •Max Pool layer with size 2×2.
### * •Convolutional layer, 128feature maps with a size of 3×3 and a rectifier activation function.
### * •Dropout layer at 20%.
### * •Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
### * •Max Pool layer with size 2×2.
### * •Flatten layer.•Dropout layer at 20%.
### * •Fully connected layer with 1024units and a rectifier activation function.
### * •Dropout layerat 20%.
### * •Fully connected layer with 512units and a rectifier activation function.
### * •Dropoutlayer at 20%.
### * •Fully connected output layer with 10 units and a Softmax activation functionDid the performance change?
Imported all the required libraries.Load data cifar10.load_data(). Normalize the inputs.
Then create a sequentional model and apply all in to it.
![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp11/1.PNG)
Then compile and fit the model:`history=model.fit(X_train, y_train, validation_data=(X_test, y_test), epochs=epochs, batch_size=32)`
Before adding the above layers we executed source code with the accuracy of 70.41%
output before adding layers:![](https://github.com/acvc279/Wiki-Images/blob/main/Images/icp11/2.PNG)
After adding the above layers we got the accuracy of 
here is the output: 
### Q3:Visualize Loss and Accuracy using the history object.
After Completing of first task visualize the data in the form of graph for loss and accuraccy.
;
### Q2(Bonus Question):Predict the first 4 images of the test data using the above model. Then, compare withthe actual label for those 4 images to check whether or not the model has predicted correctly.