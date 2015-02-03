## Interactive exploration of results

### Via cmViewer

Run statistics, bicluster statistics, views of individual biclusters, and a network visualization are available using the interactive [cMonkey<sub>2</sub> viewer](wiki/cmviewer).

### Via IPython notebook

The [IPython interactive Python console](http://ipython.org/) enables interactive exploration of cMonkey<sub>2</sub> results via an interactive notebook-style interface. This is further facilitated by a cmonkeyobj python module (still in development).

For an example of what is possible, check out [this example IPython notebook](http://nbviewer.ipython.org/gist/dreiss-isb/94eadc69c9dec8ecc4cc).

Note that cMonkey<sub>2</sub> may also be *run* in an IPython notebook. While this can take a long time, it will also (eventually) enable fully captured cMonkey<sub>2</sub> input and output to be captured and recalled. We have a preliminary example of this capability [here](http://nbviewer.ipython.org/gist/dreiss-isb/60a6748ffedb7c0f45b2).

## Debugging

### Interactive Debugging

The [IPython interactive Python console](http://ipython.org/) also provides a variety features that do not exist in the default Python console. It can be useful for interactive work, debugging, testing, or developing with cmonkey-python. It provides an interactive environment that is similar to the R console for cMonkeyR.

If either python or ipython are called with the -i switch, cmonkey will remain in the interpreter after running, which can facilitate debugging. This can be combined with cmonkey-python's `--interactive` switch, e.g. `ipython -i ./cmonkey.py -- --organism hal --ratios example_data/hal/halo_ratios5.tsv --interactive`.

This will initialize the run, but stop before scoring, making the object `cmonkey_run` available for interactive access.

## Data exchange

* A utility for importing JSON output into R: http://cran.r-project.org/web/packages/RJSONIO/index.html