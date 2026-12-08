# Hate speech detection capstone project
## Introduction
The internet gives us the right to free speech, but we know this right cannot be absolute. With freedom comes chaos. Here the name of this chaos is "Hate Speech". X (formerly known as twitter) gives us this right. We have collected a dataset of tweets from kaggle to train this model of hate speech detection.

## Exploring Data
By using matplotlib and seaborn we plotted a graph showing the number of tweets which were hateful compared to which were not:

<img width="590" height="454" alt="image" src="https://github.com/user-attachments/assets/b60eba67-9893-4f0c-b240-29eb0bc0e0c5" />

## Data Cleaning
The tweets we collected contains characters that are not necessary to train our model, such as "!@#$". The tweets also contain stopwords, which are also unnecessary. These are removed from the dataset to avoid errors in the resulting model.

## Converting text into features
Then we converted cleaned text into TF-IDF feature vectors with a maximum of 8000 features

## Train-Test Split
We split the data into training and testing sets while maintaining label distribution

## Model Training
We used accuracy score, classification report and confusion matrix from sklearn metrics for evaluating our models.
We trained three models:
- Logistic Regression Model
- Vector Machine (SVM) Model
- Random Forest Model

### Logistic Regression Model
**Logistic Regression Accuracy:** 0.9364535001008675

                            precision    recall  f1-score   support
               Hate Speech       0.95      0.98      0.96      4124
             None Detected       0.88      0.72      0.79       833
                  accuracy                           0.94      4957
                  
                 macro avg       0.91      0.85      0.88      4957
              weighted avg       0.93      0.94      0.93      4957

 ***Confusion Matrix:***
 
 <img width="529" height="414" alt="image" src="https://github.com/user-attachments/assets/546dd96e-c712-49ba-88dc-c723a5f5fae9" />

### Vector Machine (SVM) Model
**SVM Accuracy:** 0.9451281016743999

                              precision    recall  f1-score   support
                 Hate Speech       0.96      0.98      0.97      4124
               None Detected       0.87      0.80      0.83       833
               
                     accuracy                           0.95      4957
                    macro avg       0.91      0.89      0.90      4957
                 weighted avg       0.94      0.95      0.94      4957

 ***Confusion Matrix:***
 
 <img width="529" height="416" alt="image" src="https://github.com/user-attachments/assets/56d83e04-a386-4b5f-8229-b01b66d0a200" />

### Random Forest Model
**Random Forest Accuracy:** 0.9402864635868469

                              precision    recall  f1-score   support
                 Hate Speech       0.96      0.97      0.96      4124
               None Detected       0.84      0.80      0.82       833

                    accuracy                           0.94      4957
                   macro avg       0.90      0.88      0.89      4957
                weighted avg       0.94      0.94      0.94      4957

 ***Confusion Matrix:***
 
 <img width="529" height="413" alt="image" src="https://github.com/user-attachments/assets/1d9ccfa7-d087-485f-9c4d-a1b8eb0b5e4a" />

## Model Comaprison
<img width="785" height="392" alt="image" src="https://github.com/user-attachments/assets/a5600894-e4e1-41e6-aaff-6b74f1210abe" />

<img width="717" height="465" alt="image" src="https://github.com/user-attachments/assets/2ab34b9c-fe4c-46f0-9f6c-65a3db6957da" />

## Conclusion
***It appears clear that Vector Machine (SVM) Model comes out to be the most accurate. Therefore we use it for building our Hate Detection Software.***

## Test it yourself!
***Visit:***
**https://hate-speech-booo.vercel.app/**
