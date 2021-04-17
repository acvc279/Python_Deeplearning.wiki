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
1
Then compile and fit the model:`history=model.fit(X_train, y_train, validation_data=(X_test, y_test), epochs=epochs, batch_size=32)`
### Q2: