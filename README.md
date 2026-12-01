Customer Review Sentiment Analyzer



What it does
Samples 3% of the Kaggle training file at random: 108,000 reviews, random_state=42.
Joins each review's title and text, lowercases it and removes HTML tags, links and symbols. The notebook also prints the count of missing values and duplicated reviews.
Splits the   sample 80/20.
Turns the text into BM25 weights over the 50,000 most frequent words.
Holds out part of the training sample reviews for validation 69,120 to fit, 17,280 to check means test and tries eleven values of C .
Fits the final model on all the training reviews with the best C and scores it once on the test set.
Choosing the algorithm
I tuned three models, Logistic Regression, Naive Bayes and a linear SVM, and had to keep one. On the validation set they scored 0.8935, 0.8424 and 0.8951 in that order, which ruled out Naive Bayes.
The other two were too close to call. The 0.0016 difference between them is under the standard error of a single accuracy figure on 17,280 reviews, about 0.0024. The choice followed a rule fixed before the results were known: if two validation scores are less than 0.005 apart, take the model with the smaller gap between training and validation accuracy. That gap is 0.0332 for Logistic Regression and 0.0538 for the SVM, so Logistic Regression won :). 


The best C is 0.001. Training accuracy is 0.9255 and test accuracy is 0.8977, a gap of 0.0278.


Limitations

The models were trained on 3% of the training file.
k1 and b were fixed at common values and not tuned.
BM25 counts words and ignores their order, so negation is often misread.
The data is in English only.




Kaggle (https://kaggle.com/datasets/yacharki/amazon-reviews-for-sa-binary-negative-positive-csv)
🛒 Amazon Reviews for Senti-Analysis Binary -N/P+
Containes train.csv + test.csv + readme.csv
