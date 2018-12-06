## **NAME: HARISH CHANDRA JYOSHI**
## **CLASS ID:12**
## **UMKC MAIL ID : hjddh@mail.umkc.edu**
## **NAME:VENKATA AKHILA KRISHNA ATLURI**
## **CLASS ID:04**
## **UMKC MAIL ID : vagq2@mail.umkc.edu**
## **Video link:** https://youtu.be/nhTFhLqcVhg


### **TASK1:**
 **Implement the text classification with CNN model, with a new dataset which is not used in the class**

Here we are performing text classification on the SMS spam dataset.The dataset contains labels and text columns and wwe performed data preprocessing. We then split the dataset into training and testing and eventully created a CNN model.

**Hyperparameters:**
Batch size=512

Optimizer=Adam

Epochs=20

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab4/Documentation/tc_cnn_code.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab4/Documentation/tc_cnn.png)

we have achieved an accuracy of 99.8% loss:0.0017  validation accuracy=99.2%  val loss:0.065

From the above results, we observe that the model is performing really well with good accuracy.


### **TASK 2:**

**Implement the text classification with RNN/LSTM model.**

We have implemented text classification with LSTM model on the spam dataset. we split the data into training and test dataset with 75 and 25% respectively. we then created an LSTM model.

**Hyperparameters:**

Batch size=512

Optimizer=Adam

Epochs=20

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab4/Documentation/tc_LSTM_code.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab4/Documentation/tc_lstm.png)

We achieved an accuracy of 99.5% and a loss of 0.0136 and validation accuracy of 99.4% and val loss of 0.414

From the above results, the model is performing pretty well with a good training and almost the same validation accuracy.

### **TASK3:**

**Compare the results of CNN and RNN/LSTM models**

**Comparsion:**

**CNN:**

Batch size=512

Optimizer=Adam

Epochs=20

Accuracy:99.8%

Loss: 0.0017

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab4/Documentation/tc_cnn.png)

**LSTM:**

Batch size=512

Optimizer=Adam

Epochs=20

Accuracy:99.5%

Loss: 0.0136

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab4/Documentation/tc_lstm.png)

BOTH the models are performing almost the same with text classification with respect to this dataset.

RNN model has an accuracy of 99.8%

LSTM model has an accuracy of 99.5%

However RNN model has a slight upperhand because it has less training loss compared to LSTM.

### **TASK4:**
 **Implement the image classification with CNN model**

Dataset used: CIFAR100

The Dataset consists of 50,000 32x32 color training images, labeled over 100 categories, and 10,000 test images.

The output is shown below:

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab4/Documentation/image.png)

Code:
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab4/Documentation/tc_image_code.png)

**References:**

1.https://keras.io/datasets/

2.https://www.analyticsvidhya.com/blog/2018/03/comprehensive-collection-deep-learning-datasets/

