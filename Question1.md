# Question 1
## A model shows 95% accuracy on a fraud-detection dataset where only 2% of transactions are fraudulent. Is this a good model? How would you evaluate and improve it?

#### It is not necessarily a good model 
It achieves such high accuracy by detecting only 2% of the dataset as fraudulent. The model "correctly" classifying 98% of the legitimate transactions does not tell us much about its general performance on detecting fraudulent transactions (Tan, 295). Over and above that, the model will incorrectly predict 5% of the legitimate transactions as fraudulent. For the dataset in which 98% is legitimate transactions, 5% inaccuracy creates a huge number of incorrect predictions. This means the actual amount of fraud would be very small compared to what the model predicted it to be (Verzi).

#### Confusion Matrix to evaluate the model
A Confusion Matrix breaks down the model's predictions into: True Positive (correctly detecting fraud), False Positive (falsely labeling a legitimate transaction as fraud), True Negative (correctly labeling legitimate transaction), and False Negative (failing to detect fraud). The core evaluation metrics to consider are precision, and recall. When there is a large number of false positive, friction is very likely due to users with authorized transactions are flagged fraudulent. Hence, the objective of precision is to minimize false positive to measure how much of the predicted fraud are actual fraud. Just as much as frictions are costly to the business, undetected fraudulent transactions are detrimental to its finance. Prioritizing recall expects minimal financial loss of the business which is essentially focusing on minimizing the number of false negative (Tan, 297). Comparing the damage and cost of both is necessary to handle the issue, and this comparison can be effectively done by a confusion matrix and evaluating the metrics; precision and recall.

#### Cost Matrix and Modification of the Threshold
For a cost-sensitive model, a classification technique that considers cost matrix is appropriate to improve the model. A model built according to a cost matrix will try to reduce the errors by extending its decision boundaries. For example, for a case of utilizing decision tree induction, the cost matrix can help choose the most suitable attribute for splitting the data, converge to a tree with the lowest cost, modify the decision rule at each leaf node (Tan, 303). And based on this technique, the threshold for the decision boundary can be adjusted; if making false negative error costs more, lowering the threshold will expand the boundary toward the negative class which can have positive examples laying within (Tan, 304).


#### References
Tan, P.-N., Steinbach, M., & Kumar, V. (2018). Introduction to data mining. Pearson. 

Understanding model evaluation metrics in fraud detection: Beyond accuracy | by Valeria Verzi | Medium. (n.d.-d). https://medium.com/@valeria.verzi1/understanding-model-evaluation-metrics-in-fraud-detection-beyond-accuracy-52b224ac0418 
