cMonkey-Python stores iteration results in the out directory as JSON files. This has the advantage that there is no assumption about the system that processes the output, JSON is widely supported.

The format is as described in the following:
<pre>
{
  "iteration": "<iteration-num>",
  "rows": ["<row1>", "<row2>", ...],
  "columns": ["column1", "column2", ...],
  "motifs": {"<cluster>": {"<>"}}
}
</pre>