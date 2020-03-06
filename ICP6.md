
## Introduction

In natural language processing, the latent Dirichlet allocation (LDA) is a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar. For example, if observations are words collected into documents, it posits that each document is a mixture of a small number of topics and that each word's presence is attributable to one of the document's topics. LDA is an example of a topic model and belongs to the machine learning toolbox and in wider sense to the artificial intelligence toolbox. <br/>

## Challenges

***
**_1) Find an open source text data and run the source code on this new data with different number of topics and words and show your pyLDAvis visualization._**
***
<br/>_**Input DataSet**_<br/>
[Medical Data Review](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/ICP6/ICP/Sheet_1.csv)<br/>
<br/>_**Logic**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-30-15.png)  
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-30-24.png)  
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-30-33.png)  
<br/>_**Output**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-32-23.png)  
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-34-03.png)  
***
**_2) Write down the differences/similarities you observed while running the model on different number of topics and words._**
***
_**Observations**_
* **Increase in Length of words**
<br/>
With increase in the length of words per each topics, its observed that the overlapping of the topics have been observed. The reason for it is potentially the corpus only have fixed number of words, so when the words are increased in the topics, it appears the same words can be having some level probability to fall under a certain topic. which means same words can be overlapped between topics but ofcourse which would be holding different level of probability. 
<br/>
* **Increase in Topics**
<br/>
With increase in the topics, in two combinations i.e. length of words increasing or decreasing, I could see with words increasing there is an overlap which can be the reason as state above. But when words are having less topics, then I think only the words with highest probability fall into a topic, which would have segregated with each topics and doesn't seem to have much of overlap.

Below are the various combinations experiment to arrive at above conclusions.
<br/>
**Length of words = 4**
**Number of Topics = 6**
<br/>
**Length of words = 4**
**Number of Topics = 5**
<br/>
**Length of words = 6**
**Number of Topics = 5**
<br/>
**Length of words = 6**
**Number of Topics = 6**
<br/>
**Length of words = 6**
**Number of Topics = 7**
<br/>
**Length of words = 6**
**Number of Topics = 12**
<br/>
**Length of words = 1**
**Number of Topics = 6**

_**Variations**_
<br/>
**Length of words = 4**
**Number of Topics = 6**
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-36-01.png)
<br/>
**Length of words = 4**
**Number of Topics = 5**
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-36-38.png)
<br/>
**Length of words = 6**
**Number of Topics = 5**
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-37-08.png)
<br/>
**Length of words = 6**
**Number of Topics = 6**
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-37-31.png)
<br/>
**Length of words = 6**
**Number of Topics = 7**
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-37-50.png)
<br/>
**Length of words = 6**
**Number of Topics = 12**
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-38-45.png)
<br/>
**Length of words = 1**
**Number of Topics = 6**
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP6/Screenshot%20from%202020-03-05%2020-39-37.png)
<br/>
## Conclusion
<br/>
Probabilistic models such as LDA exploit statistical inference to discover latent patterns of data. In short, they infer model parameters from observations. For instance, there is a black box containing many balls with different colors. You draw some balls out from the box and then infer the distributions of colors of the balls. That is a typical process of statistical inference. The accuracy of statistical inference depends on the number of your observations.

Now consider the problem of LDA over short texts. LDA models a document as a mixture of topics, and then each word is drawn from one of its topic. You can imagine a black box contains tons of words generated from such a model. Now you have seen a short document with only a few of words. The observations is obvious too few to infer the parameters. It is the data sparsity problem we mentioned.