# Hotel Reviews Sentiment Analysis

## Problem Domain
This project belongs to the domain of **Customer Experience Analysis** and **Opinion Mining for Business Intelligence**.

Understanding customer opinions from hotel reviews helps businesses improve service quality and customer satisfaction.

---

## Project Objective
**NOTE:** In this project I tried my best to save you a lot of time by sharing clear explanation and project roadmap + including all the references that helped me doing this project about sentiment analysis.

In this project we’ll be doing sentiment analysis on “Hotel reviews”, supplied by customers/visitors.

The goal is to leverage supervized machine learning technique (**binary classification**) on the hotel reviews:
- **Positive sentiment** → Customer is satisfied
- **Negative sentiment** → Customer is not satisfied

The task is framed as a **binary classification problem**.

On a very first step we will be using using **Support Vector Machine SVM (SVC)** as the classification model.

IN the coming versions, We will perform some tuning on the SVC trying diff archituctures of the svc with selecting the best the hyperparm and kernal.

then also multiple versions will be released after then, leveraging other classifiers with diffrent design architectures and compare each time their performances.
---

## Dataset
**Description of the dataset :**

So the dataset consists of raw hotel customer reviews containing:
- Review text (natural language)
- Sentiment label (positive / negative)

---

## Methodology
The project follows a classical Natural Language Processing (NLP) pipeline:

1. Text preprocessing:
   - Lowercasing
   - Removing special characters
2. Feature extraction using **TF-IDF Vectorization**
3. Train-test split
4. Model training using **Support Vector Machine (SVM)**
5. Model evaluation using:
   - Confusion Matrix
   - Classification metrics

---

## Model: Support Vector Machine (SVM)

Support Vector Machine works by constructing an **optimal hyperplane** in an **n-dimensional space** such that the margin between data points of different classes is maximized.

- The data points closest to the hyperplane are called **support vectors**
- The distance between the hyperplane and the closest points is known as the **margin**

So, SVM works in a way that we train the model with a lot of data.
SVM will plot an optimal hyperplane according to the data that will be given to it.
After that when we will give it raw data instances then it will try to put it on either side of the plane. (project it)

### Types of SVM:
1. **Linear SVC**
   - Used when data is linearly separable
   - Separation is done using a straight line (or hyperplane)
2. **Non-linear SVC**
   - Used when data cannot be separated linearly
   - Uses kernel functions such as polynomial or RBF

Once trained, the SVM model projects new data points and assigns them to one side of the hyperplane, determining the sentiment class.
<img src="Linear SVM Classifer.png" width="400"/>
<img src="Non Linear SVM Classifer.png" width="400"/>
<img src="linear vs non_linear svm.png" width="400"/>
---

## Why SVM?

### Strengths:
- (1) Can be used for both **classification and regression**
- (2) It is robust = not much impacted by data with **noise and outliers**
- (3) The prediction results using this model are very promising
- (4) Highly customizable through kernel selection (it's kernal is versatile)

### Weaknesses:
- (1) Computationally expensive ===> It is slow for a large dataset (dataset with either a large number of features or a large number of instances).
- (2) It is quite memory-intensive.
- (3) The SVM model is very complex- almost like a black box when it deals with a high-dimensional data set. Hence, it is very difficult and close to impossible to understand the model in such cases.

---

## Results & Evaluation
The trained SVM model demonstrates good performance in classifying hotel reviews into positive and negative sentiments.

Evaluation metrics include:
- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-score
Then we made some interpertation based on the metric results
---
## Future Versions & Improvements

This version (**v1.0**) focuses on **SVM (SVC) as the standard classifier model**.  

- First step: we use **Linear SVC** with default hyperparameters.  

In later versions, we plan to explore:

1. **Other variants of SVC**
   - Kernel tuning (RBF, Polynomial)
   - Hyperparameter optimization
2. **Other classifiers**:
   - Logistic Regression
   - Naive Bayes
   - Random Forest
   - XGBoost
   - decision tree
   - k-NN

## References 
-The references below contain some conference papers of the Association for the Advancement of Artificial Intelligence (AAAI) of all the years even newest papers of 2025 such that everyone here can check straight to the point any topic that he want to understand and save a lot of time !
-also the Jurafsky & Martin research work is sooo very helpful!

-the references also contain many official documentation all for understanding Python for data science practices!
( Hope il will save a lot of time ;) ! ) 

- Scikit-learn Feature Extraction  
  https://scikit-learn.org/stable/modules/feature_extraction.html

- Speech and Language Processing – Jurafsky & Martin  
  https://web.stanford.edu/~jurafsky/slp3/

- IBM – Feature Extraction  
  https://www.ibm.com/think/topics/feature-extraction

- IBM – Vector Embeddings  
  https://www.ibm.com/think/topics/vector-embedding

- IBM – Supervised Learning  
  https://www.ibm.com/think/topics/supervised-learning

- Scikit-learn Preprocessing API  
  https://scikit-learn.org/stable/api/sklearn.preprocessing.html

- Snowflake – Support Vector Machine  
  https://www.snowflake.com/en/fundamentals/support-vector-machine/

- GeeksforGeeks – Seaborn  
  https://www.geeksforgeeks.org/python/introduction-to-seaborn-python/

- AAAI Conference  
  https://aaai.org/conference/aaai/

- helpful Youtube video on Precision vs Recall
  https://www.youtube.com/watch?v=qWfzIYCvBqo&t=136s

- Another helpful Youtube video on Precision vs Recall & best practises of choosing between these metrics when evaluating your model 
  https://www.youtube.com/watch?v=BYQQlCVt4aE


---

## Author
**Imen Chraiet - CS Research Master Class Student**  
