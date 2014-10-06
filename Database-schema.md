### Introduction

cmonkey-python writes the results of its computation to an SQLite database. This choice was made, because SQLite is a free, open source and portable data store which is available on many systems and has programming interfaces to a large number of programming languages. Another important aspect is that the entire database is stored in a single file, which can be easily copied, archived and analyzed. In this section the database structure and its function is explained in further detail.

### Tables

**Note:** *The tables ending in `_stats` are only used in the cluster_viewer application and are subject to change.*

**run_infos**
```SQL
  start_time     timestamp
  finish_time    timestamp
  num_iterations int
  last_iteration int
  organism       text
  species        text
  num_rows       int
  num_columns    int
  num_clusters   int
  git_sha        text
```

This table represents the current information about a cmonkey run and only stores a single entry that is continuously updated until a run is finished.

**row_names, column_names**

```SQL
order_num int
name      text
```

These two tables are structurally identical. They reflect the structure of the input gene expression matrix, to preserve the order of the rows and columns, their order is stored as well.

**row_members, column_members**

```SQL
iteration int
cluster   int
order_num int
```

These tables contain the row and column members for each iteration and cluster. The element `order_num` references an `order_num` in its respective `row_names`/`column_names` table.

**cluster_residuals**

```SQL
iteration int
cluster   int
residual  decimal
```
Stores the residual values for each iteration and cluster.

**cluster_stats**

```SQL
iteration int
cluster   int
num_rows  int
num_cols  int
residual  decimal
```

**motif_infos**

```SQL
iteration int
cluster   int
seqtype   text
motif_num int
evalue    decimal
```

Basic information about a motif that cmonkey thinks is associated with a specific cluster.

**meme_motif_sites**

```SQL
motif_info_id int
seq_name      int
reverse       boolean
start         int
pvalue        decimal
flank_left    text
seq           text
flank_right   text
```
Detailed positional MEME information for a motif.

**motif_annotations**
```SQL
motif_info_id int
iteration     int
gene_num      int
position      int
reverse       boolean
pvalue        decimal
```

Positional information for a motif that was obtained from MAST.

**motif_pssm_rows**

```SQL
motif_info_id int
iteration     int
row           int
a             decimal
c             decimal
g             decimal
t             decimal
```

Rows of the PSSM for a motif.

**global_background**

```SQL
subsequence text
pvalue     decimal
```
If the run uses a global background file, this table stores the entries that were generated.

**statstypes**

```SQL
category   text
name       text
```
**iteration_stats**

```SQL
statstype  int
iteration  int
score      decimal
```