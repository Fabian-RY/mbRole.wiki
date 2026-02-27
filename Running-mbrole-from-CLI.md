In order to run mbrole from CLI, check the Dependencies and installation section to check the requirements for its use

# Introduction

The general approach with this implementation of mbrole converts a mysql powered website into a sqlite3 powered program. Therefore, the main flow is kept: providing a file of compounds, providing a background file, and comparing them with the data stored in the DB.

Therefore, to run mbrole-cli, an input file containing metabolites and a DB with all the annotations are needed.

# Command-line arguments

Mbrole features many arguments to run the project: some of them mandatory, and some of them affects the output generated. This is a general list of the most common arguments used. Mandatory arguments are noted as such.

* Arguments related to the input 
--input,-i (mandatory) -> Path to a file containing a set of compounds to make a functional enrichment test. One compound per line
--db_file (mandatory) -> Path to a sqlite3 db containing the annotation (more on the structure of the table later)
--output, -o -> Path were to store the table with the results. If not provided, it will be printed to standard output
--database, -db -> Filter the categories from the data to just one original database (E.g, CHEBI, KEGG...) (more on the table later)
--loglevel, -l -> Minimal log level to report. info By default. Possible values are: debug, info, warning, error, critical
--logfile, -lf -> Path to a file where the log is stored (Overwrites the file).
--table, -t -> Table in the DB where the annotations are stored
--all, -all -> Reports all categories, not only those statistically significant
--pval, -pv -> Specifies maximum value to consider an annotation significant. Default 0.05. Using --all overrides this value

# Output

Main output is a table with all the annotations statistically enriched (or all, if --all was used), and has 6 columns
* Annotation name
* Number of compounds, from the input set, in the annotation
* Number of total compounds in the annotation
* P-value
* FDR