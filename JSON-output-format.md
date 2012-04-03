cMonkey-Python stores iteration results in the out directory as JSON files. This has the advantage that there is no assumption about the system that processes the output, JSON is widely supported.

The format is as described in the following:
<pre>
{
  "iteration": "&lt;iteration-num&gt;",
  "rows": ["&lt;row1&gt;", "&lt;row2&gt;", ...],
  "columns": ["&lt;column1&gt;", "&lt;column2&gt;", ...],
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
              "pvalue": &lt;p-value&gt;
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