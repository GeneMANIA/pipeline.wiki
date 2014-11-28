
## Organization

 * Code: Data processing scripts are under _builder/_, java libraries under _lib/_, and pipeline workflow rules under _snakefiles/_. 

 * Data: An empty input data folder hierarchy is organized under _data/_. Text files containing genes and interactions can be dropped by the user into the appropriate folder for processing, described in detail elswhere [**TODO: link**]. The contents of this folder is not changed by the workflow rules, and is suitable for backup and/or versioning of input data.  

 * Configuration: the _config/_ folder contains general data and configuration files required for the build. Organism level configuration is stored in _data/organism.cfg_, and arguments controlling the parameters of the various programs comprising the pipeline are in the workflow files 

 * Output: Upon successful execution of the data processing pipeline, output files required for deployment on a website will appear in the _results/_ folder. These include _results/lucene_index_, _results/network_cache_, and also the intermediate text format of all the processed data in _results/generic_db_.

 * Intermediate data: During processing various intermediate files are produced. These are stored in the _work/_ folder. To save disk space once a build has been completed and validated, this folder be removed.

```
    .
    ├── builder
    ├── config
    ├── data
    │   ├── attributes
    │   │   ├── attrib-gene-list
    │   │   └── gene-attrib-list
    │   ├── functions
    │   ├── identifiers
    │   │   ├── descriptions
    │   │   ├── mixed_table
    │   │   └── symbols
    │   └── networks
    │       ├── direct
    │       ├── profile
    │       └── sharedneighbour
    ├── lib
    ├── result
    │   ├── generic_db
    │   ├── lucene_index
    │   └── network_cache
    ├── snakefiles
    └── work
```

## Execution

Once data files are in place, simply run:

~~~
snakemake -j 4
~~~

The default build target is to build everything, but intermediate targets can be specified as well. -j 4 instructs the workflow engine to use 4 processing cores instad of the default 1. Snakemake provides many useful [build options](https://bitbucket.org/johanneskoester/snakemake/wiki/Documentation#markdown-header-all-options).
