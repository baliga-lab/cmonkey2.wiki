## Debugging

### Interactive Debugging

The IPython interactive Python console provides a lot of features that do not exist in the default Python console. It can be useful for interactive work, debugging, testing, or developing with cmonkey-python. It provides an interactive environment that is similar to the R console for R-cMonkey.
http://ipython.org/.

If either python or ipython are called with the -i switch, cmonkey will stay in the interpreter, which can facilitate debugging. This can be combined with cmonkey-python's `--interactive` switch, e.g. `ipython -i ./cmonkey.py -- --organism hal --ratios example_data/hal/halo_ratios5.tsv --interactive`.

This will initialize the run, but stop before scoring, making available the objects

  * `cmonkey_run`
  * `row_scoring`
  * `column_scoring`



## Data exchange

* A utility for importing JSON output into R: http://cran.r-project.org/web/packages/RJSONIO/index.html