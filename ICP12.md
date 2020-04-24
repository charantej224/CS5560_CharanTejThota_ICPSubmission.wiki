# Recurrant Neural Network (Under sampling & Over Sampling)
## Introduction
_**Recurrent Neural Network**_
<br/>
<br/>
The idea behind RNNs is to make use of sequential information. In a traditional neural network we assume that all inputs (and outputs) are independent of each other. But for many tasks that’s a very bad idea. If you want to predict the next word in a sentence you better know which words came before it. RNNs are called recurrent because they perform the same task for every element of a sequence, with the output being depended on the previous computations. Another way to think about RNNs is that they have a “memory” which captures information about what has been calculated so far. In theory RNNs can make use of information in arbitrarily long sequences, but in practice they are limited to looking back only a few steps.
<br/><br/>
_**Random OverSampling**_
<br/><br/>
Random oversampling involves randomly duplicating examples from the minority class and adding them to the training dataset.

Examples from the training dataset are selected randomly with replacement. This means that examples from the minority class can be chosen and added to the new “more balanced” training dataset multiple times; they are selected from the original training dataset, added to the new training dataset, and then returned or “replaced” in the original dataset, allowing them to be selected again.
<br/><br/>
_**Random UnderSampling**_
<br/>
<br/>
Random undersampling involves randomly selecting examples from the majority class to delete from the training dataset.

This has the effect of reducing the number of examples in the majority class in the transformed version of the training dataset. This process can be repeated until the desired class distribution is achieved, such as an equal number of examples for each class.
<br/>

## Challenges
a) The data in spam.csv file has a class imbalance issue. Usually there are various techniques to handle class imbalance in the data, but the two widely used one are:<br/>
a.Random Oversampling: Randomly duplicate examples in the minority class.<br/>
b.Random Undersampling: Randomly delete examples in the majority class.<br/>

b) ICP Tasks:<br/>
Solve the data imbalance issue with either random Undersampling or random oversampling.<br/>
Report on new class ratio<br/>
Compare the model performance on this modifieddata.<br/>

## Code 
**Over Sampling** <br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP12/over_sampling_code.png)
<br/>
**Under Samplimg**<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP12/under_Sampling_code.png)
<br/>
## Results
<br/>**Before Samping**:<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP12/before.png)
<br/>**Random Over Sampling**:<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP12/over_sampling.png)
<br/>**Random Under Sampling**:<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP12/under_sampling.png)
## Observations
_**Over-Sampling**_<br/>
Loss: 0.019
Accuracy: 0.995 <br/>
9650
v1     v2 <br/>
ham   4825<br/>
spam  4825<br/>

Deep Learning Techniques usually work well with large amounts of data. the model accuracy arrived has been a result of increase in the number of data fed to the model to train. Hence the performance was really good. Because of this very nature, in the 7th Epoch (due to early stopping) the model has ceased to run another 3 epochs. 

_**Under-Sampling**_<br/>
Test set
Loss: 0.113
Accuracy: 0.967

v1     v2 <br/>
ham   1494<br/>
spam  747<br/>

the technique itself implies to cutting down of data, hence the overall data fed to the model has been reduced. which I think is the reason where network hasn't reached it best level.  
## References
http://www.wildml.com/2015/09/recurrent-neural-networks-tutorial-part-1-introduction-to-rnns/


