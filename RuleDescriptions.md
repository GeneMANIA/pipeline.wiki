

Each rule in the build pipeline corresponds to a processing step, which may require other steps to be executed.

#### ALL

build everything


#### ATTRIBUTES

target rule for clean attribute files


#### MELT_ATTRIBUTES

convert ragged gene-attrib input files into tall thin tables


#### MELT_ATTRIBUTES2

convert ragged attrib-gene input files into tall thin tables


#### TRANSPOSE_ATTRIBS

convert attrib-gene to gene-attrib pairs


#### MELT_ATTRIBUTES3

convert gmt-format ragged input files into tall thin tables


#### PROCESS_ATTRIBUTES

remove unknown gene symbols


#### DEDUP_ATTRIBUTES

remove duplicate attributes


#### MAP_ATTRIBUTES_TO_IDS

convert gene and attribute symbols to internal genemania ids


#### APPLY_ATTRIBUTE_ENUMERATION

assign internal genemania id's to each attribute group


#### UPDATE_ATTRIBUTE_DESCRIPTIONS

create attributeid, description pairs, for all attribute ids in
input after cleaning, with empty descriptions added in if necessary


#### GENERIC_DB_ATTRIBUTE_GROUPS

create generic_db ATTRIBUTE_GROUPS.txt file


#### GENERIC_DB_ATTRIBUTES

create generic_db ATTRIBUTES.txt file with name of each attribute in each group


#### GENERIC_DB_COPY_ATTRIBUTE_DATA

copy attribute data files to generic_db


#### DIRECT_NETWORKS

target rule for direct networks


#### CLEANED_DIRECT_NETWORKS

clean direct networks, adding an implicit '1' weight if missing, removing <=0 weights


#### PROCESS_DIRECT_NETWORKS

network normalization


#### BUILD_NETWORKS_CACHE

CacheBuilder: convert interaction networks to binary engine format


#### ATTRIBUTE_DATA

AttributeBuilder: convert attributes to binary engine format


#### POST_SPARSIFY

PostSparsifier: filter co-expression networks removing unsupported interactions


#### NODE_DEGREES

NodeDegreeComputer: count interactions for each gene


#### ANNOTATION_DATA

AnnotationCacheBuilder: load functional annotation data into engine binary format


#### FAST_WEIGHTING

FastWeightCacheBuilder: build precomputed data structures for GO-based network weighting


#### ENRICHMENT_ANALYSIS

EnrichmentCategoryBuilder: build data structures for functional enrichment analysis


#### DEFAULT_COEXPRESSION

DefaultNetworkSelector: select subset of co-expression networks to use as default networks


#### PRECOMBINE_NETWORKS

NetworkPrecombiner: build precoputed combined networks for common queries like single-gene


#### TIDY_QUERIED_FUNCTIONS

filter functional annotations by recognized gene symbols


#### ENRICHMENT_FUNCTIONS

filter functional annotation categories by size for enrichment analysis


#### COMBINING_FUNCTIONS_BP

filter functional annotation categories by size and branch BP combining


#### COMBINING_FUNCTIONS_MF

filter functional annotation categories by size and branch MF combining


#### COMBINING_FUNCTIONS_CC

filter functional annotation categories by size and branch CC combining


#### GENERIC_DB_FUNCTIONS

build generic db file ONTOLOGY_CATEGORIES.txt for sets of functional annotations available for enrichment analysis


#### GENERIC_DB_FUNCTION_GROUPS

build generic db file ONTOLGOIES.txt with names of function categories for display in enrichment analysis


#### COPY_GOCAT_COMBINING_FILES

copy functional annotation data files for GO based combining to generic db


#### COPY_GOCAT_ENRICHMENT_FILES

copy functional annotation data files for enrichment analysis to generic db


#### GENERIC_DB_FUNCTIONS_ALL

create flag file marking functional annotation data in generic_db as constructed


#### GENERIC_DB_TAGS

create empty generic db file TAGS.txt, network tags no longer supported


#### GENERIC_DB_NETWORK_TAG_ASSOC

create empty generic_db file NETWORK_TAG_ASSOC


#### GENERIC_DB_SCHEMA

create generic db file SCHEMA.txt, describing file layouts


#### GENERIC_DB_STATISTICS

create generic db file STATISTICS.txt containing interaction total count, dataset production date


#### GENERIC_DB_ORGANISMS

create generic db file ORGANISMS.txt containing list with descriptive names and ids


#### GENERIC_DB_INTERACTIONS

target rule for interaction data in generic_db format


#### GENERIC_DB_COPY_INTERACTIONS

copy network interaction files to generic_db


#### MELT_RAW_IDENTIFIERS

convert raw identifiers into id/symbol/source triplets, and filter biotypes


#### SCRUB_SYMBOLS

target rule for cleaned gene identifiers


#### APPLY_SYMBOL_SCRUBBING

load all identifier input files containing id/symbol/source triplets and produce a single clean file remove duplicates and clashes


#### IDENTIFIER_DESCRIPTIONS

create table containing descriptions for only the clean gene symbols


#### GENERIC_DB_NODES

create generic db file NODES.txt


#### GENERIC_DB_GENES

create generic db file GENES.txt containing all identifier synonyms


#### GENERIC_DB_GENE_DATA

create generic db file GENE_DATA.txt containing gene descriptions


#### GENERIC_DB_GENE_NAMING_SOURCES

create generic db file GENE_NAMING_SOURCES.txt enumerating all identifier source types


#### LUCENE_INDEX

target rule for lucene index files


#### LUCENE_CFG

build a config file in format compatible with generic db lucene indexer


#### BUILD_LUCENE_INDEX

build lucene index from generic db files


#### TABULATE_NETWORK_METADATA

target rule for network metadata table


#### APPLY_NETWORK_METADATA_TABULATION

combine metadata from individual network config files into a single table


#### SET_MISSING_NETWORK_METADATA

set default values where no metadata was provided


#### NETWORK_STATS_FILES

target rule for computing interaction stats for all individual networks


#### COMPUTE_NETWORK_STATS

compute interaction stats for individual networks


#### TABULATED_NETWORK_STATS

target rule for table combining all individual network stats files


#### TABULATE_NETWORK_STATS

combine individual network stats files into a single table


#### INIT_PUBMED_CACHE

empty pubmed data cache file if first time through


#### FETCH_PUBMED_METADATA

retrieve publication metadata from pubmed, where available. create new metadata file adding pubmed info


#### GENERATE_NETWORK_NAMES

compute network names from publication metadata, if not given explicitly


#### JOIN_NETWORK_INTERACTION_COUNTS

incorporate network interaction counts to network metadata


#### EXTRACT_NETWORKS

create generic db file NETWORKS.txt, listing all networks


#### EXTRACT_NETWORK_GROUPS

create generic db file NETWORK_GROUPS.txt


#### EXTRACT_NETWORK_METADATA

create generic db file NETWORK_METADATA.txt, containing references and comments


#### PROFILES

target rule for interaction networks created from profile data


#### PROCESS_PROFILES_P2N

convert profiles to networks


#### PROCESS_PROFILES_NN

network normalization


#### SHAREDNEIGHBOUR_NETWORKS

target rule for interaction networks created from shared neighbour profile data


#### PROCESS_SHAREDNEIGHBOUR_NETWORKS_P2N

convert shared neighbour profiles to networks


#### PROCESS_SHAREDNEIGHBOUR_NETWORKS_NN

network normalization


