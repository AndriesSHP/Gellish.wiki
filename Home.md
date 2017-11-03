## Welcome to the Gellish wiki!

This Gellish Wiki is intended for software developers.
A User Manual for the application is (being) developed at [the Gellish website wiki](http://www.gellish.net/index.php/dokuwiki.html)
### Purpose of the software
The Gellish Communicator software has various purposes:
* Demonstrate capabilities of applying Gellish formalized languages for universal data exchange and data integration.
* Usage as an intelligent multi-lingual dictionary and model server.
* Demonstrate application of logic.
* Demonstrate power of reusable software due to usage of standardized concepts.
* Being a source of software, such as universal database definitions, Gellish import and export tools, mappers for conversion to and from other data structures, generic user interfaces.
* etc.
# Formal Language as a basis  
All source code for the project shall use as its basis the definition of the Gellish family of formalized languages, including Formal English or Formal Dutch (Formeel Nederlands) or any other variant of the family of Gellish Formal Languages.
The source code shall be developed in Python-3.
### Semantics
The semantics of the formalized languages is defined in the multi-lingual Taxonomic Dictionary-Ontology, that includes English, Dutch (the 'Taxonomisch Woordenboek-Ontologie' for 'Formeel Nederlands') and partial dictionaries of various other languages. Defined concepts are identified by language independent unique identifiers and can be denoted by multiple terms (names, abbreviations, synonyms and translation) in various languages and language communities.
### Syntax  
The syntax of the language (the Gellish Expression Format) is defined in the document [Gellish Syntax](http://www.gellish.net/index.php/downloads/file/1-formal-english-syntax-and-contextual-facts.html).
### Taxonomic Dictionary-Ontology
Thus the formal Taxonomic Dictionary-Ontology and the Gellish Syntax are the basis of the software for this project. Models of products and processes that are expressed in formal languages share the same language independent unique identifiers of concepts and use a common core taxonomy and ontology. This makes that models form networks of relations between language independent concepts, whereas the concepts may be denoted by multiple terms and synonyms in various languages. This enables that models that are expressed in a formal language are essentially language independent and machine translatable into any other defined language of the family. Users of Gellish are invited to translate names of concepts in other formal languages of the family.
Proposals for enhancement of the language definitions are welcome.  
## Application software
Applications should start with importing the Taxonomic Dictionary-Ontology (at least its base section) to enable interpreting or creating messages (collections of expressions) and queries in the formal language.
### The Gellish Communicator application
For example: The Gellish Communicator module starts with importing the following data files that are a subset of the Taxonomic Dictionary-Ontology of Formal English:  
- the base ontology (core), which defines the possible kinds of relations,  
- units of measure and currencies, which defines units such as mm, inch, $, EUR, etc.,  
- definitions of concepts and their taxonomy, such as the dictionary data about roads.   

Then the language definition is available for importing, verifying and interpreting knowledge models, requirements models and product models, such as:  
- knowledge models about roads
- the test model about a particular road network.  

The data files are available for development and testing purposes. The data are expressed in Gellish Formal English and thus they illustrate the application of (a subset of) the Gellish Expression Format that is documented in the document 'Gellish Syntax and Contextual Facts'. The data files provide a basis for a variety of applications. For more extensive applications, the full taxonomic dictionary-ontology can be licensed. 