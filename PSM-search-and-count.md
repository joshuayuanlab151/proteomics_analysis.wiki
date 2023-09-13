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
### Download protein sequence database
Get the database file from shared google drive, and use the same way to transfer the HPRC location:
```bash
cd $SCRATCH/your/project/folder/
mkdir database
scp /path/to/database/PSM.fasta username@terra.tamu.edu:/path/of/hprc/database/folder
```
You also need to put universal contaminant protein databases in following the instructions in here:https://github.com/joshuayuanlab151/proteomics_analysis/wiki/Database-preparation#get-contaminant-sequence

### Build database index
Both PSM database and the contaminant database should be included. We concatenate them:
```bash
cd database
cat PSM.fasta contaminants.fasta > PSM_cont.fasta
```
Generate database index
```bash
cd database
$SCRATCH/software/crux-4.0.Linux.x86_64/bin/crux tide-index --decoy-format protein-reverse PSM_cont.fasta PSM_idx --overwrite T --mods-spec C+57.02146
```
It takes a few seconds. 

### Convert Thermo raw file
Crux does not take raw file, we have to transfer the file into mzML format. Here is the instruction to install and convert the file https://github.com/joshuayuanlab151/proteomics_analysis/wiki/Converting-MS-file-formats.

 I simply put here my conversion command here:
```bash
cd rawdata
unzip PSM.zip # this command decompress the zip file into a folder, which contain the 13 gradians raw file
cd PSM # edit the folder name to match your real folder
mkdir mzML
module load Mono
mono /scratch/user/jialiyu/software/ThermoRawParser1.4.2/ThermoRawFileParser.exe -d=./ -o=mzML -f=2
```
You should get all raw files convert into mzML and save in the mzML folder. A good run normally have MS scan at ~ 30,000.

Now, we have data and database ready, we can run the search and count proteins. 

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
#SBATCH --time=01:30:00              #Set the wall clock limit to 1hr and 30min
#SBATCH --ntasks=1                   #Request 1 task
#SBATCH --mem=8G                  #Request 8G per node
#SBATCH --output=out.%j      #Send stdout/err to "out.[jobID]"

output_folder="put your output folder name"

/scratch/group/biosynlab/software/crux-4.1.Linux.x86_64/bin/crux tide-search \
--compute-sp T \
--concat T \
--overwrite T \
--precursor-window 100 \
--mz-bin-width 1.0005079 \
--isotope-error 1,2 \
--spectrum-parser mstoolkit \
--output-dir $output_folder path/to/mzML/*mzML path/to/PSM_idx
```
Submit the batch job:
```bash
sbatch tide_search.batch
```
This step takes less than 10 min.

### Filtering spectra matches
Percolator is a semi-supervised machine learning approach to identify the target PSM from the target-decoy database. Crux integrated the percolator into their program and directly takes tide-search results as input.
```bash
cd path/to/output/folder
/scratch/group/biosynlab/software/crux-4.1.Linux.x86_64/bin/crux percolator --test-fdr 0.1 --train-fdr 0.1 --search-input concatenated --overwrite T --output-dir ./ tide-search.txt
```
This takes about 3 mins.

### Count proteins
We use the spectral-count function in crux to get the raw protein counts from the percolator:
```bash
/scratch/group/biosynlab/software/crux-4.1.Linux.x86_64/bin/crux spectral-counts percolator.target.psms.txt --output-dir ./ --measure RAW --protein-database /path/to.database/PSM_cont.fasta --overwrite T --threshold 0.1
```

The protein counts should be output in file `spectral-counts.target.txt`. You can see how many proteins are identified from this run, and how many times the protein appears in this run. For a good run, the highest protein count should > 100, and it could identify > 10 proteins from the PSM database. 

