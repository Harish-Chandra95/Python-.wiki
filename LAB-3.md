## **NAME: HARISH CHANDRA JYOSHI**

## **CLASS ID:12**

## **UMKC MAIL ID : hjddh@mail.umkc.edu**

## **NAME:VENKATA AKHILA KRISHNA ATLURI**

## **CLASS ID:04**

## **UMKC MAIL ID : vagq2@mail.umkc.edu**

## **Video link: https://youtu.be/9Z_C7MxoUDs**

## **TASK1:**

### **Implement the Linear Regression with any data set of your choice**

**I have used MNIST as my dataset and performed linear regression in the following scenarios:**

To perform linear regression, we used MNIST dataset which consists of digits and built a sequential model. we tuned the hyperparameters and calculated the loss and accuracy and plotted the graphs in the tensorboard and plotted the loss using matplotlib and in tensorboard. 

**Scenario 1:**
 
Batch size: 140
epoch:100
activation:relu
optimizer: SGD
Accuracy= 77%
loss= 4%

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/l1c.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/linear1.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/l1%20graph.png)

**Scenario 2:**
 
Batch size: 60
epoch:100
activation:relu
optimizer: SGD
Accuracy= 83%
loss= 3%

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/l2c.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/linear2.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/l2%20graph.png)

**Scenario 3:**
 
Batch size: 60
epoch:30
activation:relu
optimizer: SGD
Accuracy= 84%
loss= 4%

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/l3c.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/linear3.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/l3%20graph.png)

**Scenario 4:**
 
Batch size: 140
epoch:100
activation:tanh
optimizer: RMSprop
Accuracy= 84 %
loss= 4%

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/l4c.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/linear4.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/l4%20graph.png)

## **Observation:** 
From the scenarios, we can say that scenario 1 and 2 performed better as the loss was 3% but the scenario 1 has the advantage as it has greater accuracy. Scenario 4 has the greater accuracy with a loss 0f 4

## **Task2:**

### **Implement 5the Logistic Regression with any data set of your choice**

**I have used MNIST as my dataset and performed linear regression in the following scenarios:**


To perform logistic regression, we used MNIST dataset which consists of digits and built a sequential model. we tuned the hyperparameters and calculated the loss and accuracy and plotted the loss and graphs in the tensorboard. 

**Scenario 1:**
 
Batch size: 140
epoch:100
activation:softmax
optimizer: SGD
Accuracy= 92%
loss= 28%

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/lo1c.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/logistic1.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/lo1%20graph.png)

**Scenario 2:**
 
Batch size: 50
epoch:100
activation:softmax
optimizer: SGD
Accuracy= 92%
loss= 27%

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/lo2c.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/logistic2.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/lo2%20graph.png)


**Scenario 3:**
 
Batch size: 50
epoch:130
activation:softamx
optimizer: SGD
Accuracy= 92%
loss=29%

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/lo3c.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/logistic3.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/lo3%20graph.png)

**Scenario 4:**
 
Batch size: 140
epoch:100
activation:softamx
optimizer: RMSprop
Accuracy= 93%
loss=29%

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/lo4c.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/logistic4.png)

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab3/Documentation/lo4%20graph.png)

## **Observation:**

From the above cases, we can say that scenario 2 has performed better as it has a 27% loss which is a bit less compared to other cases. case 4 has the greater accuracy of 93% but has a loss of 29%. 

## **References:**

1. https://keras.io/optimizers/

2. https://machinelearningmastery.com/regression-tutorial-keras-deep-learning-library-python/

3. https://keras.io/utils/