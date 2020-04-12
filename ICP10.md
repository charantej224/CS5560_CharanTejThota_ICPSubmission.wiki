# Sentiment Analysis
## Introduction
It is a classification technique based on Bayes’ Theorem with an assumption of independence among predictors. In simple terms, a Naive Bayes classifier assumes that the presence of a particular feature in a class is unrelated to the presence of any other feature.

For example, a fruit may be considered to be an apple if it is red, round, and about 3 inches in diameter. Even if these features depend on each other or upon the existence of the other features, all of these properties independently contribute to the probability that this fruit is an apple and that is why it is known as ‘Naive’.

Naive Bayes model is easy to build and particularly useful for very large data sets. Along with simplicity, Naive Bayes is known to outperform even highly sophisticated classification methods.
</br>
## Challenges
***
**_1)Use the source code and change the train/test ratio and compare your findings with original train/test split (80/20). Explain why you are observing these changes (if any)._**   
  
**_2)Also change the validation reviews and run the model again. Report any changes you observe and explain your results_**
***
## Code & Results
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-46-38.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-46-47.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-47-00.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-47-07.png)
***
  **Result and Prediction for Data with Split as Train - 80% Test - 20% (with Changed Input Feeds)**  
***
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-49-53.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-50-10.png)
***
  **Result and Prediction for Data with Split as Train - 70% Test - 30% (with Changed Input Feeds)**  
***
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-50-31.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-50-48.png)
***
  **Result and Prediction for Data with Split as  Train - 60% Test - 40% (with Changed Input Feeds)**  
***
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-52-15.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-52-25.png)
***
  **Result and Prediction for Data with Split as  Train - 50% Test - 50% (with Changed Input Feeds)**  
***
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-52-42.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2018-52-51.png)
## Comparison
### Observations from Figure 1:
1. Validation Accuracy has decreased from case 1 to case 2, when training data is decreased but validation data is increased. However, from Case 2 to Case 3 and 4, it has shown significant growth of validation accuracy. Which means, there are some texts which are being consistently wrongly predicted by with the increase of amount of data for validation, the one predicted wrong might have a very good chance of still being predicted wrong as there is no significant learning with multiple steps like Deep learning techniques. </br>
2. With data for training decrease, classifier started to perform well which means this type of technique for the shallow learning technique is not really suitable for huge amounts of data (as opposed to its supposed to be behavior from reference mentioned below)

![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2019-28-49.png)
</br>
### Observations from Figure 2:
1. Negative reviews are never really confident prediction for both basic and more complicated sentences.</br>
2. My customized sentence ""this is a really bad movie, but the climax made it more than worth watching, its simply brilliant." is supposed to be positive review, but its has consistently reviewed as negative by classifier with different combinations. This means, if a sentence has both positive and negative the context of the whole sentence is not considered by this classifier.</br>
3. Its identified there is no actual learning from feedback as this belongs to shallow learning techniques. Which is down side of this classifier.</br>

![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2019-28-39.png)

![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP10/Screenshot%20from%202020-04-11%2019-55-04.png)
## References
1.https://www.analyticsvidhya.com/blog/2017/09/naive-bayes-explained/