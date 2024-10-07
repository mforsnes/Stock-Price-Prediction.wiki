This repository contains two models I developed for a group project.  The goal of this project is to improve upon current stock price prediction methods using LSTM architectures by exploring the use of two novel architectures.  

The Temporal Fusion Transform model is a transformer based model. It is large and inefficient and takes a very long time to train and run, but results in a very high degree of accuracy for stock price prediction.   Below shows a two year run of data where the actual price is in red and the model prediction is in blue.  This is done using a sliding window where the model makes the next day's prediction using the previous 30 days of data. 

![image](https://github.com/user-attachments/assets/932ea164-4a0f-4acc-812f-1e8f471ac2e4)

[TFT Architecture](https://github.com/user-attachments/files/17285353/transformer_model_1.pdf)

The Temporal Convolution Network model uses an adaptation of CNN architecture to process temporal data.  The TCN architecture did not achieve as high of degree of accuracy as the TFT model, but is much faster to train and run.  Below shows a similar graph as above but for the TCN model.

![image](https://github.com/user-attachments/assets/6887c7e9-b51c-4e70-b25f-4431cfec79f2)

[TCN Architecture](https://github.com/user-attachments/files/17285354/tcn_model.2.pdf)

The code is set up to pull from the Yahoo Finance database.  One can change the stock ticker in the code to any stock provided it is present in this database.  As an academic project, these models are setup mostly as a proof of concept that can be further implemented into a larger application.