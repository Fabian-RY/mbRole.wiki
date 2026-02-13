ECMDB, YMDB and HMDB are three different metabolite databases, each focused on one different organism: Escherichia coli, Yeast and Human, respectively. They have a lot of similarities, as they use a similar ID approach and the way of extracting information from each is relatively similar.

## ECMDB

ECMDB data can be downloaded from [ecmdb.ca](https://ecmdb.ca/downloads). There are 3 different elements to download. The three categories are:
  
- "All metabolite information" (JSON) - contains the metabolite information, annotations and categories
- "All structures" (SDF)
- "Proteins/Genome secuences" (FASTA)

The file is in JSON format, compressed in zip.

### Exploring the database

The JSON file is a simple structure: A list of elements, each of which holds several attributes in a dict: including the id, the ids in other databases such as KEGG or CAS, pathways it belongs, cellular location to and other supplementary information. While there is much information not related to accomplish mbrole's goals, is a comprehensive source of data for Escherichia coli.

## YMDB

Note: YMDB current json file is not correct, as is missing some colons to separate the elements inside it. It can be fixed with a sed command. YMDB is a one line json file, so brackets without separating colons can be detected and corrected easily 

"sed 's/}{/},{/g' ymdb.json > corrected-ymdb.json"

## Parsing ECMDB and YMDB

ECMDB and YMDB follow the same structure for their respective JSON file, and such, there is one script to parse both of them. As the names of the tags a different, they need to be checked beforehand. 

## HMDB

HMDB provides the data as an XML file, so a different approach is needed.

Note: HMDB database is large enough to need 20+ GB of RAM to load it with Python's ElementTree library. Home computers probably won't handle this well. However, each metabolite has it's own entry in the file, and they are independent, so the file can be split into N different files and parallel process them