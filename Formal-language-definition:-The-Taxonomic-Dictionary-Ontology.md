The Taxonomic Dictionary-Ontology ('the dictionary' for short) defines the Formal English concepts, vocabulary and possible expressions. It is documented in a number of tables conform the Gellish Expression Format. A representative subset of the dictionary is available for development and testing purposes as TSV (Tab separated variables) files in this project. The full dictionary can be licensed via [the Gellish website](www.gellish.net).  
## Sections of the dictionary
The dictionary is subdivided in a number of sections in a hierarchical way. The top of the subtype-supertype hierarchy is called the basic ontology. All other concepts are subtypes of the concepts in this basic ontology. The basic ontology defines the standard kinds of relations, of which the phrases that represent binary relations can be used to make expressions. The basic ontology also defines for each kind of binary relation which two kinds of roles are required and for each kind of role which kind of role player can play a role of that kind in relations of the defined kinds.
All three kinds of concepts, kinds of relations, roles and role players, are arranged in a taxonomic hierarchy, which means that each concept has an explicit subtype-supertype relation with at least one supertype concept of which it is a specialization.  
A collection of expressions that together specify what is by definition the case for a concept is called a 'definition model' for that concept.  
Sections of the dictionary are for example:  
- The basic ontology   
- Buildings, civil and furniture  
- Mechanical, electrical and control equipment and their components  
- Geographic objects and countries
- Aspects, such as characteristics, properties and qualities  
- Qualitative and quantitative aspects (standardized possible aspect values)  
- Substances, such as fluids, solids, materials of construction   
- Organizations, persons, biologic objects  
- Occurrences, such as activities, processes and events
- Information and documents, graphics and shapes  
- Units of measure and currencies  
- etc.  

An important section covers 'product type models' that specifies what is the case for product types, such as for catalogue items. Manufacturers and suppliers are invited to express the specifications of their product types as expressions in the system independent formal language.  

The language definition is intended to be used to verify the semantic correctness of the expressions in the ontology as well as the correctness of knowledge models, requirements models and product models as are described below.
## Knowledge and requirements library
In addition to the dictionary, which specifies what is by definition the case for the concepts, there is a knowledge library that can be licensed. It contains specifications of possibilities, thus it specifies what CAN BE the case for the concepts about which knowledge is collected.
NOTE: knowledge models may only use concepts that are defined in the dictionary (or are added in a proper way).  
Such knowledge models can be easily converted into a specification of requirement models that specify what SHALL BE the case in the context of a particular party or in the context of an applicable standard.  
## Product and process models
Models of individual products, called 'product models' an d/or 'process models' are models in which the expressions use kinds of relations that specify what is actually the case for the individual things and occurrences and their aspects.
Those individual things and aspects do not belong to the language defining dictionary, but they are added on an ad-hoc basis when those things and aspects are explicitly classified by kinds that are already defined in the dictionary. The names of such new individual things are freely chosen by the users of the formal language, whereas the software should allocate unique identifiers according to the conventions of the language.  
   
NOTE: contrary to conventional databases, the individual product models are not 'instances' of models on a conceptual level. That does not exclude that it is possible to define requirements and constraints on a conceptual level in the form of requirements models. In the latter case software can be constructed to verify whether product models satisfy such requirements.