
# Title: Document Classification and Clustering

**Course Project:** EE527 – Machine Learning

This project focuses on **classifying text documents** into multiple categories and exploring **document clustering** to identify patterns and similarities among the documents. The dataset consists of 2,225 text documents spanning five categories: **politics, sports, technology, entertainment, and business**.

---

## Dataset

The dataset used for this project is available on Kaggle:
[Text Document Classification Dataset](https://www.kaggle.com/datasets/sunilthite/text-document-classification-dataset)

* **Number of documents:** 2,225
* **Categories:** 5 (politics, sports, technology, entertainment, business)

---

## Exploratory Data Analysis (EDA)

* Checked distribution of documents across categories.
* Analyzed common words, document lengths, and term frequencies.
* Visualized word clouds and frequency histograms to understand text patterns.

---

## Models and Results

Several machine learning models were applied to classify the documents. The **test accuracies** are summarized below:

| Model                                 | Test Accuracy |
| ------------------------------------- | ------------- |
| K-Nearest Neighbors (KNN, k=7)        | 0.9416        |
| Naive Bayes Classifier                | 0.7411        |
| Random Forest                         | 0.9573        |
| Random Forest (Hyperparameter Tuning) | 0.9573        |
| Logistic Regression                   | 0.9618        |

**Observations:**

* Logistic Regression achieved the **highest accuracy** (0.9618) on the test set.
* KNN also performed well with k=7.
* Naive Bayes had relatively lower performance, likely due to overlapping word distributions across categories.
* Hyperparameter tuning improved stability for Random Forest but did not significantly increase accuracy.

---

## Clustering

* Explored **unsupervised clustering** to identify document groups without labels.
* Used TF-IDF vectorization to represent documents numerically.
* Applied clustering algorithms (e.g., K-Means) to find patterns and similarities among documents.
* Clusters generally aligned well with categories, showing that documents in the same category share similar word distributions.

---

## Train/Test Accuracy Comparision
![Model Comparison](images/models_f1_test_accuracy.png)

## Conclusion

This project demonstrates the effectiveness of classical machine learning algorithms for **multi-class text classification**. Logistic Regression and Random Forest models performed best in terms of accuracy. Additionally, document clustering highlighted inherent patterns in the text data that can be leveraged for exploratory analysis or unsupervised learning tasks.

