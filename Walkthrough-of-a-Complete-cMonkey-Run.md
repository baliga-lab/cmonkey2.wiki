#### Setting up for cMonkey run
* Input required
  The only required input is the gene expression matrix and the KEGG organism code

* Input optional
  

#### Starting the run

cmonkey-python is typically started by running the frontend shell script `run_cmonkey.sh` with additional parameters.

Example:

`./run_cmonkey.sh --organism hal --ratios ratios.tsv`

#### Pre-processing steps

Before cmonkey runs the scoring iterations, it ensures that the required data is in place:

  - normalizing the ratio matrix
  - retrieve organism information from RSAT
  - build gene synonym lookup table
  - retrieve gene locations
  - download and normalize operon network from Microbes Online (if necessary)
  - download and normalize STRING network (if necessary)

#### What is happening at each iteration

Scoring in cmonkey is done by following a user-defined schedule.

#### Inside a scoring module

#### Monitoring progress

#### Post-processing steps

#### Result data format

#### Viewing results

#### Plugging in cMonkery Results for downstream analysis