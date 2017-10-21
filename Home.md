Welcome to the Gellish wiki!

This Gellish Wiki is intended for software developers.
A User Manual is (being) developed at [the Gellish website wiki](http://www.gellish.net/index.php/dokuwiki.html)
# Formal Language as a basis  
All source code for the project shall be developed in Python-3 and shall use as its basis the definition of Formal English or Formal Dutch (Formeel Nederlands) or any other variant of the family of Gellish Formal Languages.  
The semantics of Formal English is defined in the Taxonomic Dictionary-Ontology, for English, and the 'Taxonomisch Woordenboek-Ontologie' for 'Formeel Nederlands' (Formal Dutch). 
The syntax of the language (the Gellish Expression Format) is defined in the document [Gellish Syntax](http://www.gellish.net/index.php/downloads/file/1-formal-english-syntax-and-contextual-facts.html). Thus the formal Taxonomic Dictionary-Ontology and the Gellish Syntax are the basis of all code. Models that are expressed in one formal language are machine translatable into any other defined language of the family. Translations for creating other formal languages of the family are invited.
Proposals for enhancement of the language definitions are welcome.  

Applications should start with importing a Taxonomic Dictionary-Ontology to enable interpreting or creating message files (collections of expressions) and queries in the formal language.
For example: The Communicator module starts with importing the following test files that are a subset of the Taxonomic Dictionary-Ontology of Formal English:  
- the basic ontology (core), which defines the possible kinds of relations,  
- units of measure and currencies, which defines units such as mm, inch, $, EUR, etc.,  
- definitions of concepts and their taxonomy, such as the dictionary data about roads.   

Then the language definition is available for importing, verifying and interpreting knowledge models, requirements models and product models, such as:  
- knowledge models about roads
- the test model about a particular road network.  

The example files are available for development and testing purposes, whereas they illustrate the Gellish Expression Format that is documented in the document 'Gellish Syntax and Contextual Facts'.