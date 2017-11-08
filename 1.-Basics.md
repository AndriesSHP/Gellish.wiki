## Welcome to the Gellish wiki!

This Gellish Wiki is intended for software developers.
A User Manual for the application is (being) developed at [the Gellish website wiki](http://www.gellish.net/index.php/dokuwiki.html)
### Purpose of the software
The Gellish Communicator software has various intended purposes, roles and possible applications.
* Demonstrator of capabilities of applying Gellish formalized languages for universal data exchange and data integration.
* Being an intelligent multi-lingual taxonomic dictionary and model server.
* Demonstrator of application of logic reasoning in Gellish.
* Demonstrator of re-usability of Gellish enabled software.
* Being a reference implementation of the Gellish family of formalized languages.
* Being a source of software, such as universal database definitions, Gellish import and export tools, mappers for conversion to and from other data structures, generic user interfaces.

# Formal Languages as a basis  
All source code for the project shall use as its basis the definition of the Gellish family of formalized languages, including Formal English or Formal Dutch (Formeel Nederlands) or any other variant of the family of Gellish Formal Languages.
The source code shall be developed in Python3.
### Semantics
The semantics of the formalized languages is defined in the multi-lingual Taxonomic Dictionary-Ontology, that includes English, Dutch (the 'Taxonomisch Woordenboek-Ontologie' for 'Formeel Nederlands') and partial dictionaries of various other languages. Defined concepts are identified by language independent unique identifiers and can be denoted by multiple terms (names, abbreviations, synonyms and translation) in various languages and language communities.
### Syntax  
The syntax of the family of formal languages (the Gellish Expression Format) is defined in the document [Gellish Syntax](http://www.gellish.net/index.php/downloads/file/1-formal-english-syntax-and-contextual-facts.html).
### Taxonomic Dictionary-Ontology
The Taxonomic Dictionary-Ontology and the Gellish Syntax specification are therefore the basis of the software of this project. This implies that input and output of the software, whether being models of products or processes or knowledge about them, shall be expressed in any language of the Gellish family of the formal languages or shall be converted to or from such expressions (by 'mapper' software). All expressions in the any of the formal languages share the same unique identifiers of concepts and use a common core taxonomy and ontology. This makes that models form networks of relations between language independent concepts, whereas the concepts may be denoted by multiple terms and synonyms in various languages. This enables that models that are expressed in a formal language are essentially language independent and machine translatable into any other defined language of the family. Users of Gellish are invited to translate names of concepts in other formal languages of the family.
Proposals for enhancement of the language definitions are welcome.  
## Application software
Applications should start with importing the Taxonomic Dictionary-Ontology (at least its base section) to enable interpreting or creating messages (collections of expressions) and queries in the formal language.
### The Gellish Communicator application
The Gellish Communicator program starts executing the Communicator.py module. That module first imports the following data files that are a subset of the Taxonomic Dictionary-Ontology of Formal English:  
- the base ontology (core), which defines the possible kinds of relations,  
- units of measure and currencies, which defines units such as mm, inch, $, EUR, etc.,  
- definitions of concepts and their taxonomy, such as the dictionary data about roads.   

From these files, the software builds a object oriented database as a network of concepts, accompanied by a multi-lingual dictionary of terms in contexts.  
Then the language definition is available for importing, verifying and interpreting knowledge models, requirements models and product models, such as:  
- knowledge models about roads
- the test model about a particular road network.  

The data files are available for development and testing purposes. The data are expressed in Gellish Formal English and thus they illustrate the application of (a subset of) the Gellish Expression Format that is documented in the document 'Gellish Syntax and Contextual Facts' (http://www.gellish.net/index.php/downloads/file/1-formal-english-syntax-and-contextual-facts.html). The data files provide a basis for a variety of applications. For more extensive applications, the full taxonomic dictionary-ontology can be licensed. 