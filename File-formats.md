cMonkey uses a number of input files to support its built in scoring functions.

> Note: cMonkey-Python uses a cache directory for data files that are downloaded from the web.
> You can use this mechanism can be used for specifying your own data, as long as it is in
> the same format as specified below.
>
> The path is by default `cache`, you can also specify a different location by providing
> the `--cachedir` option on the command line

### Gene expressions (mandatory)

The most basic and mandatory input is gene expression data. This should be specified as a tab-delimited text file, with the following specifications for a matrix with n genes and m conditions:

  - first row: 1 dummy label + m condition titles
  - n rows where each row starts with a gene name and m expression ratio values

The expression file can either be uncompressed or in gzip format (in this case, it should have
a .gz suffix).

### RSAT feature name files

### RSAT feature files

### STRING protein-protein interactions

### Microbes Online operon files
