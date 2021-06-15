A search engine for MS/MS peptide identification.

### Installation
Download and install the zip source code following their github documentation: https://github.com/MSGFPlus/msgfplus
```bash
cd $SCRATCH/software
wget https://github.com/MSGFPlus/msgfplus/releases/download/v2021.03.22/MSGFPlus_v20210322.zip # Always get the latest version
unzip MSGFPlus_v20210322.zip
```
A `MSGFPlus.jar` file should be inside the unzip folder and this is the program to run msgfplus search. [Click here for MSGFPlus documentation](https://msgfplus.github.io/msgfplus/).

### Search spectra with MSGFPlus
MSGFPlus can take inputs as `.mzML`,`.mgf`,`ms2`...however, it is recommend to use `.mzML` format all the time. Follow the [format convert documentation]() to convert raw file into `.mzML`. MSGFPlus output results as `.mzid` format, which cannot be used for the next step of percolator. To use percolator after MSGFPlus search, which increases the accuracy and number of peptide-spectra matches ([reference](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3975676/)), we follow the [percolator manual](https://github.com/percolator/percolator/wiki/Interface#converters) that convert msgf+ output to tab separated table and it needs target and decoy matches separately.

**Create decoy database as a separately fasta**   
Here we use OpenMS installed as a module in the HPRC
```bash
cd $SCRATCH/database # go to your directory stores database fasta file
module load OpenMS
DecoyDatabase -in 11801db_cont.fasta -out 11801db_decoy.fasta -decoy_string decoy_ -only_decoy
```
**Index database**   
To search more than one sample/run to the same database, it is recommend to index the database first. It will speed up the search.
```bash
java -Xmx3500M -cp $SCRATCH/path/to/MSGFPlus.jar edu.ucsd.msjava.msdbsearch.BuildSA -d database_target.fasta -tda 0

java -Xmx3500M -cp $SCRATCH/path/to/MSGFPlus.jar edu.ucsd.msjava.msdbsearch.BuildSA -d database_decoy.fasta -tda 0
```
We will need to turn off the decoy sequences generation function using `-tda 0`, because we will have the decoy separately.

The above steps did not take a lot of computational resources, so we can run them in the login node. For the actual search step, it will kick you out if you are still running in the login node. So you will need to create batch jobs for searching.

**database search for target**   
Create an `MSGF_target.batch` file and put commands in:
```bash
#!/bin/bash
##ENRONMENT SETTINGS; CHANGE WITH CAUTION
#SBATCH --export=NONE                #Do not propagate environment
#SBATCH --get-user-env=L             #Replicate login environment

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=MSGFtarget       #Set the job name to "JobExample1"
#SBATCH --time=5:00:00              #Set the wall clock limit to 5hrs
#SBATCH --ntasks=1                   #Request 1 task
#SBATCH --mem=8G                  #Request 8G per node
#SBATCH --output=out.%j      #Send stdout/err to "out.[jobID]"

cd $SCRATCH/analysis_June21/10_MSGFplus

mkdir target

module load Java

for file in ../../data/mzML/*
do
BASE=$(basename $file | sed 's/.mzML//g')
java -Xmx3500M -jar ../../software/msgfplus-2021.03.22/MSGFPlus.jar -s $file -d ../../database/11801db_cont.fasta -t 50ppm -inst 1 -ti -1,2 -tda 0 -addFeatures 1 -o ./target/$BASE.target.mzid
done
```

**database search for decoy**   
Create `MSGFdecory.batch` for the job searching against decoy database.
```bash
#!/bin/bash
##ENRONMENT SETTINGS; CHANGE WITH CAUTION
#SBATCH --export=NONE                #Do not propagate environment
#SBATCH --get-user-env=L             #Replicate login environment

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=MSGFdecoy       #Set the job name to "JobExample1"
#SBATCH --time=3:00:00              #Set the wall clock limit to 5hrs
#SBATCH --ntasks=1                   #Request 1 task
#SBATCH --mem=8G                  #Request 8G per node
#SBATCH --output=out.%j      #Send stdout/err to "out.[jobID]"

cd $SCRATCH/analysis_June21/10_MSGFplus

mkdir decoy

module load Java

for file in ../../data/mzML/*
do
BASE=$(basename $file | sed 's/.mzML//g')
java -Xmx3500M -jar ../../software/msgfplus-2021.03.22/MSGFPlus.jar -s $file -d ../../database/11801db_decoy.fasta -t 50ppm -inst 1 -ti -1,2 -tda 0 -addFeatures 1 -o ./target/$BASE.decoy.mzid
done
```
Submit these two batch scripts:
```bash
sbatch MSGF.batch
sbatch MSGFdecoy.batch
```
To check your job status, type:
```bash
squeue -u username
```
**Note!** `-inst 1` means the search is using high-resolution Orbitrap instrument. It detected very few protein IDs. Later we changed it to `-inst 0` for a low-resolution MS/MS search.
