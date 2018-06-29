## What is the purpose of OnAGUI ?

OnAGUI is a software to help align vocabularies, thesauri, ontologies. "Aligning" means creating a mapping between the items of the 2 vocabularies. 

## How does OnAGUI work ?

OnAGUI can : 
  - read both vocabularies and display them in trees (one on the left, one the right)
  - run automated algorithms to match vocabulary items based on their label proximity
  - display the proposed alignment in a table in the center, so that we can review, adjust, delete or create more correspondances

## Who created OnAGUI ?

Laurent Mazuel and Jean Charlet at INSERM, in France.

## How do I install OnAGUI ?

To install OnAGUI :
  1. you first need to install [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
  2. download the latest [OnAGUI release](https://github.com/lmazuel/onagui/releases)
  3. unzip it
  4. run either "run.bat" on Windows or "run.sh" on Linux

## What are the included alignment algorithms ?

  - I-Sub distance works best. The algorithm is in [this java class](https://github.com/lmazuel/onagui/blob/master/src/main/java/fr/onagui/alignment/method/I_Sub.java), from [this paper](http://www.dit.unitn.it/~p2p/RelatedWork/Matching/A%20String%20Metric%20For%20Ontology%20Alignment.pdf)
  - Levensthein distance is a classic
  - Exact match on the labels

The algorithms do not take into account upper/lower case or accented characters ("Sémantique" will be matched exactly to "SEMANTIQUE").

## In which languages is OnAGUI available ?

OnAGUI is available in French and English. You can contribute new translations by translating [these message files](https://github.com/lmazuel/onagui/tree/master/src/main/resources).

## Which vocabularies/ontologies can OnAGUI align ?

  - [SKOS](https://www.w3.org/TR/2009/REC-skos-reference-20090818/) thesauri/vocabularies
  - [OWL](https://www.w3.org/TR/owl2-overview/) ontologies
  - arbitrary [RDF](https://www.w3.org/2001/sw/wiki/RDF) with common labelling properties; the supported label properties are :
    - rdfs:label
    - skos:prefLabel
    - dcterms:title
    - dc:title
    - schema:name
    - foaf:name
    - and as alternative label properties :
      - schema:alternateName
      - skos:altLabel
      - foaf:nick
      - dcterms:alternative
    - for more details see the class [RDFModelContainer](https://github.com/lmazuel/onagui/blob/master/src/main/java/fr/onagui/alignment/container/RDFModelContainer.java)

## In which formats can the alignment be exported ?

  - [EDOAL](http://alignapi.gforge.inria.fr/edoal.html) is the most comprehensive model
  - SKOS alignment
  - CSV

## I need help !

File an issue here !
