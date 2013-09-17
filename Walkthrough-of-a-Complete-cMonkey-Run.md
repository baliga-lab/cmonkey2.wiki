#### Setting up for cMonkey run
* Input required
  The only required input is the gene expression matrix and the KEGG organism code

* Input optional
  

#### Starting the run

cmonkey-python is typically started by running the frontend shell script `run_cmonkey.sh` with additional parameters.

Example:

`./run_cmonkey.sh --organism hal --ratios ratios.tsv`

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

#### Monitoring progress

#### Post-processing steps

#### Result data format

#### Viewing results

#### Plugging in cMonkery Results for downstream analysis