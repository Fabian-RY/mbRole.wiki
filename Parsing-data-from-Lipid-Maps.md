Lipid Maps is a database focused on triglicedids and other types of lipids. It offers a structure file (.sdf), which is defined by the molecular structure of the entry, with additional information regarding different fields that are related to that entry.

## Downloading the data

Data from Lipid Maps can be downloaded from [their website](https://lipidmaps.org/databases/lmsd/download). They offer different files in different formats that contains different information. To get the maximum amount of categories per entry, the Verbose structure is recommended, as contain all posible categories. RDF file can be an alternative as it also contains the data we are interested in.

## Parsing the data

An sdf file consists on molecules separated by $$$$, each of witch contains section headers and section data:
- Section headers are indicated with >, and we keep the same section until the next Section Header
- Section data: the lines after a Section header belong to the last header, until an new header is reached

SDF can be parsed using specialized libraries: Openbabel being one of them. However, file structure is simple enough for our goal (getting the different annotations and categories a molecule belongs to, and this can be achieved without any hard dependencies, by parsing the desired sections line by line.

The image present an example of the annotation part of the file (from line 96 onwards): it contains fields for the ID, different metadata and categories. Before that, it is the structure of the molecule (lines 88 to 96)

<img width="703" height="574" alt="image" src="https://github.com/user-attachments/assets/6eca1817-024f-432a-993c-b71c921758a9" />

