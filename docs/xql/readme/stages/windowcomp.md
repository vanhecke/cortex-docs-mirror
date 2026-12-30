# windowcomp

Path: Cortex XQL Command Reference > Stages > windowcomp
Source: https://cortex-docs.paloaltonetworks.com/xql-command-reference-guide/readme/stages/windowcomp
Products: cortex-xsiam, cortex-xdr
Use the `windowcomp` stage (short for window computation) to perform analytic (window) functions over a defined window of rows without collapsing or reducing the dataset. Unlike the `comp` stage, which aggregates rows into summary groups, `windowcomp` preserves all original rows and appends the computed result as a new field. This is equivalent to SQL `OVER(...)` window functions and is essential for running totals, rolling averages, ranking, and row-level comparisons against group-level statistics.


## Parts

- [Part 2](windowcomp--02-syntax.md)
- [Part 3](windowcomp--03-examples.md)
