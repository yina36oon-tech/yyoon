# Question 1
## A model shows 95% accuracy on a fraud-detection dataset where only 2% of transactions are fraudulent. Is this a good model? How would you evaluate and improve it?

#### It is not necessarily a good model 
It achieves such high accuracy by detecting only 2% of the dataset as fraudulent. The model "correctly" classifying 98% of the legitimate transactions does not tell us much about its general performance on detecting fraudulent transactions. Over and above that, the model will incorrectly predict 5% of the legitimate transactions as fraudulent. For the dataset in which 98% is legitimate transactions, 5% inaccuracy creates a huge number of incorrect predictions. This means the actual amount of fraud would be very small compared to what the model predicted it to be.

#### Confusion Matrix to evaluate the model
A Confusion Matrix breaks down the model's predictions into: True Positive (correctly detecting fraud), False Positive (falsely labeling a legitimate transaction as fraud), True Negative (correctly labeling legitimate transaction), and False Negative (failing to detect fraud). The metrics to consider are precision, recall, and F1 score. A metrics here to look out for are precision, then recall. When there is a large number of false positive, friction is very likely due to users with authorized transactions are flagged fraudulent. Hence, the objective of precision is to minimize false positive to measure how much of the predicted fraud are actual fraud. Just as much as frictions are costly to the business, undetected fraudulent transactions are detrimental to its finance. Prioritizing recall expects minimal financial loss of the business which is essentially focusing on minimizing the number of false negative. Comparing the damage and cost of both is necessary to handle the issue, and this comparison can be effectively done by a confusion matrix and evaluating the metrics; precision and recall.

####

