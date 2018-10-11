## **NAME: HARISH CHANDRA JYOSHI**

## **CLASS ID:12**

## **UMKC MAIL ID : hjddh@mail.umkc.edu**

## **NAME:VENKATA AKHILA KRISHNA ATLURI**

## **CLASS ID:04**

## **UMKC MAIL ID : vagq2@mail.umkc.edu**

## **Video link:** https://youtu.be/9Z_C7MxoUDs


### **TASK1:**

**a) Choosing any dataset and plotting each category in dataset.**
 
we have choose diabetes as our dataset and plotted each of the category in the dataset. we made use of seaborn library and matplotlib to plot the each category in the dataset.

**AGE**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/age.png)

**BMI**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/bmi.png)

**BP**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/bp.png)

**SEX**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/sex.png)

**S1**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/s1.png)

**s2**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/s2.png)

**s3**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/s3.png)

**s4**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/s4.png)

**s5**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/s5.png)

**s6**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/s6.png)

**Y**
![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/plots/y.png)

**b) creating and evaluating one model based on naive bayes classification**

we have choose diabetes as our dataset and performed naive bayes classification and evaluated our model and printing the test accuracy of the model.

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/part1.png)

### **TASK2:**
  
**Implementing Support Vector Machine classification:**

we have choose diabetes as our dataset and implemented "poly" kernel with degree=4 and "rbf" kernel and compared the accuracy between two models.

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/part2.png)

comparing the results we found out that rbf kernel has the greater accuracy in the diabetes dataset. Generally the accuracy depends on the c and gamma parameters. More the random state, greater the accuracy.

### **TASK3:**

**Performing summarization on the text data:**

we have taken a text file and performed lemmatization. we have implemented word tokenization initially and implemented lemmatization and bigrams on the tokens and later implemented sentence tokenization, extracted them and concatinated the sentences. 

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/part3_1.png)

**Output:**

![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/part3_2.png)

### **TASK4:**

**Reporting your views on the k nearest neighbor algorithm when we change the K**

Here we have taken digits dataset and implemented k nearest neighbour algorithm on this.
divided the data into training and testing data.
Calculated the accuarcy scores by changing the K values.


![](https://github.com/Harish-Chandra95/Python-/blob/master/lab2/Documentation/part4.png)

When we provide a smaller value for k, suppose k=1, it provides more natural fit and leads to less variance, and when we provide a greater value for k, like k=50, it overfits the model and leads to high variance.

we got a accuracy of 99.7% when k=1 and accuracy of 95.5 when k=50.


## **References:**

1.https://stackabuse.com/k-nearest-neighbors-algorithm-in-python-and-scikit-learn/

2.https://stackoverflow.com/questions/42191717/python-random-state-in-splitting-dataset/42197534

3.https://www4.stat.ncsu.edu/~boos/var.select/diabetes.html

4.https://seaborn.pydata.org/tutorial/categorical.html