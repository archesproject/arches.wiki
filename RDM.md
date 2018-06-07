_**NOTE: June 7, 2018 - This page is no longer maintained, please visit the [RDM section](https://arches.readthedocs.io/en/stable/rdm/) in the official documentation.**_

Ontologies that validate input within graph manager will be stored in the RDM using the following implementation methodology:

Within RDM, top node of “ontologies”
under that, have a “CRM” ontology… there could, in theory, be others, but v4 graph manager UI will only point to the CRM ontology.
Under CRM, classes and properties are organized as follows:

Concept1 = class1… with relation of type “narrower transitive” to Concept2
Concept2 = Property… with relation of type “narrower transitive” to Concept3
Concept3 = class2

Names in various languages and description stored as values related to concepts.