## GENERIC DB

_GENERIC_DB_ is a tabular text-only format for processed organism data. The data is organized as a set of files under the result/generic_db/ folder, described below.

These files may be useful for ad-hoc analysis and troubleshooting of the build process, since its plain text vs the binary formats of the final data files used in by the GeneMANIA application. They are also used as inputs to the programs that compute those final binary products.  However they are intended as an internal intermediate, we reserve the right to change the format, and so it isn't suitable for external dependencies.

Historically, this data populated a SQL database, with each file (apart from the bulk interaction data) represented by a table. The organization of the fields in the text files are reminiscent of this SQL structure, resembling for example foreign keys etc. A SQL database is no longer used however, being replaced with an index built with [apache lucene](http://lucene.apache.org/). 

The files are organized as follows:

~~~
generic_db/
├── ATTRIBUTE_GROUPS.txt
├── ATTRIBUTES
│   └── {I}.txt
├── ATTRIBUTES.txt
├── GENE_DATA.txt
├── GENE_NAMING_SOURCES.txt
├── GENES.txt
├── GO_CATEGORIES
│   ├── {N}.annos.txt
│   ├── {N}_BP.txt
│   ├── {N}_CC.txt
│   └── {N}_MF.txt
├── INTERACTIONS
│   ├── {N}.{J}.txt
├── NETWORK_GROUPS.txt
├── NETWORK_METADATA.txt
├── NETWORKS.txt
├── NETWORK_TAG_ASSOC.txt
├── NODES.txt
├── ONTOLOGIES.txt
├── ONTOLOGY_CATEGORIES.txt
├── ORGANISMS.txt
├── SCHEMA.txt
├── STATISTICS.txt
└── TAGS.txt
~~~


Where _I_ is an attribute group id, _J_ is a network id, and _N_ is an organism id. An essentially arbitrary number of attribute groups, networks, and organisms are allowed represented.

Each indivual file is plain text, UTF-8 encoded. Inconveniently, there is no header row, rather the column names are recorded in the SCHEMA.txt file.

#### ATTRIBUTES.txt
 * ID
 * ORGANISM_ID
 * ATTRIBUTE_GROUP_ID
 * EXTERNAL_ID
 * NAME
 * DESCRIPTION
 
#### ATTRIBUTE_GROUPS.txt
 * ID
 * ORGANISM_ID
 * NAME
 * CODE
 * DESCRIPTION
 * LINKOUT_LABEL
 * LINKOUT_URL
 * DEFAULT_SELECTED
 * PUBLICATION_NAME
 * PUBLICATION_URL
 
#### GENES.txt
 * ID
 * SYMBOL
 * SYMBOL_TYPE
 * NAMING_SOURCE_ID
 * NODE_ID
 * ORGANISM_ID
 * DEFAULT_SELECTED
 
#### GENE_DATA.txt
 * ID
 * DESCRIPTION
 * EXTERNAL_ID
 * LINKOUT_SOURCE_ID
 
#### GENE_NAMING_SOURCES.txt
 * ID
 * NAME
 * RANK
 * SHORT_NAME
 
#### NETWORKS.txt
 * ID
 * NAME
 * METADATA_ID
 * DESCRIPTION
 * DEFAULT_SELECTED
 * GROUP_ID
 
#### NETWORK_GROUPS.txt
 * ID
 * NAME
 * CODE
 * DESCRIPTION
 * ORGANISM_ID
 
#### NETWORK_METADATA.txt
 * ID
 * source
 * reference
 * pubmedId
 * authors
 * publicationName
 * yearPublished
 * processingDescription
 * networkType
 * alias
 * interactionCount
 * dynamicRange
 * edgeWeightDistribution
 * accessStats
 * comment
 * other
 * title
 * url
 * sourceUrl
 
#### NETWORK_TAG_ASSOC.txt
 * ID
 * NETWORK_ID
 * TAG_ID
 
#### NODES.txt
 * ID
 * NAME
 * GENE_DATA_ID
 * ORGANISM_ID
 
#### ONTOLOGIES.txt
 * ID
 * NAME
 
#### ONTOLOGY_CATEGORIES.txt
 * ID
 * ONTOLOGY_ID
 * NAME
 * DESCRIPTION
 
#### ORGANISMS.txt

Contains a record for each organism in the dataset.

Fields:

 * ID: internal GeneMANIA organism id, e.g. 1
 * NAME: e.g. S. cerevisia
 * DESCRIPTION: e.g. baker's yeast
 * ALIAS: Saccharomyces cerevisiae
 * ONTOLOGY_ID: the id corresponding to a record in ONTOLOGIES.txt, specifies a set of functional categories to be used in enrichment analysis
 * TAXONOMY_ID: NCBI taxonomy id, e.g. 4932 for yeast
 
#### STATISTICS.txt

Contains a single record summarizing the # of organism, networks, and interations in the dataset. 

The fields are:

 * ID: record id, typically 1. 
 * organisms: # of organisms
 * networks: total # of networks summed across all organisms
 * interactions: total # of interactions in all networks across all organisms
 * genes: total number of unique genes represented (not gene symbols, which would be larger)
 * predictions: not used
 * date: production date of dataset, YYYY-MM-DD
 
#### TAGS.txt

A list of descriptive tags, similar to [MeSH](http://www.nlm.nih.gov/mesh/) terms, used to describe networks. The terms are not organism specific, a single set of terms is available to all organisms. 

Tags were supported in the past but no longer used. The file must exist but will be empty. Support may be re-added in the future.

The columns are:
 
 * ID
 * NAME
 