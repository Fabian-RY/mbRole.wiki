CHEBI (CHemichal Entities of Biological Interest) is anopen access database hosted by European Bioinformatics Institute and a Ontology of chemichal entities. Therefore it recopilates a hierarchical set of categories for each metabolite. A script to adapt the database to be used with mbRole is provided in this repository. The process follows the next general rule

## Download the ontology

On [CHEBI's Download page](https://www.ebi.ac.uk/chebi/downloads) There are 3 different ontology files with the relationships of every entity: Full, CORE and LITE, each of which can be accessed in 3 different formats: OWL, OBO and JSON. In order to get the ontology data. Each of this files contains a different amount of information. However, the relationships, which are the elements we are interested on, are available in each of the categories.

The parsing script included in this repository uses de JSON to parse and get the information.

## Exploring the file format

Using the JSON file format as example, as the OWL and OBO will have their own particularities, the ontology file is characterized by:

- Having one root element, a list, under the name "graph"
- Insider this element, there are 4 subcategories: id, meta, nodes and edges.
  - ID contains the OWL original file
  - Meta contains information about versioning, dates and reproducibility
  - Nodes contains information about each element in CHEBI (E.g: CHEBI 12453)
  - Edges contains the relationships between the nodes as a 3-element named tuple ("sub", as the molecule that is part of, "pred", for the type of relationship, and "obj", por the category to which belongs): this relationship can be of different types (E.g: "pred" with a "is_a" means that a molecule B represents a category of which molecule A is part). Relationships are hierarchical, therefore, the categories are part of other categories and the molecules are included in several categories that are related. Some categories are complex and instead, "pred" holds a link to the Obolibrary page to explain it.

**Note**: For detailed examination of the tree, you can use fx, a command-line programm for easy exploration of JSON files.
