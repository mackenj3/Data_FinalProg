# Data_FinalProg
Data 471 - Repo for Tasks





## Task 15

For running predictions on task15 open the Task15.ipynb and execute the import cells, the CNN cells and the prediction cell. 
Then run the following command in any cell of your choice, I do have a template cell already set up.

``` predict("File_input_test.X", "File_output.ct")```

This should load the model, normalize the input just like we do when we train the model and then generate predictions and output to a .CT file. it should use the gpu if available.
If you want to retrain a model you can rerun the cell that is featured or you can make a cnn  with
```

device = torch.device("cuda" if torch.cuda.is_available()

cnn = CNN().to(device)


cnn.fit(X_train,y_train, epochs = 40, batch_size=32)
```
If you make sure to load the required imports first this should retrain the model given You have a input and label set called X_train and y_train Respectively.
