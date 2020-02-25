## Introduction
**_Word2Vec_**<br/><br/>
Word2vec is a group of related models that are used to produce word embeddings. These models are shallow, two-layer neural networks that are trained to reconstruct linguistic contexts of words. Word2vec takes as its input a large corpus of text and produces a vector space, typically of several hundred dimensions, with each unique word in the corpus being assigned a corresponding vector in the space. Word vectors are positioned in the vector space such that words that share common contexts in the corpus are located close to one another in the space.
Word2vec was created and published in 2013 by a team of researchers led by Tomas Mikolov at Google and patented.The algorithm has been subsequently analysed and explained by other researchers. Embedding vectors created using the Word2vec algorithm have many advantages compared to earlier algorithms such as latent semantic analysis.
<br/><br/>
**_TF-IDF_**<br/><br/>
Tf-idf stands for term frequency-inverse document frequency, and the tf-idf weight is a weight often used in information retrieval and text mining. This weight is a statistical measure used to evaluate how important a word is to a document in a collection or corpus. The importance increases proportionally to the number of times a word appears in the document but is offset by the frequency of the word in the corpus. Variations of the tf-idf weighting scheme are often used by search engines as a central tool in scoring and ranking a document's relevance given a user query.

One of the simplest ranking functions is computed by summing the tf-idf for each query term; many more sophisticated ranking functions are variants of this simple model.

Tf-idf can be successfully used for stop-words filtering in various subject fields including text summarization and classification.
<br/>

## Challenges
**Generate the output (changesor transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.**<br/><br/>
_**Input**_<br/>
5 Abstracts saved in separate filesTasks:<br/><br/>
***
Question 1 : <br/>
Generate the output (changesor transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.
***
_**a.Find out the top TF-IDF words for the above input.**_<br/>
_**Logic**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q1/Screenshot%20from%202020-02-25%2012-48-10.png)<br/>
_**Result**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q1/Screenshot%20from%202020-02-25%2012-48-23.png)<br/>
_**b.Find out the top TF-IDF words for the lemmatized input**_<br/>
_**Logic**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q1/Screenshot%20from%202020-02-25%2012-48-42.png)<br/>
_**Result**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q1/Screenshot%20from%202020-02-25%2012-48-57.png)<br/>
_**c.Find out the top TF-IDF words for the n-gram based input**_<br/>
_**Logic**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q1/Screenshot%20from%202020-02-25%2012-49-12.png)<br/>
_**Result**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q1/Screenshot%20from%202020-02-25%2012-49-22.png)<br/>
***
Question 2 : <br/>
Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words
***

_**a.Try without NLP**_<br/>
_**Logic**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q2/Screenshot%20from%202020-02-25%2012-51-02.png)<br/>
_**Result**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q2/Screenshot%20from%202020-02-25%2012-51-15.png)<br/>
_**b.Find out the top TF-IDF words for the lemmatized input**_<br/>
_**Logic**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q2/Screenshot%20from%202020-02-25%2012-51-24.png)<br/>
_**Result**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q2/Screenshot%20from%202020-02-25%2012-51-32.png)<br/>
_**c.Find out the top TF-IDF words for the n-gram based input**_<br/>
_**Logic**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q2/Screenshot%20from%202020-02-25%2012-51-43.png)<br/>
_**Result**_<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP5/Q2/Screenshot%20from%202020-02-25%2012-51-53.png)<br/>

## Limitations<br/>
1. TF-IDF <br/>
It computes document similarity directly in the word-count space, which may be slow for large vocabularies. – It assumes that the counts of different words provide independent evidence of similarity. – It makes no use of semantic similarities between words.

2. Word2Vec <br/>
Inability to handle unknown or OOV words.No shared representations at sub-word levels.Cannot be used to initialize state-of-the-art architectures

## References<br/>
1. https://blog.aylien.com/word-embeddings-and-their-challenges/
2. https://www.cs.toronto.edu/~hinton/csc2515/notes/retrieval.pdf
