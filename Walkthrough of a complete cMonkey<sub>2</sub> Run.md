#### Setting up for a cMonkey<sub>2</sub> run
* Input required
  The only required input are 
    1. The gene expression matrix file (tab-separated values file)
    2. The KEGG organism code (e.g., <code>eco</code> for <i>E. coli</i>; <code>hal</code> for <i>H. salinarum</i>)

* Input automatically downloaded
  Given the KEGG organism code, cMonkey<sub>2</sub> downloads the following data from various online databases and caches them locally:
    1. Genome sequences and annotations (currently from [RSAT](http://embnet.ccg.unam.mx/rsa-tools/)) 
    3. [Operon membership predictions](http://meta.microbesonline.org/operons) (for prokaryotes)
    4. [STRING](http://string-db.org) functional gene associations

* Input optional
  Custom network, genome, or annotation files may be 

#### Starting the run

cmonkey-python is typically started by running the frontend shell script `run_cmonkey.sh` with additional parameters.

Example:

`./cmonkey.py --organism hal --ratios ratios.tsv`

The following phases will be executed:

  1. Initialization
  2. Scoring
  3. Post-processing

#### Initialization steps

Before cmonkey runs the scoring iterations, it ensures that the required data is in place:

  - normalizing the ratio matrix
  - retrieve organism information from RSAT
  - build gene synonym lookup table
  - retrieve gene locations
  - download and normalize operon network from Microbes Online (if necessary)
  - download and normalize STRING network (if necessary)

#### What is happening at each iteration

These are the essential steps in cmonkey iteration:

  1. run row scoring functions
  2. run column scoring function
  3. use scores to update membership

Each scoring function can be individually configured to follow a specific schedule and the how much its results contribute in the final combined score.

It should be noted that motif scoring has two schedules, one for running the MEME suite pipeline and another one to apply the results of the MEME suite pipeline step to the current clusters memberships.

#### Inside a scoring module

The building blocks of a cmonkey run are scoring modules. A scoring module is a Python class that implements the methods

```Python
def compute(self, iteration_result, reference_matrix)
def compute_force(self, iteration_result, reference_matrix)
```

The only difference between these do functions is that `compute_force()` always performs a computation, while `compute()` only runs in the iterations it is scheduled for.

The result of these calls is a DataMatrix object, where the columns represent the clusters, and the rows represent the genes or conditions, depending on whether the scoring function is a row or a column scoring function. Each cell in the matrix contains a score for a gene/condition in a specific cluster.

cmonkey-python comes with a number of built-in scoring modules, which are part of the standard scoring setup. It is possible to create user-defined scoring modules, in this case it is recommended to inherit from the ScoringFunctionBase class, which provides a lot of useful functionality.

#### Monitoring progress

Throughout the computation, cmonkey-python writes out its progress into its result database. Users can directly query the data contained in the database using regular data extraction tools. cmonkey-python also comes with a web browser-based monitoring application, called cluster_viewer that can be used to view a graphical representation of the run.

#### Post-processing steps

#### Result data format

Please see details about the result database schema [here](Database-schema)

#### Viewing results

Please see details about how to view results [here](cmviewer)

#### Plugging in cMonkey Results for downstream analysis