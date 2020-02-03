**Name : Charan Tej Thota**  
**Class ID : 14**  

### ICP 2 Modules:
**1. Parts of speech Tagging**  
 POS tagging is the process of marking up a word in a text (corpus) as corresponding to a particular part of speech,[1] based on both its definition and its context—i.e., its relationship with adjacent and related words in a phrase, sentence, or paragraph  
**2. Name Entity recognizer**  
Named entity recognition (NER)is probably the first step towards information extraction that seeks to locate and classify named entities in text into pre-defined categories such as the names of persons, organizations, locations, expressions of times, quantities, monetary values, percentages  
**3. Co-reference resolution**   
Coreference resolution is the task of finding all expressions that refer to the same entity in a text. It is an important step for a lot of higher level NLP tasks that involve natural language understanding such as document summarization, question answering, and information extraction.  

### Installations Required:  
* stanford corenlp module  
* spacy module.  

### Challenges  
_**1.Generate the following NLP tasks for the following sentence manually**_  
<br/>
**Input:**  
a.The dog saw John in the park  
b.The little bear saw the fine fat trout in the rocky brook  
<br/>
**NLP Tasks:**  
a.Part-of-speech(POS) tagger  
b.Named entity recognizer (NER)  
c.Co-reference resolution system  
<br/>
**Source Code:**<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_11.png)
<br/>
**Results:**<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_12.png)
<br/>

_**2. Create an NLP project for the following tasks using CoreNLPInput:**_  
<br/>
**Input:**  
Choose Dataset from the web (a text file)  
<br/>
**NLP Tasks:**  
a.Part-of-speech (POS) tagger  
b.Named entity recognizer (NER)  
c.Co-reference resolution system  
d.Sentiment Analysis  
<br/>
**Source Code:**  
a.Part-of-speech (POS) tagger  
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_2011.png)
<br/>
b.Named entity recognizer (NER) 
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_2012.png)
<br/>
 c.Co-reference resolution system  
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_2014.png)
<br/>
d.Sentiment Analysis  
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_2013.png)
<br/>
**Results:**  
Part of speech Tagging<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_2006.png)
<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_2007.png)
<br/>
Name entity Recognition<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_2008.png)
<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_2009.png)
<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_2010.png)
<br/>
CoReference Resolution<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/CoReference.png)
Sentiment Analysis
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP2/ICP2_2005.png)
<br/>
### Limitations Observed:<br/>  
* Computing has been issue for running corenlp. <br/>
* Java Heap Space issues has been persistant. (even after increasing the size of heap memory)<br/>
* Java Garbage overhead is exceeding despite of increasing heap memory. <br/>


