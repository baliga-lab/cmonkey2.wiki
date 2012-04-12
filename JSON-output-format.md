## The result format

cMonkey-Python stores iteration results in the out directory as JSON files. This has the advantage that there is no assumption about the system that processes the output, JSON is widely supported.

The result format is as described in the following:
<pre>
{
  "iteration": "&lt;iteration-num&gt;",
  "rows": {"&lt;cluster_num&gt;": ["&lt;row1&gt;", "&lt;row2&gt;", ...], ...},
  "columns": {"&lt;cluster_num&gt;": ["&lt;column1&gt;", "&lt;column2&gt;", ...], ...},
  "residuals": {"&lt;cluster_num&gt;": ["&lt;res1&gt;", "&lt;res2&gt;", ...], ...},
  "motifs": {
    "&lt;cluster-num&gt;": {
      "&lt;sequence-type&gt;": [
        {
          "motif-num": &lt;motif-num&gt;,
          "evalue": &lt;e-value&gt;,
          "annotations": [
            {
              "position": &lt;position&gt;,
              "gene": &lt;gene-name&gt;,
              "pvalue": &lt;p-value&gt;,
              "reverse": &lt;true or false&gt;
            }, ...
          ],
          "pssm": [
            [&lt;value1&gt;, ...],
            ...
          ]
        }, ...
      ],
    }, ...
  }
}
</pre>

## The statistics format
Furthermore, cMonkey/Python also saves a normalized gene expression ratios file in tab-separated format and a number of statistics files in JSON format for the defined iterations.

Cluster Viewer is a web based tool that can read and visualize information stored in this format.

The statistics format is as described in the following:

<pre>
{
  "median-residual": &lt;median-residual&gt;
  "cluster": {
    &lt;cluster-number&gt;: {
      "num_rows": &lt;number of rows&gt;,
      "num_columns": &lt;number of columns&gt;,
      "residual": &lt;residual&gt;
    }, ...
  }
}
</pre>

