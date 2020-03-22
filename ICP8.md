## Introduction
In computer science and information science, an ontology encompasses a representation, formal naming and definition of the categories, properties and relations between the concepts, data and entities that substantiate one, many or all domains of discourse. More simply, an ontology is a way of showing the properties of a subject area and how they are related, by defining a set of concepts and categories that represent the subject.

Every academic discipline or field creates ontologies to limit complexity and organize data into information and knowledge. New ontologies improve problem solving within that domain. Translating research papers within every field is a problem made easier when experts from different countries maintain a controlled vocabulary of jargon between each of their languages.

Since Google started an initiative called Knowledge Graph in 2012, a substantial amount of research has used the phrase knowledge graph as a generalized term. Although there is no clear definition for the term knowledge graph, it is sometimes used as synonym for ontology.One common interpretation is that a knowledge graph represents a collection of interlinked descriptions of entities – real-world objects, events, situations or abstract concepts.Unlike ontologies, knowledge graphs, such as Google's Knowledge Graph, often contain large volumes of factual information with less formal semantics. In some contexts, the term knowledge graph is used to refer to any knowledge base that is represented as a graph.
</br>
## Challenges
***
Perform the following Steps:
1) Take Two or more Abstracts
2) Perform OpenIE(triplet extraction)on the Abstracts by using python and have 
* Triplets ready for ontology <S,P,O>
3) Create the ontologies from the triplet using Protégé tooland:
* List the unique Predicates <P>
* List the unique Subjects <S> 
* List the unique Objects <O> 
4) Display your ontologiesusing VOWL (http://www.visualdataweb.de/webvowl/)
***
## Solution
### Abstracts considered
```
Sachin Ramesh Tendulkar was born 24 April 1973 is an Indian former international cricketer and a former captain of the Indian national team.
He is widely regarded as one of the greatest batsmen in the history of cricket. He is the highest run scorer of all time in International cricket.
```
```
Tendulkar took up cricket at the age of eleven, made his Test debut on 15 November 1989 against Pakistan in Karachi at the age of sixteen, and went on to represent Mumbai domestically and India internationally for close to twenty-four years.
He is the only player to have scored one hundred international centuries, the first batsman to score a double century in a One Day International (ODI), the holder of the record for the most runs in both Test and ODI, and the only player to complete more than 30,000 runs in international cricket.
```
### Triplets extracted from CoreNLP and SPACY Library
***
**CoreNLP**
***
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP8/Screenshot%20from%202020-03-21%2020-04-01.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP8/Screenshot%20from%202020-03-21%2020-03-13.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP8/Screenshot%20from%202020-03-21%2020-03-23.png)
***
**Triplets Using Spacy**
***
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP8/Screenshot%20from%202020-03-21%2020-04-24.png)
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP8/Screenshot%20from%202020-03-21%2020-04-29.png)

***
**Visualization of the ontology Generated**
***
![](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/Documentation/ICP8/Screenshot%20from%202020-03-21%2022-02-56.png)

[OWL FILE](https://github.com/charantej224/CS5560_CharanTejThota_ICPSubmission/blob/master/ICP8/ICP8.owl)

## Conclusions
1. The performance of the library and API differs hugely in triplet extraction. I have considered the usage of the CORENLP  as its deemed to perform well. 
2. The ontology righly generated depicts the use of questions to get answers based on the text.

## References
1. http://protege-project.136.n4.nabble.com/Inserting-Constructed-Triplets-back-into-Source-Ontology-td4669597.html
2. https://nlp.stanford.edu/software/openie.html
