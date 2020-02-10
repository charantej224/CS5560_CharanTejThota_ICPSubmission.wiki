## Introduction
**_triplet extraction_**<br/><br/>
(subject, predicate, object) triple is the simplest form of a sentence, and can describe a fact about the subject (which can be an entity we are trying to know more about), or the relationship between the subject and the object (which can also be an entity we need to discover). For example, The hotel is located in New York, is a sentence that describes a fact about the subject (The hotel) which is its location, and the predicate (located) describes a relationship between the the hotel and New York (the object). You can view it also as (entity, attribute, value) triple.<br/><br/>
**_Lexical Relations_**<br/><br/>
In its simplest form, a lexicon is the vocabulary of a person, language, or branch of knowledge. It is the catalog of words used often in conjunction with grammar, the set of rules for the use of those words. Items within a lexicon are called lexemes, and groups of lexemes are called lemmas, which are often the unit used for describing the size of a a lexicon. Additionally, a lexicon is divided into two main sections, open and closed categories. An open category is defined by lexemes that are more semantic in nature, like nouns and verbs, whereas a closed category is defined by syntactic lexemes, such as pronouns and determiners


## Challenges
**IE: Triplet ExtractionPerform triplet extraction on input sentences**<br/><br/>
_**Source**_<br/><br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP3/Q1/Screenshot%20from%202020-02-09%2019-34-46.png)
<br/><br/>
_**Results**_<br/>
<br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP3/Q1/Screenshot%20from%202020-02-09%2019-34-56.png)
<br/><br/><br/>
**WordNet Task:Perform following lexical relations:**<br/>
1.Hyponym (a more specific concept)<br/>
2.Hypernym (a more general concept)<br/>
3.Meronym (denotes a part of something)<br/>
4.Holonym (denotes a membership to something)<br/>
5.Entailment (denotes how verbs are involved)<br/><br/>
_**Source**_<br/><br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP3/Q2/Screenshot%20from%202020-02-09%2019-51-12.png)
<br/><br/>
_**Results**_<br/><br/>
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP3/Q2/Screenshot%20from%202020-02-09%2019-51-22.png)
<br/><br/>
## Limitations<br/>
1. Libraries like spacy and textacy has issues generating right set of triplet extraction. However, standford corenlp has picked it at right version.

