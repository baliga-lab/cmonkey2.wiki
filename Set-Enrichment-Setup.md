## How to setup set enrichment

Set Enrichment is an optional scoring mechanism where the user can provide input files containing genes that are grouped in sets.

Supported set file formats are either JSON or CSV.

The JSON format is as follows:

```
{
  "set1": ["<gene1>", "<gene2>", ...],
  "set2": ["<gene1>", "<gene2>", ...],
  ...
}
```

The CSV format is specified like this:

```
set1,<gene1>;<gene2>;...
set2,<gene1>;<gene2>;...
```
