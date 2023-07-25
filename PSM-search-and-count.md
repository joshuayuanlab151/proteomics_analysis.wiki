We used Crux for a quick search to do QC on the PSM run before processing any real samples!

## Crux installation
Please refer to [this page](https://github.com/joshuayuanlab151/proteomics_analysis/wiki/Percolator-with-sqt#install-crux)

## Upload file to HPRC
```bash
cd $SCRATCH # go to your working directory
mkdir rawdata # create a new folder called 'data'
cd rawdata # go into data folder
pwd # get the path of this folder
```
Compressed the data folder into a zip file. Open another terminal and transfer the zip file to your rawdata folder:
```bash
# In your local computer
scp /path/to/your/data/PSM.zip username@terra.tamu.edu:/path/of/hprc/data/folder
```
If you need to transfer many runs and samples, the TAMU HPRC manual page recommends using `rsync` instead of `scp`.
```bash
rsync -a /path/to/your/data/ username@terra.tamu.edu:/path/of/hprc/data/folder
```
## Peptide identification
### Build database index
Get the database file from shared google drive, and use the same way to transfer the HPRC location:
```bash
cd $SCRATCH/your/project/folder/
mkdir database
scp /path/to/database/PSM.fasta username@terra.tamu.edu:/path/of/hprc/database/folder
```
You also need to put universal contaminant protein databases in following the instructions in here:
```bash
$SCRATCH/software/crux-4.0.Linux.x86_64/bin/crux tide-index --decoy-format protein-reverse ../database/11801db_cont.fasta IndexFile --overwrite T --mods-spec C+57.02146
```
It takes a few seconds. 

HPRC login node will not run jobs that require large memory or runtime > 1 hour. We write a batch job script and submit to batch system. Please follow [this instruction](https://hprc.tamu.edu/wiki/Terra:Batch_Processing_SLURM).

Let's create a `tide_search.batch` file, and put in the following scripts.
### Tide-search
```bash
#!/bin/bash
##ENRONMENT SETTINGS; CHANGE WITH CAUTION
#SBATCH --export=NONE                #Do not propagate environment
#SBATCH --get-user-env=L             #Replicate login environment

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=TideSearch       #Set the job name to "JobExample1"
#SBATCH --time=05:00:00              #Set the wall clock limit to 1hr and 30min
#SBATCH --ntasks=1                   #Request 1 task
#SBATCH --mem=8G                  #Request 8G per node
#SBATCH --output=out.%j      #Send stdout/err to "out.[jobID]"

cd $SCRATCH/analysis_June21/1_search

$SCRATCH/software/crux-4.0.Linux.x86_64/bin/crux tide-search \
--compute-sp T \
--concat T \
--precursor-window 50 \
--mz-bin-width 1.0005079 \
--output-dir search_out ../../data/*ms2 ../IndexFile
```
Submit the batch job:
```bash
sbatch tide_search.batch
```
This step takes 2.5 - 3 hours for a database with 2500+ proteins. Here I am testing it in 1 thread, crux let you input the number of threads you want to use by `--num-threads [integer]`. More threads will speed up the job.

When using default `--mz-bin-width 0.02` for high-resolution MS/MS spectra, it outputs very few target PSMs with the default threshold. Then I found a suggestion on google discussion group: https://groups.google.com/g/crux-users/c/ro_QyFTYaPk/m/duwMxR6jBAAJ. It recommend change `--mz-bin-width` to 1.0005079 for low resolution spectra. And it worked better with the new parameter.

### Percolator
Percolator is a semi-supervised machine learning approach to identify the target PSM from the target-decoy database. Crux integrated the percolator into their program and directly takes tide-search results as input.
```bash
cd search_out
$SCRATCH/software/crux-4.0.Linux.x86_64/bin/crux percolator --test-fdr 0.1 --train-fdr 0.1 --search-input concatenated --overwrite T --output-dir ./ tide-search.txt
```
This takes about 5 mins.

**Crux percolator can also take `.sqt` files output from ProLuCID**

Follow this documentation to run percolator with ProluCID results: [[Percolator with sqt]].