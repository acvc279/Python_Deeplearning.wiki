### VIDEO LINK: 
###Q1: Use the use case in the class Add more Dense layers to the existing code and check how the accuracy changes.
Imported all the required libraries and then load data.
perform Train test split on the data and also perform Sequential Model:
```np.random.seed(155)
my_first_nn = Sequential() # create model
my_first_nn.add(Dense(20, input_dim=8, activation='relu')) # hidden layer
my_first_nn.add(Dense(1, activation='sigmoid')) # output layer
```
Perform complition:
```my_first_nn.compile(loss='binary_crossentropy', optimizer='adam', metrics=['acc'])
my_first_nn_fitted = my_first_nn.fit(X_train, Y_train, epochs=100, initial_epoch=0)
```
Then print the accuracy with summary:
```print(my_first_nn.summary())
print(my_first_nn.evaluate(X_test, Y_test))
```
Then perform the dense layer for three times.
From the output, we observed that Accuracy is increasing after performing dense layer From first to Fourth Layer is 66%,69%,71%,73%
### Q2 Change the data source to Breast Cancer dataset available in the source code folder and make required changes. Report accuracy of the model.
