Since we are doing label-free proteomics, we will simply get the spectral counts from Crux.

## Spectral count
```bash
$SCRATCH/software/crux-4.0.Linux.x86_64/bin/crux spectral-counts \
search_out/percolator.target.psms.txt \
--output-dir ./count \ # output directory
--measure RAW \ # output raw counts
--protein-database ../../database/11801db_cont.fasta \
--overwrite T
```
By default, it generates NSAF (Normalized Spectral Abundance Factor), but for downstream DE analysis, we need raw counts, so here I add `--measure RAW`.

Take the count data files and move to Rstudio to do the statistical analysis.
